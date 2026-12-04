---
title: "语音转写按分钟计费？Faster-Whisper 自托管 1C2G，$0 边际成本替代 OpenAI Whisper API"
date: 2026-12-04
slug: vps-faster-whisper-selfhosted-asr
tags: ["VPS", "faster-whisper", "ASR", "语音转文字", "Whisper", "CTranslate2", "自托管", "云省钱", "AI", "批处理"]
draft: false
image: /images/posts/vps-faster-whisper-selfhosted-asr/featured.png
description: "faster-whisper（CTranslate2 引擎 + int8 量化，比 openai-whisper 快 4-5 倍）在 1C2G/2C4G CPU VPS 上以 $0 边际成本替代 OpenAI/Azure/Google 语音转写 API（$0.003-0.016/分钟，100 小时/月 ≈ $18-96，年 $216-1150）。15 分钟部署：venv + FastAPI 回环服务（SRT/VTT/JSON 输出）+ systemd MemoryMax 硬顶 + Caddy Basic Auth 公网入口；每晚 cron 批处理 inbox 目录 + restic 备份到 R2；3 条告警（Kuma /health、Healthchecks 死信、out/ 磁盘 >80%）；5 个坑（共享核 RTF>1、语种误判、large-v3 int8 3GB OOM、OpenAI 权重 CC-BY-NC 商用授权、长音频时间戳漂移）；边界：批处理/离线场景，非实时流式；>1000 小时/月上 GPU VPS。"
---

# 语音转写按分钟计费？Faster-Whisper 自托管 1C2G，$0 边际成本替代 OpenAI Whisper API

语音转写（ASR）的托管 API 全部**按音频分钟计费**：OpenAI Whisper API $0.006/分钟、Azure Speech 约 $0.003/分钟、Google Chirp/STT V3 高达 ~$0.016/分钟。100 小时/月的规模（≈ 一部播客、几百段客户电话、一个团队的会议录音）在托管侧就是 **$18-96/月**，一年 **$216-1150**——而其中大部分是推理 GPU 的成本溢价和数据出域的隐忧，不是"必须付"的钱。

ASR 是自托管性价比极高的场景：**纯 CPU 可跑、量化后内存友好、输出是文本（天然可存 R2）**。faster-whisper 在 1C2G（下限）/ 2C4G（舒适）的 VPS 上把小模型 int8 跑成可用吞吐，**边际成本 $0**（挂在已有 VPS 上），或 $5-9/月（独享 2C4G VPS）。

## 一、成本账：先算清楚再动手

场景：每月转写 ~100 小时音频（播客、电话录音、会议、课程），需要带时间戳的文本/SRT 输出，非实时（批处理可过夜跑）。

| 方案 | 单价（约数） | 100 小时/月 | 备注 |
|------|:---:|:---:|------|
| OpenAI whisper-1 API | $0.006/分钟 | $36 | 含时间戳；数据出网 |
| OpenAI gpt-4o-mini-transcribe | $0.003/分钟 | $18 | 便宜但精度低于 whisper-1 官方 |
| Azure Speech | ~$0.003/分钟 | ~$20 | 企业绑定 Azure |
| Google STT V3 / Chirp | ~$0.010-0.016/分钟 | $60-96 | 按 15 秒粒度计费 |
| **自托管 faster-whisper（已有 1C2G VPS）** | **$0** | **$0** | 只占 ~1GB RAM 与夜间 CPU 额度 |
| **自托管（独享 2C4G VPS）** | $5-9/月 | **$5-9** | 替代上面所有方案 |

**年省 $200-1100**，且录音不出服务器（电话录音/会议录音的合规问题直接消失）。注意：托管 API 真正的价值是**弹性（突发 1000 小时不用等）+ 免运维**——如果你的转写量稳定且能过夜跑，自托管是理性选择。

## 二、faster-whisper 是什么：CTranslate2 + int8 + VAD

**faster-whisper**（Systran，Apache-2.0）用 **CTranslate2** 引擎重写了 OpenAI Whisper 的推理：

- **4-5 倍于 openai-whisper**（原始 PyTorch 版）的 CPU 速度，显存/内存占用降 4 倍（官方数据）。
- **int8 量化**（`compute_type="int8"`）：再省 ~40% 内存，精度损失通常 <1% WER，是 CPU 场景默认选项。
- **Silero VAD 前置**（`vad_filter=True`）：先剪掉静音段再解码，长音频提速 20-30%，还顺带避免空段乱码。
- 模型全家桶：`tiny` → `base` → `small` → `distil-large-v3` → `large-v3`，int8 后分别约 **0.5GB / 0.5GB / 1GB / 1.5GB / 3GB** 内存（含服务与 VAD 开销）。

一句话：**same model, 4-5x faster, 1/4 the memory, CPU-only**——为 $5 VPS 而生的 ASR。

## 三、部署：venv + FastAPI + systemd（Debian 12 / Ubuntu 22.04+，1C2G 起）

```bash
# 0) 目录
mkdir -p /opt/asr/{inbox,out,model}

# 1) venv 安装（ctranslate2 会自动带上 onnxruntime 给 VAD 用）
python3 -m venv /opt/asr/venv
/opt/asr/venv/bin/pip install faster-whisper fastapi "uvicorn[standard]" python-multipart

# 2) 模型预热下载（首次 ~1GB；large-v3 int8 ~3GB，1C2G 建议 small）
/opt/asr/venv/bin/python -c "
from faster_whisper import WhisperModel
WhisperModel('small', device='cpu', compute_type='int8')"
```

`/opt/asr/server.py`（15 行核心，输出 SRT / VTT / JSON，服务只绑回环）：

```python
from fastapi import FastAPI, UploadFile
from faster_whisper import WhisperModel
import uuid, json, re
from pathlib import Path

app = FastAPI()
model = WhisperModel("small", device="cpu", compute_type="int8")
OUT = Path("/opt/asr/out")

@app.get("/health")
def health():
    return {"status": "ok", "model": "small-int8"}

@app.post("/transcribe")
async def transcribe(file: UploadFile, fmt: str = "srt", lang: str = "zh"):
    src = OUT / f"in_{uuid.uuid4().hex}{Path(file.filename).suffix}"
    src.write_bytes(await file.read())
    segs, info = model.transcribe(src, language=lang, vad_filter=True,
                                  beam_size=1, beam_size_ratio=0)
    segs = list(segs)
    txt = "\n".join(f"[{s.start:7.1f} -> {s.end:7.1f}] {s.text}" for s in segs)
    dst = OUT / f"{src.stem}.{fmt}"
    dst.write_text(txt if fmt != "json" else json.dumps([
        {"start": s.start, "end": s.end, "text": s.text} for s in segs],
        ensure_ascii=False, indent=1))
    src.unlink()
    return {"file": dst.name, "lang": info.language,
            "duration": info.duration, "segments": len(segs)}
```

systemd 单元 `/etc/systemd/system/asr.service`（**内存硬顶是防 OOM 的关键**，1C2G 用 1.5G，2C4G 想上 large-v3 给 3.5G）：

```ini
[Unit]
Description=faster-whisper ASR service
[Service]
WorkingDirectory=/opt/asr
ExecStart=/opt/asr/venv/bin/uvicorn server:app --host 127.0.0.1 --port 8100
MemoryMax=1500M
CPUQuota=200%
Restart=on-failure
[Install]
WantedBy=multi-user.target
```

公网入口走 Caddy（Basic Auth + 上传体积限制；8100 永远不绑公网）：

```
# /etc/caddy/Caddyfile 追加
transcribe.example.com {
    encode zstd gzip
    request_body {
        max_size 512MB
    }
    basic_auth {
        admin <caddy hash-password 生成的哈希>
    }
    reverse_proxy 127.0.0.1:8100
}
```

大文件（几十 GB 的原始录音库）不走 HTTP 上传：挂 **Tailscale** 后 `scp` 进 `inbox/` 由批处理吃，或走 R2 拉取——HTTP 端点只服务小文件交互场景。

## 四、批处理管线：inbox → 夜间 cron → out → R2

```bash
# /opt/asr/batch.sh：扫 inbox，转写后归档
#!/usr/bin/env bash
set -euo pipefail
cd /opt/asr
for f in inbox/*.{mp3,m4a,wav,flac,ogg,webm,mkv} 2>/dev/null; do
  [ -e "$f" ] || continue
  # 统一转 16k 单声道（Whisper 原生采样率；见坑 5）
  ffmpeg -loglevel error -i "$f" -ar 16000 -ac 1 out/wav/$(basename "$f" .*)16k.wav
  curl -fsS -u admin:xxxxxxxx \
    -F "file=@out/wav/$(basename "$f" .*)16k.wav" -F "fmt=srt" \
    "http://127.0.0.1:8100/transcribe" >> out/batch.log
  rm -f "out/wav/$(basename "$f" .*)16k.wav" "$f"
done
```

cron 每晚 02:00 跑 `batch.sh`，成功后向 Healthchecks 发一次 ping（死信开关，见下）。**输出备份**：每周 restic 推 `/opt/asr/out`（纯文本，压缩后极小）→ Cloudflare R2（$0 egress），保留 7 代；SRT/JSON 是唯一有长期价值的资产，录音原件按各自策略另管。

## 五、监控与告警（3 条就够）

1. **Kuma HTTP 探活**：`http://127.0.0.1:8100/health`，down 2 分钟 = critical（ASR 挂了 = 整条转写管线停摆）。
2. **Healthchecks 死信开关**：`batch.sh` 成功后 ping 一次，`grace` 设 26h（比 24h 多 2h 容错）；过夜批处理没跑完/没跑 = 告警，比查日志快得多。
3. **磁盘水位**（cron 每 10 分钟查 `out/` 目录）：

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/asr/out | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/4/ping" \
  --data "status=down&message=asr/out ${USE}% > 80%（转写没归档 or R2 备份断了，见坑 3）"
```

**实测预期（VPS 规格决定跑哪个模型）**：

| 规格 | 推荐模型 | RTF（共享核，1× 为实时） | 100 小时/月处理耗时 | 内存 |
|------|:---:|:---:|:---:|:---:|
| 1C2G（共享核） | base int8 | ~1-1.5 | 3.5-5 天（分 4 晚） | ~0.5GB |
| 2C4G（共享核） | small int8 | ~0.8-1.5 | 1-2 天 | ~1GB |
| 2C4G（独占核） | small int8 / distil-large-v3 | ~0.4-0.6 | 0.5-1 天 | 1-1.5GB |
| 4C8G | large-v3 int8 | ~0.5-0.8 | <1 天 | ~3GB |

RTF 随时可测：`curl -fsS http://127.0.0.1:8100/transcribe` 传一段已知时长的音频，返回 JSON 里 `duration` 与墙上时间一比即得。

## 六、5 个坑

1. **共享核 VPS 的 RTF 陷阱**：$3-5 档 burst VPS 的 CPU 额度耗尽后 RTF 直接 >1（转写比播还慢）。对策：按上表降级模型（base int8 而非 large）、`beam_size=1`（搜索质量 4 束→1 束，快 20-30%，WER 略升），或给批处理加 `taskset -c` 绑核避开高峰；真扛不住就升 2C 或换固定核 VPS。
2. **语种自动误判 + 中英混合**：`language=None` 自动检测在短片段（<30s）上经常翻车——中文录音被识别成日语/越南语，出全篇乱码。对策：调用方显式传 `lang`；中英混杂/有专有名词的领域加 `initial_prompt`（喂 2-3 句领域样例文本，效果立竿见影）。
3. **large-v3 int8 在 1C2G 上 OOM**：large-v3 int8 实际吃 2.8-3.2GB（模型 + VAD + 解码缓冲），2GB 机器加 systemd MemoryMax 也会被 cgroup 杀掉。对策：1C2G 就用 small int8，要 large-v3 上 4C8G；MemoryMax 留 10% 余量（3GB 模型给 3.5G 硬顶）。
4. **授权边界：权重是 CC-BY-NC**：faster-whisper 与 CTranslate2 代码是 Apache-2.0，但 **OpenAI Whisper 模型权重是 CC BY-NC 4.0（非商业）**——个人/内部/开源项目随便用，做商用产品（给客户收费的转写服务）需另行评估：FunASR / PaddleSpeech（Apache-2.0 权重）可替代，或买 OpenAI 商用授权。上线前把这条过一遍法务。
5. **长音频时间戳漂移 + 采样率**：>1 小时的音频逐段解码，时间戳会漂移累积；输入非 16k 单声道时音高失真导致识别劣化。对策：批处理里 `ffmpeg -ar 16000 -ac 1` 统一重采样（管线已内置），长音频先 `ffmpeg -segment_time 1800` 切 30 分钟段再逐段转写、拼时间轴。

## 七、边界：什么时候该上托管 / GPU

- **需要实时流式转写（直播字幕、通话即时转写）** → faster-whisper 是批处理架构，低延迟流式要 `chunk_length + VAD` 自研或换 GPU VPS 跑 real-time 管线，本文路线不适用。
- **>1000 小时/月或要 1 分钟内出结果** → 单卡 4090 VPS（~$80-120/月）large-v3 可跑 10-20× 实时，还是比 API 便宜；纯 CPU VPS 别硬扛。
- **电话录音 + 强噪声（3G 语音质量）要求 <2% WER** → 换 distil-large-v3 或 large-v3 加领域微调，base/small 精度不够。
- 反向边界：稳定 100 小时/月以内、可过夜跑、非商用 → **1C2G CPU VPS 就是天花板，不需要 GPU、不需要 8C**；加内存（4G）比加核更能解锁 large-v3。

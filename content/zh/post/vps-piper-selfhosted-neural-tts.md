---
title: "云 TTS 按 $12-15/百万字符计费？Piper 神经 TTS 跑 VPS，$0 边际成本做有声书"
date: 2026-12-03
slug: vps-piper-selfhosted-neural-tts
tags: ["VPS", "Piper", "TTS", "语音合成", "Neural Speech", "自托管", "AI", "有声书", "云省钱", "DevOps"]
draft: false
image: /images/posts/vps-piper-selfhosted-neural-tts/featured.png
description: "Piper（VITS 神经 TTS，纯 CPU + ONNX Runtime）在 1C2G 起的小 VPS 上跑出 2-4 倍实时语音合成，1 核 30 分钟生成 1 小时有声书；$0 边际成本替代 OpenAI TTS / Azure Neural / Google N2 / ElevenLabs（$12-75/百万字符），年出 100 小时省 $700-3500。含 FastAPI 回环服务 + systemd cgroup 硬顶、章节批量管线（文本归一化 → 合成 → Opus 转码 → 删 WAV）、Kuma/Healthchecks 监控、音频库 restic 备份 R2，与 5 个坑（共享核 RTF 超 1、官方音色以英文为主、数字/单位不归一化读错、WAV 爆盘、音色文件许可证商用风险）+ 中文混合路线（Edge-TTS）与 GPU 克隆（GPT-SoVITS）边界。"
---

# 云 TTS 按 $12-15/百万字符计费？Piper 神经 TTS 跑 VPS，$0 边际成本做有声书

语音合成（TTS）看着是小事，真做起**批量有声书 / 播客旁白 / 课件配音**才知道贵：云厂商一律按**字符数**计费（约 $12-75/百万字符，HD/克隆音色更贵），一年出 100 小时（≈90 万词 ≈ 500 万字符）就是 **$700-3500**，而且每次合成都要把文本发给对方——内容还没发布就得先给人看。

你要的其实很简单：**文本进、WAV/Opus 出，可批量、可离线、边际 $0**。这套东西，**Piper** 在一台 1C2G（下限）/ 2C4G（舒适）的 VPS 上就能自托管跑起来。

**Piper**（OHF-Voice/piper1-gpl，VITS 架构 + ONNX Runtime）是纯 CPU 神经 TTS：模型 60-300MB，**不需要 GPU**，官方音色（en_US-ryan / amy / en_GB-alan 等）在 x86 单核上 2-4 倍实时（RTF 0.25-0.4），1 核 30 分钟出 1 小时成品。Python 包 `piper-tts` 一条装，FastAPI 15 行包成 API，批量管线就是"归一化 → 合成 → 转 Opus → 删 WAV"一条命令。

## 一、成本账：先算清楚再动手

场景：个人/小团队做英文有声书或播客配音，年产 100 小时（≈450 万字符起），需要稳定音色、批量生成、内容不外发。

| 方案 | 单价（约数） | 100h/年成本 | 备注 |
|------|:---:|:---:|------|
| OpenAI TTS（tts-1） | ~$15/百万字符 | ~$700 | HD 档 $30/百万，更贵 |
| Azure Neural TTS | ~$15/百万字符 | ~$750 | 有月度免费额度，超量计费 |
| Google Cloud TTS（N2） | ~$15-25/百万字符 | ~$750-1200 | Studio 档单价更高 |
| ElevenLabs | 订阅 $5-99/月 + 用量 | $200-1500 | 克隆音色最好，批量贵 |
| 本地 GPU + GPT-SoVITS | GPU VPS $30-80/月 | $360-960 | 中文音色好，但常驻烧钱 |
| **Piper @ 2C4G VPS** | **$0 边际** | **$60-120（VPS 年费）** | 批量/离线，音色固定够用 |

结论：量产场景 **$700-3500/年 → $60-120/年，省 $640-3400**；而且文本全程不出内网。前提是你能接受"Piper 音色库是固定的（几十套官方 + 社区微调），不像 ElevenLabs 可以克隆任意人声"——做固定人设的有声书/课件完全够。

**边界先说清**：Piper 是**离线/批量生成**定位，不是实时交互对话（那是流式云 TTS 的活）；中文优质音色要靠混合路线（第七节坑 2 + 第八节）。

## 二、Piper 是什么：一个 60MB 模型压住整条合成

| 组件 | 说明 |
|------|------|
| 声学模型 | VITS（变分自编码器 + 归一化流），单次前向出波形，无需自回归循环 |
| 推理引擎 | ONNX Runtime，纯 CPU，无 CUDA 依赖 |
| 模型档位 | low（~20M，快）/ medium（~61M，默认推荐）/ high/extra-high（~300M，更润、更慢） |
| 音色 | HuggingFace `rhasspy/piper-voices` 下载，`en_US-ryan-medium`（男）、`en_US-amy-medium`（女）、`en_GB-alan` 等，多语种 |
| 输入 | 纯文本（不做 SSML 解析），stdin/CLI/HTTP 均可 |

关键认知：Piper 的"快"不是玄学——VITS 一次前向直接出整段波形（非自回归逐 token 生成），所以**整章一次性合成**比逐句拼接自然，1 核 30 分钟出 1 小时是实测水平。代价是**单次输出上限**：一次喂太长文本（数万字）会顶满内存，批量管线必须按章节切段（下面第三、四节给）。

## 三、部署：FastAPI + systemd + cgroup（Debian 12 / Ubuntu 22.04+）

**1. 装运行时（1C2G 下限 / 2C4G 舒适）**

```bash
sudo apt install python3.11 python3.11-venv ffmpeg
mkdir -p /opt/piper && cd /opt/piper
python3.11 -m venv .venv && .venv/bin/pip install piper-tts fastapi uvicorn
.venv/bin/python -m piper.download_voices en_US-ryan-medium   # 音色下到 ./voices
.venv/bin/piper -m voices/en_US-ryan-medium -f test.wav "Hello, this is a test."
```

**2. 15 行 HTTP 服务（只绑回环）**

`/opt/piper/app.py`：

```python
from fastapi import FastAPI, Body
from piper import PiperVoice

app = FastAPI()
voice = PiperVoice.load("voices/en_US-ryan-medium")

@app.post("/tts")
def tts(text: str = Body(..., embed=True)):
    import io, wave, subprocess
    wav = io.BytesIO()
    voice.synthesize(text, wav)
    wav.seek(0)
    opus = io.BytesIO()
    subprocess.run(["ffmpeg", "-y", "-i", "pipe:0", "-codec:a", "libopus",
                    "-b:a", "64k", "pipe:1"], input=wav.read(),
                   stdout=opus, check=True)   # 直接出 64kbps Opus，不落盘 WAV
    return {"opus": opus.getbuffer().hex(), "kb": len(opus.getvalue()) // 1024}
```

```bash
.venv/bin/uvicorn app:app --host 127.0.0.1 --port 5500
```

**3. systemd + cgroup 硬顶**

`/etc/systemd/system/piper.service`（保住小 VPS 上的邻居）：

```ini
[Unit]
Description=Piper TTS API
After=network.target

[Service]
WorkingDirectory=/opt/piper
ExecStart=/opt/piper/.venv/bin/uvicorn app:app --host 127.0.0.1 --port 5500
MemoryMax=512M          # medium 模型运行 ~150-300MB，留一倍余量
CPUQuota=100%          # 合成时吃满 1 核，不许抢整机
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now piper && systemctl status piper
```

**4. 对外访问：Caddy 只开内网 + Basic Auth（公网批处理走 Tailscale）**

```
# /etc/caddy/Caddyfile
piper.yourdomain.com {
    @auth basic_auth
    handle @auth {
        basic_auth
        reverse_proxy 127.0.0.1:5500
    }
    handle {
        respond "auth required" 401
    }
}
```

远程批量任务（另一台机器 / 手机）走 [Tailscale 零配置私有网](/zh/post/vps-tailscale-zero-config-remote-access/) 打 `100.x` 回环地址，**公网永远只认 Basic Auth**。

## 四、批量有声书管线：归一化 → 合成 → Opus → 删中间产物

`/opt/piper/batch.sh`（每章一个 Opus，WAV 不过夜）：

```bash
#!/usr/bin/env bash
set -euo pipefail
BOOK="$1"; OUT="/opt/piper/out/$(basename "$BOOK")"
mkdir -p "$OUT"
# 1) 文本归一化：数字/单位/百分比/URL → 口语写法（关键，见坑 3）
normalize.sh "$BOOK" > "$OUT/plain.txt"
# 2) 按 markdown 二级标题切章，逐章合成（单章建议 < 8k 词）
awk -v o="$OUT" 'BEGIN{f=sprintf("%s/ch_%02d",o,0)} /^## /{f=sprintf("%s/ch_%02d",o,++n)} {print > f}' "$OUT/plain.txt"
for c in "$OUT"/ch_*; do
  .venv/bin/piper -m voices/en_US-ryan-medium -f "$c.wav" "$(cat "$c")" &>/dev/null
  ffmpeg -y -i "$c.wav" -codec:a libopus -b:a 64k "$c.opus"
  rm -f "$c.wav"     # 3) 立刻删 WAV（2.6MB/分钟，不删爆盘）
done
curl -m 10 "https://hc-ping.yourdomain.com/ping/$(cat /opt/piper/last_run)" >/dev/null  # 4) Healthchecks 收尾 ping
```

配套：

- **输出走独立目录**（`/opt/piper/out`），磁盘 > 80% 告警（Kuma 或 Prometheus textfile，同 [Uptime Kuma](/zh/post/uptime-kuma-monitoring-status-page/) 套路）。
- **夜间备份**：restic 把 `out/` 增量推到 Cloudflare R2（出口费 $0），见 [restic 自动化备份 S3](/zh/post/vps-restic-automated-backup-s3/) 与 [R2 零出口费](/zh/post/cloudflare-r2-zero-egress/)。成品 Opus 30MB/小时，一年 100 小时 ≈ 3GB，R2 存储费 <$1。
- **发布**：Opus 直接进播放器（VLC / 播客 App 通吃），要 m4a 换 ffmpeg 参数即可。

## 五、监控与告警（3 条就够）

| 告警 | 探针 | 级别 |
|------|------|------|
| Piper API 掉线 | Kuma 对 `piper.yourdomain.com` HTTP/200 | critical |
| 批量任务没跑完 | Healthchecks 死开关（batch.sh 尾部 ping，超时 = 任务挂了/卡死） | warning |
| 音频盘爆 | `/opt/piper/out` 所在盘 > 80% | critical（TTL 兜底前兆，先删老书再扩容） |

告警收口走 [Gotify](/zh/post/vps-gotify-selfhosted-realtime-alerts/) 或 [Healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 推 Telegram，和站内其他自托管服务同一套路。

## 六、实测预期（2C4G 或 1C2G VPS）

| 指标 | 数值（medium 音色，x86） |
|------|------|
| 空闲内存 | ~150-300MB（Python + ONNX Runtime + 模型） |
| 合成速度 | RTF 0.25-0.4（1 核）→ 30 分钟出 1 小时；low 档 RTF ~0.1-0.2 更快 |
| 输出体积 | WAV 2.6MB/分钟 → Opus 64kbps ≈ 30MB/小时 |
| 单本 10h 有声书 | 生成 ~5-15 分钟，磁盘峰值 ~2.6GB（WAV 未删时）→ 最终 300MB Opus |
| 成本 | VPS $5-10/月，合成本身 $0 |

## 七、5 个坑

1. **共享/低端核 RTF 超 1**：$3 档共享 1C（1GHz 基频、被邻居抢核）的 VPS 上 medium 模型可能比实时还慢。交互场景换 low 模型或 2 核机；纯离线批量无所谓（挂机跑就行，别用突发性能实例跑批量，积分耗尽直接卡死）。
2. **官方音色以英文为主，中文音色少且质量参差**：`piper-voices` 里中文是社区微调，做英文内容没问题；主产物是**中文有声书**就换混合路线：中文走 Edge-TTS（$0 在线，质量高）或 GPT-SoVITS（GPU VPS，可克隆），英文/多语种走 Piper。别硬套官方中文音色发成品。
3. **生文本直接进 TTS → 数字读错**：`"123.45"`、`"10%"`、`"2026"`、URL、缩写会被读成字母/读错。管线第一步必须是归一化（数字转口语、单位展开、URL 替换成"链接"），这是有声书质量的分水岭。
4. **WAV 不落手 = 爆盘**：10 小时书 = 1.5GB WAV，连跑几本直接顶穿 40GB 盘。合成完立刻转 Opus + `rm *.wav`（第四节脚本已带），并配磁盘告警。
5. **音色文件 ≠ 代码许可**：Piper 代码 MIT/GPL，但 `piper-voices` 里各音色文件**单独带 LICENSE**，部分（尤其社区微调）只允许非商用。做付费有声书/商用课程前逐个查 `voices/xxx-medium.onnx.json` 里的 license 字段，来源不明的克隆音色别商用。

## 八、边界：何时留在云端 / 上 GPU

- **要克隆特定人声 / 情绪化朗读**：Piper 音色库是固定的；要克隆上 ElevenLabs 或自建 GPT-SoVITS（GPU VPS $30-80/月）。
- **要实时交互对话（语音助手/客服）**：Piper 是整段前向、非流式，首字延迟不适合对话；走云 TTS 流式或 GPU 小模型。
- **中文为主且要精品**：中文用 Edge-TTS（$0、在线、质量最高）打底，Piper 管英文多语种，两条管线并存——这是中文场景的最优解。
- **产量 < 10 小时/年**：云 TTS 免费额度（Azure 100 万字符/月等）就够，没必要开一台 VPS 养管线。

---

*本文基于 Piper / piper1-gpl（VITS + ONNX Runtime）与 2026-12 各 TTS 厂商公开定价（OpenAI/Azure/Google/ElevenLabs 按每百万字符计费，约数，以官网为准）。*

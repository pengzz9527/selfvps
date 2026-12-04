---
title: "Speech-to-Text Billed Per Minute? Self-Host faster-whisper on a 1C2G VPS at $0 Marginal Cost"
date: 2026-12-04
slug: vps-faster-whisper-selfhosted-asr
tags: ["VPS", "faster-whisper", "ASR", "Speech-to-Text", "Whisper", "CTranslate2", "Self-hosting", "Cloud Cost Savings", "AI", "Batch Processing"]
draft: false
image: /images/posts/vps-faster-whisper-selfhosted-asr/featured.png
description: "faster-whisper (CTranslate2 engine + int8 quantization, 4-5x faster than openai-whisper) on a 1C2G/2C4G CPU VPS at $0 marginal cost, replacing OpenAI/Azure/Google speech-to-text APIs ($0.003-0.016/min; 100 h/mo = $18-96/mo, $216-1150/yr). 15-minute deploy: venv + FastAPI loopback service (SRT/VTT/JSON output) + systemd MemoryMax hard cap + Caddy Basic Auth edge; nightly cron batch over an inbox dir + restic backup to R2; 3 alerts (Kuma /health, Healthchecks dead-man's switch, out/ disk >80%); 5 pitfalls (shared-core RTF>1, language mis-detection, large-v3 int8 3GB OOM, OpenAI CC-BY-NC weights license, long-file timestamp drift); boundary: batch/offline only, not real-time streaming; >1000 h/mo move to a GPU VPS."
---

# Speech-to-Text Billed Per Minute? Self-Host faster-whisper on a 1C2G VPS at $0 Marginal Cost

Managed speech-to-text (ASR) APIs all bill **per audio minute**: OpenAI Whisper API $0.006/min, Azure Speech ~$0.003/min, Google STT V3 / Chirp up to ~$0.016/min. At 100 hours a month (a podcast, a few hundred phone calls, a team's meeting recordings) that is **$18-96/mo** — **$216-1150 a year** — most of which is GPU inference premium and data-egress anxiety, not money you *have* to pay.

ASR is one of the best self-hosting ROI scenarios: **CPU-only, quantization-friendly memory footprint, text output (naturally cheap to store in R2)**. faster-whisper turns int8 small models into usable throughput on a 1C2G (minimum) / 2C4G (comfortable) VPS at **$0 marginal cost** (attached to an existing VPS), or $5-9/mo on a dedicated 2C4G box.

## 1. The Cost Math: Do It Before You Build

Scenario: ~100 h of audio per month (podcasts, call recordings, meetings, courses); timestamped text/SRT output; not real-time (batch can run overnight).

| Option | Unit price (approx.) | 100 h/mo | Notes |
|------|:---:|:---:|------|
| OpenAI whisper-1 API | $0.006/min | $36 | Timestamps included; audio leaves your infra |
| OpenAI gpt-4o-mini-transcribe | $0.003/min | $18 | Cheaper, but accuracy below official whisper-1 |
| Azure Speech | ~$0.003/min | ~$20 | Enterprise Azure lock-in |
| Google STT V3 / Chirp | ~$0.010-0.016/min | $60-96 | Billed per 15s granularity |
| **Self-hosted faster-whisper (existing 1C2G VPS)** | **$0** | **$0** | ~1GB RAM + overnight CPU quota |
| **Self-hosted (dedicated 2C4G VPS)** | $5-9/mo | **$5-9** | Replaces all of the above |

**Saves $200-1100/yr**, and recordings never leave your server (phone-call and meeting compliance just disappears). Note: the real value of managed APIs is **elasticity (1000-hour bursts without waiting) + zero ops** — if your volume is steady and overnight batch is fine, self-hosting is the rational choice.

## 2. What Is faster-whisper: CTranslate2 + int8 + VAD

**faster-whisper** (Systran, Apache-2.0) rewrites OpenAI Whisper inference on the **CTranslate2** engine:

- **4-5x faster than openai-whisper** (the original PyTorch implementation) on CPU, with ~4x lower memory (official numbers).
- **int8 quantization** (`compute_type="int8"`): another ~40% memory cut, typically <1% WER loss — the CPU default.
- **Silero VAD front-end** (`vad_filter=True`): silence is cut before decoding; long files speed up 20-30% and empty-segment garbage disappears.
- Model ladder: `tiny` → `base` → `small` → `distil-large-v3` → `large-v3`, int8 footprint ≈ **0.5GB / 0.5GB / 1GB / 1.5GB / 3GB** (incl. service + VAD overhead).

One line: **same model, 4-5x faster, 1/4 the memory, CPU-only** — ASR built for a $5 VPS.

## 3. Deployment: venv + FastAPI + systemd (Debian 12 / Ubuntu 22.04+, 1C2G up)

```bash
# 0) Directories
mkdir -p /opt/asr/{inbox,out,model}

# 1) venv install (ctranslate2 pulls onnxruntime for the VAD)
python3 -m venv /opt/asr/venv
/opt/asr/venv/bin/pip install faster-whisper fastapi "uvicorn[standard]" python-multipart

# 2) Pre-download model (first run ~1GB; large-v3 int8 ~3GB — 1C2G should use small)
/opt/asr/venv/bin/python -c "
from faster_whisper import WhisperModel
WhisperModel('small', device='cpu', compute_type='int8')"
```

`/opt/asr/server.py` (15-line core; SRT / VTT / JSON out; service bound to loopback only):

```python
from fastapi import FastAPI, UploadFile
from faster_whisper import WhisperModel
import uuid, json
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
                                  beam_size=1)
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

systemd unit `/etc/systemd/system/asr.service` (**the MemoryMax hard cap is what keeps it from OOM-killing neighbors**):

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

Public edge via Caddy (Basic Auth + upload size cap; 8100 never exposed):

```
# /etc/caddy/Caddyfile
transcribe.example.com {
    encode zstd gzip
    request_body {
        max_size 512MB
    }
    basic_auth {
        admin <hash from `caddy hash-password`>
    }
    reverse_proxy 127.0.0.1:8100
}
```

For big raw libraries (tens of GB) don't push HTTP uploads: attach **Tailscale** and `scp` into `inbox/` for the batch job, or fetch from R2 — the HTTP endpoint is for small-file interactive use only.

## 4. Batch Pipeline: inbox → nightly cron → out → R2

```bash
# /opt/asr/batch.sh — scan inbox, transcribe, archive
#!/usr/bin/env bash
set -euo pipefail
cd /opt/asr
for f in inbox/*.{mp3,m4a,wav,flac,ogg,webm,mkv} 2>/dev/null; do
  [ -e "$f" ] || continue
  # Normalize to 16k mono (Whisper's native rate; see pitfall 5)
  ffmpeg -loglevel error -i "$f" -ar 16000 -ac 1 out/wav/$(basename "$f" .*)16k.wav
  curl -fsS -u admin:xxxxxxxx \
    -F "file=@out/wav/$(basename "$f" .*)16k.wav" -F "fmt=srt" \
    "http://127.0.0.1:8100/transcribe" >> out/batch.log
  rm -f "out/wav/$(basename "$f" .*)16k.wav" "$f"
done
```

Cron runs `batch.sh` at 02:00; on success it pings Healthchecks once (dead-man's switch, below). **Output backup**: weekly restic push of `/opt/asr/out` (pure text, tiny compressed) → Cloudflare R2 ($0 egress), 7 generations. SRT/JSON is the only asset with long-term value; source recordings follow their own policy.

## 5. Monitoring & Alerts (3 Is Enough)

1. **Kuma HTTP probe**: `http://127.0.0.1:8100/health`, down 2 min = critical (ASR down = whole pipeline down).
2. **Healthchecks dead-man's switch**: `batch.sh` pings on success; set `grace` to 26h (2h slack past the 24h cycle). Overnight batch that didn't finish = alert, much faster than log-scraping.
3. **Disk watermark** (cron every 10 min, `df` on `out/`):

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/asr/out | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/5/ping" \
  --data "status=down&message=asr/out ${USE}% > 80% (transcriptions not archiving or R2 backup broken, see pitfall 3)"
```

**Expected performance (VPS size picks the model)**:

| Tier | Recommended model | RTF (shared core; 1x = realtime) | 100 h/mo processing | RAM |
|------|:---:|:---:|:---:|:---:|
| 1C2G (shared) | base int8 | ~1-1.5 | 3.5-5 days (split across 4 nights) | ~0.5GB |
| 2C4G (shared) | small int8 | ~0.8-1.5 | 1-2 days | ~1GB |
| 2C4G (dedicated) | small int8 / distil-large-v3 | ~0.4-0.6 | 0.5-1 day | 1-1.5GB |
| 4C8G | large-v3 int8 | ~0.5-0.8 | <1 day | ~3GB |

Measure RTF any time: curl a known-duration clip through `/transcribe` and divide the JSON `duration` by wall time.

## 6. Five Pitfalls

1. **Shared-core RTF trap**: on a $3-5 burst VPS the CPU quota can drain and RTF goes >1 (transcription slower than playback). Counter: downgrade model (base int8, not large), `beam_size=1` (20-30% faster, slightly worse WER), `taskset -c` to pin cores away from peaks; or upgrade to 2C / a fixed-core plan.
2. **Language auto-detect + mixed zh/en**: `language=None` fails hard on short clips (<30s) — Chinese audio gets flagged as Japanese/Vietnamese and the output is a wall of garbage. Counter: callers pass `lang` explicitly; for mixed or domain-heavy audio add `initial_prompt` (2-3 sample sentences of domain text; the accuracy jump is immediate).
3. **large-v3 int8 OOMs on 1C2G**: large-v3 int8 actually eats 2.8-3.2GB (model + VAD + decode buffers); on a 2GB box even a systemd MemoryMax cap just means cgroup kills it. Counter: small int8 on 1C2G, large-v3 on 4C8G; leave ~10% headroom (3.5G cap for a 3GB model).
4. **License boundary: weights are CC-BY-NC**: faster-whisper and CTranslate2 code are Apache-2.0, but the **OpenAI Whisper model weights are CC BY-NC 4.0 (non-commercial)** — fine for personal/internal/open-source use; commercial products (paid transcription services) need evaluation: FunASR / PaddleSpeech (Apache-2.0 weights) as alternatives, or OpenAI commercial licensing. Run this past legal before shipping.
5. **Long-file timestamp drift + sample rate**: hour-plus files drift segment timestamps as decoding accumulates; non-16k-mono input distorts pitch and degrades accuracy. Counter: the batch pipeline already re-samples with `ffmpeg -ar 16000 -ac 1`; pre-split long files with `ffmpeg -segment_time 1800` (30-min chunks), transcribe per chunk, re-stitch the timeline.

## 7. Boundaries: When to Use Managed / GPU

- **Real-time streaming (live captions, in-call transcription)** → faster-whisper is a batch architecture; low-latency streaming means rolling VAD chunks or a GPU real-time pipeline — this post's route doesn't apply.
- **>1000 h/mo, or "result within 1 minute" SLAs** → a single 4090 GPU VPS (~$80-120/mo) runs large-v3 at 10-20x realtime and is still cheaper than APIs; don't brute-force it on CPU.
- **Noisy 3G call quality with <2% WER requirements** → distil-large-v3 or large-v3 with domain fine-tuning; base/small won't get there.
- Reverse boundary: steady ≤100 h/mo, overnight batch, non-commercial → **a 1C2G CPU VPS is the ceiling; no GPU, no 8C needed**; adding RAM (4G) unlocks large-v3 better than adding cores does.

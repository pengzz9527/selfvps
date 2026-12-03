---
title: "Cloud TTS at $12-15 per Million Chars? Run Piper Neural TTS on a VPS at $0"
date: 2026-12-03
slug: vps-piper-selfhosted-neural-tts
tags: ["VPS", "Piper", "TTS", "Text-to-Speech", "Neural Speech", "Self-hosting", "AI", "Audiobooks", "Cost Savings", "DevOps"]
draft: false
image: /images/posts/vps-piper-selfhosted-neural-tts/featured.png
description: "Piper (VITS neural TTS, pure CPU + ONNX Runtime) synthesizes speech at 2-4x realtime on a 1C2G VPS — one core produces an hour of audiobook in ~30 min. $0 marginal cost replacing OpenAI TTS / Azure Neural / Google N2 / ElevenLabs ($12-75 per 1M chars), saving $700-3500/yr at 100h of output. Includes a 15-line FastAPI loopback service + systemd cgroup caps, a chapter batch pipeline (text normalization -> synthesis -> Opus encode -> delete WAV), Kuma/Healthchecks alerts, restic backup of the audio library to R2, plus 5 pitfalls (shared-core RTF > 1, English-only official voices, numbers/units misread without normalization, WAV disk-fill, voice-file licensing) and the Chinese hybrid path (Edge-TTS / GPT-SoVITS)."
---

# Cloud TTS at $12-15 per Million Chars? Run Piper Neural TTS on a VPS at $0

Text-to-speech looks cheap until you actually produce **audiobooks, podcast narration, or course voice-overs in bulk**: every cloud provider bills by **character count** (~$12-75 per 1M chars, HD/cloned voices cost more), and 100 hours a year (~900k words ≈ 5M chars) comes out to **$700-3500** — plus every synthesis call ships your pre-release text to a third party.

What you actually need is boring: **text in, Opus/WAV out, batch, offline, $0 marginal**. That's exactly what **Piper** gives you on a 1C2G (floor) / 2C4G (comfortable) VPS.

**Piper** (OHF-Voice/piper1-gpl, VITS architecture + ONNX Runtime) is a CPU-only neural TTS: 60-300MB models, **no GPU**, official voices (en_US-ryan / amy, en_GB-alan, etc.) running at 2-4x realtime on a single x86 core (RTF 0.25-0.4), so one core produces an hour of finished audio in ~30 minutes. The `piper-tts` Python package installs in one line, a 15-line FastAPI wrapper turns it into an API, and the batch pipeline is just "normalize → synthesize → encode Opus → delete WAV".

## 1. The Cost Math: Do It Before You Build

Scenario: a solo creator or small team producing English audiobooks/podcast narration, ~100 hours a year (≈4.5M chars), needing a consistent voice, batch generation, and no content leaving your network.

| Option | Unit price (approx.) | 100h/yr cost | Notes |
|------|:---:|:---:|------|
| OpenAI TTS (tts-1) | ~$15/1M chars | ~$700 | HD tier $30/1M, pricier |
| Azure Neural TTS | ~$15/1M chars | ~$750 | monthly free tier, then metered |
| Google Cloud TTS (N2) | ~$15-25/1M chars | ~$750-1200 | Studio tier is pricier per char |
| ElevenLabs | $5-99/mo subs + usage | $200-1500 | best clones, expensive at volume |
| Local GPU + GPT-SoVITS | GPU VPS $30-80/mo | $360-960 | great Chinese voices, but always-on burn |
| **Piper @ 2C4G VPS** | **$0 marginal** | **$60-120 (VPS/year)** | batch/offline, fixed voice cast |

Verdict: at production scale **$700-3500/yr → $60-120/yr, saving $640-3400** — and your manuscripts never leave the intranet. The trade-off: Piper's voice cast is fixed (dozens of official + community fine-tunes), unlike ElevenLabs where you can clone any voice. For a fixed narrator persona it's more than enough.

**Boundary up front**: Piper is an **offline/batch** generator, not a real-time conversational system (that's streaming cloud TTS territory). Quality Chinese voices need the hybrid path (Pitfall 2 + Section 8).

## 2. What Piper Is: One 60MB Model Runs the Whole Synthesis

| Component | What it does |
|------|------|
| Acoustic model | VITS (VAE + normalizing flow): one forward pass outputs the whole waveform, no autoregressive loop |
| Inference engine | ONNX Runtime, pure CPU, no CUDA |
| Model sizes | low (~20M, fast) / medium (~61M, default rec) / high/extra-high (~300M, smoother, slower) |
| Voices | HuggingFace `rhasspy/piper-voices`: `en_US-ryan-medium` (male), `en_US-amy-medium` (female), `en_GB-alan`, multilingual |
| Input | Plain text (no SSML), via stdin/CLI/HTTP |

Key insight: Piper's speed isn't magic — VITS emits the entire clip in one forward pass (non-autoregressive), so **synthesizing a whole chapter at once** sounds better than stitching sentences, and 1 core producing an hour in 30 minutes is measured behavior. The cost: a single very long input (tens of thousands of words) will max out memory, so the batch pipeline must chunk by chapter (Sections 3-4).

## 3. Deployment: FastAPI + systemd + cgroup (Debian 12 / Ubuntu 22.04+)

**1. Runtime (1C2G floor / 2C4G comfortable)**

```bash
sudo apt install python3.11 python3.11-venv ffmpeg
mkdir -p /opt/piper && cd /opt/piper
python3.11 -m venv .venv && .venv/bin/pip install piper-tts fastapi uvicorn
.venv/bin/python -m piper.download_voices en_US-ryan-medium   # voices land in ./voices
.venv/bin/piper -m voices/en_US-ryan-medium -f test.wav "Hello, this is a test."
```

**2. 15-line HTTP service (loopback only)**

`/opt/piper/app.py`:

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
                   stdout=opus, check=True)   # straight to 64kbps Opus, never touches disk
    return {"opus": opus.getbuffer().hex(), "kb": len(opus.getvalue()) // 1024}
```

```bash
.venv/bin/uvicorn app:app --host 127.0.0.1 --port 5500
```

**3. systemd + cgroup hard caps (protects your VPS neighbors)**

`/etc/systemd/system/piper.service`:

```ini
[Unit]
Description=Piper TTS API
After=network.target

[Service]
WorkingDirectory=/opt/piper
ExecStart=/opt/piper/.venv/bin/uvicorn app:app --host 127.0.0.1 --port 5500
MemoryMax=512M          # medium model runs ~150-300MB, one headroom buffer
CPUQuota=100%          # synthesis eats one full core, never the whole box
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl enable --now piper && systemctl status piper
```

**4. Public access: Caddy, intranet-only + Basic Auth (remote batch jobs via Tailscale)**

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

Remote batch jobs (another box / your phone) reach the loopback address through [Tailscale's zero-config private mesh](/en/post/vps-tailscale-zero-config-remote-access/) on the `100.x` range — **the public edge only ever sees Basic Auth**.

## 4. Batch Audiobook Pipeline: Normalize → Synthesize → Opus → Delete Intermediates

`/opt/piper/batch.sh` (one Opus per chapter, WAVs never survive the night):

```bash
#!/usr/bin/env bash
set -euo pipefail
BOOK="$1"; OUT="/opt/piper/out/$(basename "$BOOK")"
mkdir -p "$OUT"
# 1) Normalize: numbers/units/percentages/URLs -> spoken form (critical, see Pitfall 3)
normalize.sh "$BOOK" > "$OUT/plain.txt"
# 2) Split on markdown H2, synthesize chapter by chapter (< 8k words/chapter)
awk -v o="$OUT" 'BEGIN{f=sprintf("%s/ch_%02d",o,0)} /^## /{f=sprintf("%s/ch_%02d",o,++n)} {print > f}' "$OUT/plain.txt"
for c in "$OUT"/ch_*; do
  .venv/bin/piper -m voices/en_US-ryan-medium -f "$c.wav" "$(cat "$c")" &>/dev/null
  ffmpeg -y -i "$c.wav" -codec:a libopus -b:a 64k "$c.opus"
  rm -f "$c.wav"     # 3) delete the WAV immediately (2.6MB/min, don't let it fill the disk)
done
curl -m 10 "https://hc-ping.yourdomain.com/ping/$(cat /opt/piper/last_run)" >/dev/null  # 4) Healthchecks closing ping
```

Supporting pieces:

- **Output on its own tree** (`/opt/piper/out`); alert at >80% disk (Kuma or a Prometheus textfile collector, same pattern as [Uptime Kuma](/en/post/uptime-kuma-monitoring-status-page/)).
- **Nightly backup**: restic pushes `out/` incrementally to Cloudflare R2 ($0 egress) — see [restic automated S3 backup](/en/post/vps-restic-automated-backup-s3/) and [R2 zero egress](/en/post/cloudflare-r2-zero-egress/). Finished Opus is 30MB/hour, so a year of 100h ≈ 3GB, R2 storage under $1.
- **Delivery**: Opus plays everywhere (VLC / podcast apps); swap the ffmpeg args for m4a if you need AAC.

## 5. Monitoring & Alerts (Three Is Enough)

| Alert | Probe | Severity |
|------|------|------|
| Piper API down | Kuma HTTP/200 on `piper.yourdomain.com` | critical |
| Batch job didn't finish | Healthchecks dead-man's switch (batch.sh pings at the end; timeout = job hung/dead) | warning |
| Audio disk filling | partition holding `/opt/piper/out` > 80% | critical (leading indicator: prune old books before expanding) |

Alerts route to Telegram via [Gotify](/en/post/vps-gotify-selfhosted-realtime-alerts/) or [Healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/), same pattern as the rest of the self-hosted fleet.

## 6. Measured Expectations (2C4G or 1C2G VPS)

| Metric | Value (medium voice, x86) |
|------|------|
| Idle memory | ~150-300MB (Python + ONNX Runtime + model) |
| Synthesis speed | RTF 0.25-0.4 (1 core) → 1 hour of audio in ~30 min; low tier RTF ~0.1-0.2, faster |
| Output size | WAV 2.6MB/min → Opus 64kbps ≈ 30MB/hour |
| 10-hour book | ~5-15 min to generate, ~2.6GB peak disk (WAVs before cleanup) → 300MB final Opus |
| Cost | VPS $5-10/mo, synthesis itself $0 |

## 7. Five Pitfalls

1. **Shared/budget cores: RTF > 1** — on a $3 shared-vCPU box (1GHz base, noisy neighbors) the medium model can be *slower* than realtime. For interactive use switch to the low model or 2 cores; offline batch doesn't care (just let it run — and don't run batches on burst instances, you'll exhaust credits and hang).
2. **Official voices are mostly English; Chinese coverage is thin** — the Chinese entries in `piper-voices` are community fine-tunes of uneven quality. If the main deliverable is **Chinese audiobooks**, use the hybrid path: Chinese via Edge-TTS ($0, online, high quality) or GPT-SoVITS (GPU VPS, clonable), English/multilingual via Piper. Don't ship finished products on stock Chinese voices.
3. **Raw text straight into TTS → numbers get mangled**: `"123.45"`, `"10%"`, `"2026"`, URLs and abbreviations get letterized or misread. Normalization (numbers → spoken form, units expanded, URLs replaced with "link") must be step one of the pipeline — this is the dividing line between audiobook quality.
4. **WAVs you don't delete = filled disk**: a 10h book is 1.5GB of WAV; a few back-to-back books will blow through a 40GB volume. Encode to Opus + `rm *.wav` immediately (Section 4's script does this) and wire up the disk alert.
5. **Voice files ≠ code license**: Piper's code is MIT/GPL, but each voice in `piper-voices` carries its **own LICENSE**, and some (especially community fine-tunes) are non-commercial only. Before selling audiobooks or commercial courses, check the license field in each voice's `.json`; never ship a cloned voice with unknown provenance.

## 8. Boundaries: When to Stay on the Cloud or Move to GPU

- **Cloning a specific voice / expressive reading**: Piper's cast is fixed; go ElevenLabs or self-host GPT-SoVITS (GPU VPS $30-80/mo).
- **Real-time conversational voice (assistant/IVR)**: Piper is whole-clip, non-streaming — first-byte latency is wrong for dialogue. Use streaming cloud TTS or a small GPU model.
- **Chinese-first, premium quality**: use Edge-TTS ($0, online, best quality) for Chinese and keep Piper for English/multilingual — two pipelines coexisting is the optimal Chinese setup.
- **Under ~10h/year**: cloud free tiers (Azure's 1M chars/month etc.) cover it; don't run a VPS for the pipeline.

---

*Based on Piper / piper1-gpl (VITS + ONNX Runtime) and public 2026-12 pricing of major TTS vendors (OpenAI/Azure/Google/ElevenLabs per-1M-char pricing; approximate, check official sites).*

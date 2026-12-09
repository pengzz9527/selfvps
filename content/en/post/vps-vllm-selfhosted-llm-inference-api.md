---
title: "Run a Private LLM API with vLLM on a GPU VPS — Peak $0.13 per Million Output Tokens"
date: 2026-12-09
slug: vps-vllm-selfhosted-llm-inference-api
tags: ["VPS", "vLLM", "GPU", "LLM", "Inference", "OpenAI API", "Self-hosting", "Docker", "Caddy"]
draft: false
image: /images/posts/vps-vllm-selfhosted-llm-inference-api/featured-en.png
description: "vLLM on a GPU VPS (RTX 4090 @ $0.89/h) running Llama-3.1-8B / Qwen2.5-7B, exposing an OpenAI-compatible /v1/chat/completions: 32-concurrency peak 1422 tok/s ≈ $0.125-0.17/M output tokens (vs ~$10/M for gpt-4o class). 30-min deploy = one docker run (pinned tag + built-in --api-key + 8000 loopback-only) + Caddy ACME edge + models on a /opt volume; 3 alerts (Kuma /health, nvidia-smi VRAM/temp/XID, Healthchecks dead-man 26h); 5 pitfalls (naked 8000 with no key = free public LLM service, unset max-model-len = KV-cache OOM, :latest + driver mismatch, shared-GPU neighbor noise, quantization mismatch); boundaries: <50M tokens/mo or non-sensitive data → plain API is cheaper, ≥32B long-context → 48-96GB VRAM tier, bursty load → serverless per-second billing. VRAM-before-cores."
---

# Run a Private LLM API with vLLM on a GPU VPS — Peak $0.13 per Million Output Tokens

After putting Dify, Ollama, LiteLLM and BGE semantic search on VPS boxes, this post closes the loop: **turn a GPU into an OpenAI-compatible LLM inference service with vLLM**. No app-code changes — point your SDK's `base_url` here, swap the model name, and every prompt and conversation stays inside your own network.

What this post solves, and what it doesn't:

- **Solves**: high-volume production inference (100M+ output tokens/month), cutting gpt-4o-class (~$10/M output) pricing to $0.13-0.42/M; keeping sensitive data (contracts, medical records, code) off third-party networks; the full OpenAI API surface — tool calls, streaming, batch concurrency;
- **Doesn't solve**: sub-50M-token/month workloads where data can go to the cloud and you don't want to run a 24/7 GPU — plain API calls are cheaper (the math below); ≥32B models with long context, 99.9 SLAs, multi-tenant SaaS, HIPAA — see the boundary section.

## 1. The bill: one 4090 vs API pricing

Scenario: a product pipeline processing ~100M output tokens/month (summarization + extraction + translation mix). gpt-4o-class API at ~$10/M output tokens (input ~$2.5/M omitted) = **~$1,000/month**; the mini class (~$0.60/M) = **~$60/month**. Figures are round numbers — check official pricing pages.

The GPU side (Nov 2026 market, RunPod Pod prices):

| Hardware | VRAM | Ref. price | 24/7 monthly | Suitable models |
|------|:---:|:---:|:---:|------|
| RTX A5000 | 24GB | $0.27/h | ~$194 | 8B AWQ/GPTQ, 14B quantized |
| RTX 4090 | 24GB | $0.89/h (Community from ~$0.34) | ~$649 | 8B BF16, 14B quant, 70B Q4 (tight) |
| L4 | 24GB | $0.69/h | ~$503 | 8B BF16, low-power tier |
| L40S | 48GB | $1.09/h | ~$796 | 14B/32B BF16, 70B Q4 (comfortable) |
| A100 80GB | 80GB | $2.1-2.2/h | ~$1,550 | 32B/70B BF16 |
| H100 80GB | 80GB | $3.2-4.4/h | ~$2,300+ | High-concurrency prod, training |

Monthly dedicated servers (Hetzner GEX line): RTX PRO 4000 24GB ~€214/mo, RTX PRO 6000 96GB ~€999/mo, plus one-time setup fees — **monthly only wins at 24/7 saturation on an exclusive physical box**; otherwise hourly/per-second billing is more flexible.

The key decision (VRAM-before-cores, GPU edition): **pick the model and context length first, back-calculate VRAM, then pick the GPU**:

- 8B BF16 weights ≈ 16GB — a 24GB card runs 8-32k context plus batching;
- 14B BF16 ≈ 28-30GB — 48GB card, or quantize to fit 24GB;
- 32B ≈ 60-66GB → 96GB card (RTX PRO 6000) or 80GB with FP8;
- 70B Q4 ≈ 40-45GB — runs on 48GB with limited context, comfortable on 80GB.

## 2. Why vLLM

Four reasons, all of them money:

1. **PagedAttention**: KV cache managed in pages instead of reserved per-request blocks — same card serves 2-4x more concurrent requests;
2. **Continuous batching**: new requests join in-flight batches, GPU utilization stops waiting for waves — this is what pushes throughput from 53 tok/s (concurrency 1) to ~1,422 tok/s (concurrency 32);
3. **OpenAI-compatible endpoints**: `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings`, streaming, sampling params, tool calls — existing OpenAI SDK clients work with a one-line `base_url` swap;
4. **Broad model support**: HuggingFace weights plus AWQ/GPTQ/FP8 quantizations, with `--served-model-name` to alias anything.

Reference numbers (Llama-3.1-8B-Instruct BF16, single card, third-party benchmarks from Nov/Jul 2026 — sizing input, not an SLA):

| Concurrency | Output tok/s | TTFT p50 |
|:---:|:---:|:---:|
| 1 | ~53-185 | 29-65ms |
| 8 | ~407 | 57ms |
| 16 | ~792 | 62ms |
| 32 | **~1,422** | 87ms |

## 3. 30-minute deploy: one docker run + Caddy edge

Assumptions: RunPod Secure Cloud RTX 4090 pod (or any equivalent 24GB card); host driver ≥ the image's CUDA baseline (vLLM images ship their own CUDA runtime — the host just needs a new enough driver; verify with `nvidia-smi` before deploy).

```bash
# 1) Model on disk (one-time 5-17GB, persistent /opt volume, never the container layer)
mkdir -p /opt/vllm/models
huggingface-cli download Qwen/Qwen2.5-7B-Instruct-AWQ \
  --local-dir /opt/vllm/models/qwen25-7b-awq

# 2) Serve: pinned tag, loopback-only port, built-in API key
docker run -d --name vllm --gpus all \
  -p 127.0.0.1:8000:8000 \
  -v /opt/vllm/models:/models \
  vllm/vllm-openai:v0.10.2 \
  --model /models/qwen25-7b-awq \
  --served-model-name qwen2.5-7b \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.90 \
  --api-key llm-local-XXXXXXXX

# 3) Caddy ACME public edge (on the GPU box or a separate small VPS)
# Caddyfile:
#   llm.example.com {
#     reverse_proxy 127.0.0.1:8000
#     header - Server
#   }

# 4) Smoke test: one-line OpenAI SDK swap
curl -s https://llm.example.com/v1/chat/completions \
  -H "Authorization: Bearer llm-local-XXXXXXXX" -H 'Content-Type: application/json' \
  -d '{"model":"qwen2.5-7b","messages":[{"role":"user","content":"ping"}],"max_tokens":8}'
```

Swapping models = change `--model` + re-download; running two models (an 8B text model + a 7B quantized classifier) = a second container on a different port, with LiteLLM in front for routing.

## 4. Unit economics: what $0.89/h actually buys

RTX 4090 $0.89/h × 720h = **$641/month** (full-utilization assumption):

| Utilization | Effective output tok/s | Monthly output | Cost per M output tokens |
|:---:|:---:|:---:|:---:|
| 100% (theoretical peak) | 1422 | ~5.1M/h ≈ 3.67B/mo (3672M) | **$0.17** |
| 50% (typical prod) | ~700 | ~1.84B/mo (1843M) | **$0.35** |
| 30% (light) | ~430 | ~1.11B/mo (1106M) | **$0.58** |

(100% case: $641 ÷ 3672M ≈ $0.17/M; the optimistic "peak 1422 tok/s straight over 720h" figure is $0.125/M — both shown, quote the conservative one.)

Against the API: gpt-4o class ~$10/M output — **at 100M tokens/month, API ≈ $1,000/mo vs ~$641/mo self-hosted, and self-hosted cost stays flat as volume grows**. gpt-4o-mini class ~$0.60/M — **self-hosting only wins on pure price at ~1B output tokens/month ($641 ÷ $0.60/M)**. The non-price benefits — data stays on your network, auditability, no vendor throttling or account bans — usually justify the move earlier.

## 5. 3 alerts + backup and monthly drill

Kuma/Healthchecks on your usual monitoring VPS:

1. **Kuma HTTP**: `https://llm.example.com/health` (built into vLLM), critical — know the moment it's down;
2. **GPU health script** (host cron every 15 min): `nvidia-smi --query-gpu=memory.used,temperature.gpu --format=csv,noheader` + ECC/XID check; VRAM >95% sustained, temp >90°C, or growing XID error counts → push to Kuma/Healthchecks;
3. **Healthchecks dead-man**: ping from the container (or host cron), 26h grace across a 7-day maintenance window.

The backup surface is thin — but back it properly:

- **Model weights**: local `/opt/vllm/models` (re-downloadable from HF — not a data asset, skip restic for these);
- **Image + launch params**: `docker save` the pinned image plus your launch-args list → restic → R2 ($0 egress); **keep the previous image for 7 days** — vLLM crosses breaking API/param changes between versions;
- **Monthly drill**: on a clean box (or local Docker) pull image + params from R2, re-launch, run the smoke curl, then a small `bench serve` load to confirm throughput didn't regress.

## 6. Five pitfalls

1. **Naked 8000 with no key = a free public LLM service**. Same failure class as NATS 8222 or NocoDB 8080: the port binds loopback only, public traffic goes through Caddy + API key; one vLLM `--api-key` is enough, add LiteLLM for per-team keys.
2. **Unset `--max-model-len` = KV cache at the model's full limit**. 8B defaults can be 128k-1M; KV cache instantly eats the 24GB and either won't start or concurrency collapses to 1. Set it to your real business ceiling (8k/32k/128k) and tune `--gpu-memory-utilization` with it.
3. **`:latest` + host driver mismatch**. The image bundles CUDA but requires a host driver ≥ its baseline; upgrading `:latest` can also hit model/quantization support drift. Pin the tag, read that release's notes (new formats, renamed params), keep the previous image 7 days.
4. **Neighbor noise on shared GPUs**. Community-cloud and multi-tenant GPUs make your throughput ride their load — use Secure Cloud or monthly exclusive for production, and label benchmark numbers "exclusive card" or they won't reproduce.
5. **Quantization mismatch / silent quality drift**. AWQ/GPTQ/FP8 support shifts between vLLM releases — confirm the format for your version before serving; and run your own real prompts through an eval before switching traffic, not MMLU scores.

## 7. Version note and boundaries

**Version note**: pin a concrete vLLM release tag (v0.10.2 here — check the changelog before shipping: new model support, quant formats, param renames), verify the host NVIDIA driver against the image's CUDA baseline, keep the previous image for 7 days.

**Boundaries** (hit any one, change the plan):

- <50M output tokens/month and data can leave the network → plain API (mini class + cheap deep-seek-class models); self-hosting won't pay back the ops;
- ≥32B with 128k+ context → 48-96GB VRAM tier (L40S / RTX PRO 6000 / A100 80G), or 4×80G tensor parallelism;
- Bursty load (daytime peaks, empty nights) → serverless GPU per-second billing (24GB ~$0.75/h, 4090 ~$1.34/h, idle costs nothing) beats a 24/7 pod;
- 99.9 SLA, multi-tenant, audit/HIPAA → managed inference;
- Training/fine-tuning → out of scope; vLLM is inference-only, put training on monthly A100/H100 boxes.

**VRAM-before-cores**: when picking a GPU, first check the model + context KV fits, then compute for throughput, price last — reverse the order and you buy a card that "runs but only at concurrency 1".

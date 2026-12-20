---
title: "One-Time ~$5: LoRA Fine-Tune a 7B/8B Model on a GPU VPS — Your Domain Data Never Leaves Your Machine Room, RTX 4090 24GB Walkthrough and 5 Pitfalls"
date: 2026-12-16T21:30:00+08:00
lastmod: 2026-12-16T21:30:00+08:00
slug: ai-vps-gpu-lora-finetuning-qlora
tags:
  - "lora"
  - "qlora"
  - "finetuning"
  - "gpu-vps"
  - "llm"
  - "llama-factory"
draft: false
image: /images/posts/ai-vps-gpu-lora-finetuning-qlora/featured.png
description: "You don't have to rent an API forever for a vertical-domain LLM: rent an RTX 4090 24GB VPS for one night (Dec-2026 market: $0.374–0.86/hr) and run LLaMA-Factory v0.9.5 + torch 2.15 (CUDA 13.2 wheels) to QLoRA-fine-tune a 7B/8B model (3–5k samples, 1 epoch ≈ 1.5–3 h, one-time $2.5–7). Your domain data and weights never leave your own machine room. After training, merge the LoRA adapter into a full 8B fp16 and serve it long-term on the same 24GB card with vLLM (16GB weights + KV cache fit, ~25–40 tok/s single stream). 5 pitfalls: overfitting (stop when val loss turns up), quality over quantity (500 curated samples beat 50k scraped), driver/CUDA wheel mismatch (check nvidia-smi first), checkpoints wrecking a 20GB system disk, and the fact that training is not the real cost (a $430/mo 4090 always-on vs. a <$10/mo setup where the GPU is rented one night a month and inference runs on CPU via Ollama GGUF Q4). Pinned: torch 2.15.0 (2026-10-28) / LLaMA-Factory v0.9.5 (2026-05-30). Boundaries: >13B full-param or multi-GPU → cloud platform; closed models → vendor fine-tune API; one-off tasks → prompt + RAG."
---

# One-Time ~$5: LoRA Fine-Tune a 7B/8B Model on a GPU VPS — Your Domain Data Never Leaves Your Machine Room, RTX 4090 24GB Walkthrough and 5 Pitfalls

The series has already covered the [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) inference bill, [Ollama](/en/post/vps-ollama-local-llm-deployment/) for zero-friction local LLMs, and a [RAG knowledge base](/en/post/ai-rag-knowledge-base-vps/) for private-document QA. One thing remains: the base model itself is not *your* domain. Support tone, internal doc formats, industry jargon, refusal boundaries — prompts and RAG will carry you a while, but the ceiling is "the model just doesn't sound right." One level up is fine-tuning the base model into your own version.

The good news is that fine-tuning in 2026 is no longer a research activity: **QLoRA squeezes 8B-model fine-tuning into 7–9GB of VRAM, which a single 24GB consumer card handles**. GPU VPS instances rent by the hour (RTX 4090 at $0.374–0.86/hr in Dec-2026), so 4k samples × 1 epoch finishes in ~2–3 hours — **a one-time $2.5–7**. And sovereignty matters: your domain data and your weight files never leave your own machine room, unlike SaaS fine-tuning APIs that ship your training corpus through someone else's cloud.

This post is a copy-paste pipeline: rent → environment → QLoRA training → merge/export → long-term vLLM serving on the same card → costs and pitfalls.

## 1. The math: one night of GPU vs. paying the API forever

Conclusion first, details later:

| Step | Duration | Cost (at $0.60/hr mid-price) |
|---|---|---|
| Env setup + download base (~16GB) + dataset | ~1.5 h | ~$0.9 |
| QLoRA, 4k samples × 1 epoch | ~2–3 h | ~$1.2–1.8 |
| Merge + vLLM smoke test | ~0.5 h | ~$0.3 |
| **One-time total** | **~4.5–5.5 h** | **~$2.5–4** |

- At the cheapest $0.374/hr you spend under $2; at a stable $0.86/hr provider, under $4.50. Hourly billing means **you pay nothing when you don't rent it** — completely different from monthly GPU clouds.
- If that 4090 stays on for inference afterwards: $0.60/hr ≈ **$430/month**. That's the real recurring bill. Against it: equivalent API token volumes at Dec-2026 mid-tier pricing are one to three orders of magnitude more for a few hundred million tokens a month — and your data transits someone else's cloud. If your volume is small (thousands of calls/month), don't keep it on — use the CPU route in §5, total <$10/month.
- Versus SaaS fine-tuning services (per-training-token pricing + hosted inference on top): same-scale jobs typically cost 5–50× this one night of GPU rental, with your data living in their cloud.

## 2. Sizing: 4090 24GB is the sweet spot

- **8B QLoRA**: 4-bit base ≈ 4.5–5GB + LoRA (r16) grads/optimizer ≈ 1.5–2GB + activations (2048 ctx) ≈ 1–2GB → **7–9GB total**. A 16GB card (4060/5000) fits; 24GB is comfortable.
- **13–14B QLoRA**: ≈ 12–16GB — doable on 24GB but keep context at 2048. **Don't try 70B full-param on one card** — that's a multi-GPU SaaS platform job.
- 8B full-param LoRA (bf16 base): ≈ 16–18GB, still fits 24GB; better quality when your dataset is small.
- **200GB disk minimum** (a 20GB system disk will die — see pitfall 4), 10–20Gbps bandwidth is plenty for HuggingFace pulls. Pick a provider that releases the hour.

## 3. Environment: pin versions, install torch + LLaMA-Factory

```bash
# 1) Check the driver first — the CUDA wheel needs a driver floor, otherwise `import torch` dies
nvidia-smi

# 2) Install (pinned, never main)
sudo apt install -y python3.12 python3.12-venv
python3.12 -m venv ~/venv && source ~/venv/bin/activate
pip install torch==2.15.0            # default CUDA 13.2 wheels (shipped 2026-10-28)
pip install git+https://github.com/hiyouga/LLaMA-Factory.git@v0.9.5
pip install vllm                      # serving
```

- torch 2.15 wheels ship with CUDA 13.2/13.4 and **require a driver ≥ the 570/580 line**. Many old VPS images ship driver 535/550 and `import torch` just breaks. Check `nvidia-smi` before training; pick an image with a newer driver if needed.
- LLaMA-Factory v0.9.5 (2026-05-30) supports Qwen3.5/3.6, Gemma 4, FlashAttention-3 and the FP8 backend. This post uses **Llama-3.1-8B-Instruct**; for Qwen models just swap `--model_name_or_path` and `--template`.

## 4. Data: alpaca format, 3–5k samples is the sweet spot

```json
{"instruction": "Answer in our internal ticket-system tone", "input": "Customer says the data is gone", "output": "Ticket #4521 created, checking the backup snapshot, will respond within 30 minutes."}
```

- 3–5k **curated** samples are enough to teach an 8B model your "tone + format + refusal boundaries." Don't chase 50k scraped junk.
- Hold out 10% for validation and watch val loss the whole way.
- PII or secrets in the data? **Redact before it enters the training set** — the model memorizes it and spits it back at inference time.

Register it in dataset_info.yaml, then train:

```bash
llamafactory-cli train \
  --model_name_or_path Llama-3.1-8B-Instruct \
  --finetuning_type lora \
  --lora_rank 16 --lora_alpha 32 \
  --quantization_bit 4 \
  --dataset sft_data \
  --cutoff_len 2048 \
  --per_device_train_batch_size 2 \
  --gradient_accumulation_steps 4 \
  --num_train_epochs 1 \
  --learning_rate 2e-4 \
  --bf16 true \
  --save_steps 250 \
  --output_dir ./output/lora
```

4k samples × 1 epoch on a 4090: **~1.5–2.5 hours**. Watch the curve: train loss < 0.1 while val loss climbs = overfit, stop.

## 5. Merge and export, then serve on the same card long-term

```bash
# Merge the LoRA adapter back into the base → full 8B fp16 (~16GB)
llamafactory-cli export \
  --model_name_or_path Llama-3.1-8B-Instruct \
  --adapter_name_or_path ./output/lora/checkpoint-final \
  --finetuning_type lora \
  --template llama3 \
  --export_dir ./merged

# Launch vLLM on the same card (16GB weights + KV cache fit in 24GB; ~25–40 tok/s single stream)
vllm serve ./merged --max-model-len 4096 --port 8000
```

- If you don't need low latency / high concurrency: convert the merged weights to **GGUF Q4_K_M** with llama.cpp and run them on a plain 2C4G VPS via [Ollama](/en/post/vps-ollama-local-llm-deployment/) — **rent the GPU one night a month for retraining, serve on CPU**, total cost <$10/month.
- Need throughput: use the full [vLLM serving setup](/en/post/vps-vllm-selfhosted-llm-inference-api/) (ACME, rate limiting, health checks all reusable).

## 6. Five pitfalls

1. **Overfitting**: 1 epoch + 5k samples is already near the ceiling; more epochs just make the model recite its training set and generalization gets worse. Stop when val loss turns up — don't trust train loss.
2. **Quality over quantity**: 500 hand-curated samples beat 50k scraped ones. And never leak your eval set into training, or your evaluation is a lie.
3. **Driver / CUDA wheel mismatch**: torch 2.15's default cu132 wheels break on old images with driver 535. Run `nvidia-smi` before training and pick an image with a current driver.
4. **Checkpoints wreck the system disk**: a 7B fp16 checkpoint is 15GB; a busy `save_steps` multiplies that into tens of GB per night and kills a 20GB disk mid-run. Save only LoRA adapter deltas (~300MB–1.6GB each), mount a separate data disk, or `rm` intermediate checkpoints as you go.
5. **Training isn't the cost — serving is**: a 4090 left on is ≈ $430/month, while a Q4 GGUF on CPU is fine for most internal workloads (3–5× slower, usually adequate). **Rent the GPU as a one-time tool, don't lease it monthly.**

## Pinned versions

Pinned: torch 2.15.0 (2026-10-28, CUDA 13.2 wheels) / LLaMA-Factory v0.9.5 (2026-05-30, FA3 + FP8 backends) / base Llama-3.1-8B-Instruct (swap model + template for Qwen) / GPU VPS market: RTX 4090 at $0.374–0.86/hr (Dec-2026 spot, hourly release).

## Boundaries

- 13B+ full-param or multi-GPU pre-training → multi-GPU SaaS training platform; a single 4090 won't take it;
- Closed-source model fine-tuning → vendor fine-tune API channels; a VPS can't help;
- One-off small tasks (output format, a catchphrase) → prompts + [RAG](/en/post/ai-rag-knowledge-base-vps/) are cheaper than fine-tuning;
- Vision models (VLMs) → LLaMA-Factory supports VL models, but VRAM demand doubles; 24GB only covers QLoRA at 7B-class.

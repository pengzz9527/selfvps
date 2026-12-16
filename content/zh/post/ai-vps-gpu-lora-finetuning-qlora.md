---
title: "$5 一次性：VPS GPU 上 LoRA 微调 7B/8B 模型，领域数据不出机房、权重归你所有，RTX 4090 24G 全流程与 5 个坑"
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
description: 垂直领域 LLM 不必永远租 API：在 RTX 4090 24G VPS（2026-12 市价 $0.374–0.86/时）上跑一夜，LLaMA-Factory v0.9.5 + torch 2.15（CUDA 13.2 wheel）QLoRA 微调 7B/8B 模型（3–5k 样本 1 epoch ≈ 1.5–3 小时，一次性 $2.5–7），领域数据全程不出自己的机房，训练完把 LoRA 权重 merge 成 8B fp16 在同一张 24G 卡上 vLLM 长期服务（16G 权重 + KV cache 放得下，单流约 25–40 tok/s）。5 坑：过拟合（val loss 先跌后涨别硬跑）、数据质量 > 数量（500 条精标的 > 5w 条爬的）、driver 与 CUDA wheel 不匹配（nvidia-smi 先查驱动）、checkpoint 撑爆 20G 系统盘（只留 adapter 增量或挂数据盘）、训练 ≠ 完事（长期 4090 开机 ≈ $400+/月，不追低延迟就 merge 成 GGUF 丢 CPU 上的 Ollama，每月只租一夜 GPU 重训，月总成本 <$10）。版本注：torch 2.15.0（2026-10-28）/ LLaMA-Factory v0.9.5（2026-05-30）。边界：>13B 全参或多卡预训练 → 云平台；闭源模型微调 → 厂商 API；一次性小任务 → prompt + RAG 更划算。
---

# $5 一次性：VPS GPU 上 LoRA 微调 7B/8B 模型，领域数据不出机房、权重归你所有，RTX 4090 24G 全流程与 5 个坑

系列里 [vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 解决了「推理账单」、[Ollama](/zh/post/vps-ollama-local-llm-deployment/) 解决了「零门槛本地 LLM」、[RAG 知识库](/zh/post/ai-rag-knowledge-base-vps/) 解决了「私有文档问答」。但都还有一件事没做：基座模型本身不是你领域的。客服话术、内部文档格式、行业黑话、拒答边界——prompt 和 RAG 能顶一阵，顶到极限就是「模型风格不对味」。再往上走一格，就是把基座微调成你自己的版本。

好消息是 2026 年的微调已经不是研究行为：**QLoRA 把 8B 模型的微调 VRAM 压到 7–9G，一张 24G 消费级卡就够了**；GPU VPS 按小时租（RTX 4090 2026-12 市价 $0.374–0.86/时），一夜跑完 3–5k 样本 1 个 epoch，**一次性 $2.5–7**。更关键的是主权：你的领域数据、你的权重文件，全程不出自己的机房，不像 SaaS 微调 API 那样把训练语料过境别人的云。

本文给一条能直接抄的流水线：租机 → 环境 → QLoRA 训练 → merge 导出 → 同卡 vLLM 长期服务 → 成本与坑。

## 一、算账：一夜 GPU vs 永远付 API

先给结论，细节后文：

| 动作 | 时长 | 成本（$0.60/时中位价） |
|---|---|---|
| 拉环境 + 下基座（~16G）+ 下数据集 | ~1.5 h | ~$0.9 |
| QLoRA 训练 4k 样本 × 1 epoch | ~2–3 h | ~$1.2–1.8 |
| merge + 起 vLLM 冒烟 | ~0.5 h | ~$0.3 |
| **一次性小计** | **~4.5–5.5 h** | **~$2.5–4** |

- 租最便宜的 $0.374/时，总花费压到 $2 以内；租 $0.86/时的稳定商，也在 $4.5 以内。按小时计费的好处是**不租就不花钱**，跟包月 GPU 云完全不同。
- 训练完之后如果这张 4090 长期开机做推理：$0.60/时 ≈ **$430/月**。这就是真实的持续账单，要对比的是同等 token 量的 API 费——按 2026-12 主流中档模型牌价的量级，每月几亿 token 的用量，API 月费是它的一到三个数量级，且数据过境别人的机房。用量小（每月几千次调用）的话，别开机，走下一节的 CPU 方案，月成本 <$10。
- 对比 SaaS 微调服务（按训练 token 计费 + 托管推理另计）：同规模微调账单通常就是你这一夜 GPU 租金的 5–50 倍，且训练数据存在对方云上。

## 二、选机：4090 24G 是甜点

- **8B QLoRA**：4bit 基座 ≈ 4.5–5G + LoRA(r16) 梯度优化器 ≈ 1.5–2G + 激活（2048 seqlen）≈ 1–2G，合计 **7–9G**，16G 卡（4060/5000）都够，24G 是富余。
- **13–14B QLoRA**：≈ 12–16G，24G 可跑但 seqlen 要压到 2048；**70B 全参别碰**，多卡 SaaS 平台的事。
- 8B 全参 LoRA（bf16 基座）：≈ 16–18G，24G 也放得下，显存换精度，数据少时值得。
- **磁盘 200G 起**（20G 系统盘必炸，见坑 4），带宽 10–20Gbps 拉 HuggingFace 数据集绰绰有余。选支持按小时释放的商家，训练完即停机。

## 三、环境：钉版本装 torch + LLaMA-Factory

```bash
# 1) 先确认 driver——CUDA wheel 要 driver 兜底，不对应直接 import torch 崩
nvidia-smi

# 2) 装环境（钉住版本，别吃 main 分支）
sudo apt install -y python3.12 python3.12-venv
python3.12 -m venv ~/venv && source ~/venv/bin/activate
pip install torch==2.15.0            # 默认 CUDA 13.2 wheel（2026-10-28 发布）
pip install git+https://github.com/hiyouga/LLaMA-Factory.git@v0.9.5
pip install vllm                      # 推理用
```

- torch 2.15 的 wheel 默认绑 CUDA 13.2/13.4，**要求 VPS 驱动 ≥ 570/580 一档**——很多老 VPS 镜像出厂 driver 535/550，装完 import 直接炸。先 `nvidia-smi`，不行就选带新驱动的镜像。
- LLaMA-Factory v0.9.5（2026-05-30）已支持 Qwen3.5/3.6、Gemma 4、FA3 和 FP8 后端；本文以 **Llama-3.1-8B-Instruct** 为例，Qwen 系同理换 `--model_name_or_path` 与 `--template` 即可。

## 四、数据：alpaca 格式，3–5k 条就是甜点

```json
{"instruction": "用内部工单系统的语气回答", "input": "客户说数据丢了", "output": "已建单 #4521，正在核对备份快照，30 分钟内回复。"}
```

- 3–5k 条**精标**样本足够 8B 学会「语气 + 格式 + 拒答边界」；别贪 5w 条爬虫垃圾。
- 留出 10% 做 val，全程盯着 val loss。
- 数据里有 PII/密钥的，**先脱敏再进训练集**——模型会把它背下来，推理时吐给你。

dataset_info.yaml 登记后，直接训练：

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

4k 样本 1 epoch 在 4090 上 **~1.5–2.5 小时**。看 loss 曲线：train loss 掉到 <0.1 而 val loss 开始爬升 = 过拟合，停。

## 五、merge 导出，同一张卡长期服务

```bash
# merge LoRA adapter 回基座 → 得到完整 8B fp16（~16G）
llamafactory-cli export \
  --model_name_or_path Llama-3.1-8B-Instruct \
  --adapter_name_or_path ./output/lora/checkpoint-final \
  --finetuning_type lora \
  --template llama3 \
  --export_dir ./merged

# 同卡起 vLLM（16G 权重 + KV cache，24G 放得下，单流约 25–40 tok/s）
vllm serve ./merged --max-model-len 4096 --port 8000
```

- 不追低延迟/高并发的场景：用 llama.cpp 把 merge 后权重转 **GGUF Q4_K_M**，丢回普通 2C4G VPS 上的 [Ollama](/zh/post/vps-ollama-local-llm-deployment/) 跑——**GPU 每月只租一夜重训，长期服务在 CPU 上**，月总成本 <$10。
- 要吞吐就上 [vLLM 服务化](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的完整方案（ACME、限流、健康检查那套都复用）。

## 六、5 个坑

1. **过拟合**：1 epoch + 5k 样本已经到上限，再堆 epoch 模型只是背训练集，泛化反而退步。val loss 掉头就停，别信 train loss。
2. **数据质量 > 数量**：500 条人工精标的 > 5w 条爬来的。且测试集绝不能混进训练集，否则你的 eval 全是假的。
3. **driver 与 CUDA wheel 不匹配**：torch 2.15 默认 cu132 wheel，老镜像 driver 535 直接 import 崩。开训前 `nvidia-smi` 先看驱动版本，选带新驱动的镜像。
4. **checkpoint 撑爆系统盘**：7B fp16 全量 checkpoint 一个 15G，`save_steps` 频繁一点一夜就是几十 G，20G 系统盘当场死。要么只存 LoRA adapter 增量（每份 ~300M–1.6G），要么挂独立数据盘，要么训练完 `rm` 掉中间 checkpoint。
5. **训练 ≠ 完事，服务才是持续账单**：4090 长开机 ≈ $430/月，而多数内网场景 CPU 上的 Q4 GGUF 就够用（速度差 3–5 倍，够用）。**GPU 当一次性工具租，别当月租**。

## 版本注

钉住：torch 2.15.0（2026-10-28，CUDA 13.2 wheel）/ LLaMA-Factory v0.9.5（2026-05-30，FA3 + FP8 后端）/ 基座 Llama-3.1-8B-Instruct（Qwen 系换 model + template）/ GPU VPS 市价 RTX 4090 $0.374–0.86/时（2026-12 现货，按小时释放）。

## 边界

- 要 13B 以上全参 / 多卡预训练 → 多卡 SaaS 训练平台，单张 4090 不接；
- 要微调的是闭源模型 → 走厂商 API 的 fine-tune 通道，VPS 帮不上；
- 一次性小任务（换个输出格式、加个口癖）→ prompt + [RAG](/zh/post/ai-rag-knowledge-base-vps/) 更划算，别上微调；
- 要微调的是视觉模型（VLM）→ LLaMA-Factory 支持 VL 模型，但 VRAM 需求翻倍，24G 只够 QLoRA 7B 级。

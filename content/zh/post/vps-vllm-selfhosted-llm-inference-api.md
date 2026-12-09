---
title: "8B 模型跑在 $0.89/小时的 GPU VPS 上，vLLM 自建 LLM API，峰值 $0.13/百万输出 token"
date: 2026-12-09
slug: vps-vllm-selfhosted-llm-inference-api
tags: ["VPS", "vLLM", "GPU", "LLM", "推理", "OpenAI API", "自托管", "Docker", "Caddy"]
draft: false
image: /images/posts/vps-vllm-selfhosted-llm-inference-api/featured.png
description: "vLLM 在 GPU VPS（RTX 4090 $0.89/h）上跑 Llama-3.1-8B/Qwen2.5-7B，暴露 OpenAI 兼容 /v1/chat/completions：32 并发峰值 1422 tok/s ≈ $0.125/M 输出 token（gpt-4o 约 $10/M 的 1/80）；30 分钟部署 = 一条 docker run（钉版本 tag + 内置 --api-key + 8000 回环）+ Caddy ACME 边缘 + 模型放 /opt 卷；3 告警（Kuma /health、nvidia-smi 显存/温度/XID、Healthchecks 死信 26h）；5 坑（无 key 裸 8000 = 免费公共 LLM 服务、max-model-len 不设 = KV 缓存 OOM、:latest + 驱动不匹配、共享 GPU 邻居抖动、量化模型不匹配）；边界：月 <50M token 或非敏感 → API 更划算，≥32B 长上下文 → 48-96GB 显存档，突发负载 → serverless 按秒计费。VRAM-before-cores。"
---

# 8B 模型跑在 $0.89/小时的 GPU VPS 上，vLLM 自建 LLM API，峰值 $0.13/百万输出 token

上一轮把 Dify、Ollama、LiteLLM、BGE 语义检索都放上 VPS 了，这次补上最关键的一环：**用 vLLM 把 GPU 变成一台 OpenAI 兼容的 LLM 推理服务**。业务代码一行不用改——`base_url` 指过来，模型名换成你自建的，prompt 和对话全部不出内网。

先说清楚这篇文章解决什么、不解决什么：

- **解决**：高 token 量的生产推理（月级 1 亿+ 输出 token），把 gpt-4o 档（~$10/M 输出）的成本打到 $0.13-0.42/M；敏感数据（合同、病历、代码）不离开自己的机器；需要函数调用/流式/批量并发等 OpenAI API 全特性；
- **不解决**：月用量 <50M token、能接受数据上云、不想养 7×24 GPU 的场景——直接调 API 更便宜（下面有账）；模型 ≥32B 要长上下文、要 99.9 SLA、多租户 SaaS 的场景——看"边界"一节。

## 一、成本账：一台 4090 对 API 定价

场景：一条产品流水线每月要处理约 1 亿输出 token（摘要 + 抽取 + 翻译混合），用 gpt-4o 档 API 约 $10/M 输出 token（输入 $2.5/M 略计）= **~$1000/月**；换成 gpt-4o-mini 档（~$0.60/M）= **~$60/月**。价格以官方页为准，这里用约数。

GPU 这一侧（2026-11 行情，RunPod Pod 价）：

| 硬件 | 显存 | 参考价 | 24/7 月成本 | 适合模型 |
|------|:---:|:---:|:---:|------|
| RTX A5000 | 24GB | $0.27/h | ~$194 | 8B AWQ/GPTQ、14B 量化 |
| RTX 4090 | 24GB | $0.89/h（社区云 ~$0.34 起） | ~$649 | 8B BF16、14B 量化、70B Q4（紧） |
| L4 | 24GB | $0.69/h | ~$503 | 8B BF16，低功耗档 |
| L40S | 48GB | $1.09/h | ~$796 | 14B/32B BF16、70B Q4 舒适 |
| A100 80GB | 80GB | $2.1-2.2/h | ~$1550 | 32B/70B BF16 |
| H100 80GB | 80GB | $3.2-4.4/h | ~$2300+ | 生产高并发、训练 |

月付专用机（Hetzner GEX 线）：RTX PRO 4000 24GB 约 €214/月、RTX PRO 6000 96GB 约 €999/月，一次性 setup 费另计——**月付只有在你 24/7 满载且需要独占物理机时才算得过来**，否则按小时/按秒计费更灵活。

关键判断（VRAM-before-cores，GPU 版）：**先定模型和上下文长度，反推显存，再挑 GPU**：

- 8B BF16 权重约 16GB，24GB 卡可开 8-32k 上下文 + 批量；
- 14B BF16 约 28-30GB，上 48GB 卡或 24GB 量化；
- 32B 约 60-66GB → 96GB 卡（RTX PRO 6000）或 80GB 卡 FP8；
- 70B Q4 约 40-45GB，48GB 卡能跑但上下文受限，80GB 舒适。

## 二、为什么是 vLLM

四个理由，都直接省钱：

1. **PagedAttention**：KV 缓存按页管理，不预留给每个请求一整段显存，同卡可服务请求数比朴素实现高 2-4 倍；
2. **continuous batching**：新请求随时插入正在跑的批次，GPU 利用率不再"等一波"，这是吞吐从 53 tok/s（1 并发）冲到 1422 tok/s（32 并发）的来源；
3. **OpenAI 兼容端点**：`/v1/chat/completions`、`/v1/completions`、`/v1/embeddings`、流式、`temperature`/`top_p`/`logprobs`/函数调用——现有 OpenAI SDK 客户端 `base_url` 一换即用，Ollama/LiteLLM 前面加一层转发也行；
4. **模型支持面广**：HuggingFace 权重 + 主流量化（AWQ、GPTQ、FP8），`--served-model-name` 把模型名伪装成任何别名。

实测参考（Llama-3.1-8B-Instruct BF16，单卡，2026-11/07 第三方基准，供选型而非 SLA）：

| 并发 | 输出 tok/s | TTFT p50 |
|:---:|:---:|:---:|
| 1 | ~53-185 | 29-65ms |
| 8 | ~407 | 57ms |
| 16 | ~792 | 62ms |
| 32 | **~1422** | 87ms |

## 三、30 分钟部署：一条 docker run + Caddy 边缘

假设：RunPod Secure Cloud RTX 4090 Pod（或同类 24GB 卡），驱动 ≥ 镜像要求的 CUDA（vLLM 镜像自带 CUDA 运行时，宿主机只要驱动够新；部署前 `nvidia-smi` 核对）。

```bash
# 1) 模型落盘（一次性 5-17GB，放 /opt 持久卷，别放容器层）
mkdir -p /opt/vllm/models
huggingface-cli download Qwen/Qwen2.5-7B-Instruct-AWQ \
  --local-dir /opt/vllm/models/qwen25-7b-awq

# 2) 起服务：钉版本 tag、端口只绑回环、内置 API key
docker run -d --name vllm --gpus all \
  -p 127.0.0.1:8000:8000 \
  -v /opt/vllm/models:/models \
  vllm/vllm-openai:v0.10.2 \
  --model /models/qwen25-7b-awq \
  --served-model-name qwen2.5-7b \
  --max-model-len 32768 \
  --gpu-memory-utilization 0.90 \
  --api-key llm-local-XXXXXXXX

# 3) Caddy ACME 公网边缘（GPU 机或独立小 VPS 上均可）
# Caddyfile:
#   llm.example.com {
#     reverse_proxy 127.0.0.1:8000
#     header - Server
#   }

# 4) 冒烟：OpenAI SDK 一行切换
curl -s https://llm.example.com/v1/chat/completions \
  -H "Authorization: Bearer llm-local-XXXXXXXX" -H 'Content-Type: application/json' \
  -d '{"model":"qwen2.5-7b","messages":[{"role":"user","content":"ping"}],"max_tokens":8}'
```

要换模型就改 `--model` + 重新 `huggingface-cli download`；要双模型（一个 8B 文本 + 一个 7B 量化做分类）起第二个容器不同端口，前面加一层 LiteLLM 路由。

## 四、单价算账：$0.89/小时 到底折合多少钱一百万 token

RTX 4090 $0.89/h × 720h = **$641/月**（满载假设）：

| 利用率 | 有效输出 tok/s | 月产出（输出） | 折合 $/M 输出 token |
|:---:|:---:|:---:|:---:|
| 100%（理论峰值） | 1422 | ~5.1M/h ≈ 3.67B/月（3672M） | **$0.17** |
| 50%（典型生产） | ~700 | ~1.84B/月（1843M） | **$0.35** |
| 30%（轻载） | ~430 | ~1.11B/月（1106M） | **$0.58** |

（100% 按 1422 tok/s 计：$641 ÷ 3672M ≈ $0.17/M；若按"峰值 1422 tok/s 直接摊到 720h"的乐观口径是 $0.125/M——两种口径都列出来，报价时用保守的那个。）

对照：gpt-4o 档 ~$10/M 输出，**1 亿 token/月时 API 约 $1000/月 vs 自建 ~$641/月，且 token 量再涨成本不变**；gpt-4o-mini 档 ~$0.60/M，**自建要在 ~10 亿输出 token/月（$641÷$0.60）以上才纯靠省钱胜出**——但敏感数据不出网、可审计、无供应商限流/封号风险这些**非价格收益**通常更早触发迁移。

## 五、3 告警 + 备份与月度演练

Kuma/Healthchecks 跑在你惯用的监控 VPS 上：

1. **Kuma HTTP**：`https://llm.example.com/health`（vLLM 内置）critical——挂了立即知道；
2. **GPU 健康脚本**（宿主机 cron 每 15min）：`nvidia-smi --query-gpu=memory.used,temperature.gpu --format=csv,noheader` + `nvidia-smi -q -d ECC | grep -A3 'Aggregate'`，显存 >95% 持续、温度 >90℃、XID 错误计数增长 → 推 Kuma/Healthchecks；
3. **Healthchecks 死信**：容器里挂 ping 或宿主机 cron，26h 没心跳（跨 7 天维护窗口口径）触发告警。

备份面很薄，但要背对：

- **模型权重**：本地 `/opt/vllm/models`（可从 HF 重新拉，不是数据资产，不用 restic）；
- **镜像与参数**：`docker save` 当前钉版镜像 + 启动参数清单 restic→R2（$0 egress），**同时保留上一版镜像 7 天**——vLLM 跨版本有 API/参数 breaking change；
- **月度演练**：换一台干净机（或本地 Docker）从 R2 拉镜像 + 参数，重新起服务跑通冒烟 curl；再跑一次 `bench serve` 小负载确认吞吐不塌。

## 六、5 个坑

1. **裸 8000 无 key = 免费公共 LLM 服务**。老话重提（NATS 8222、NocoDB 8080 同款事故）：端口必须只绑回环，公网走 Caddy + API key；vLLM 的 `--api-key` 一个 key 够用，多团队再上 LiteLLM 做 key 路由。
2. **`--max-model-len` 不设 = 按模型上限开 KV**。8B 默认可能 128k-1M 档，KV 缓存直接吃满 24GB 起不来或并发归零。显式设成业务真实上限（8k/32k/128k），配合 `--gpu-memory-utilization` 调。
3. **`:latest` + 宿主驱动不匹配**。vLLM 镜像自带 CUDA，但要求宿主驱动 ≥ 镜像基线；升级 `:latest` 还可能碰上模型/量化支持漂移。钉 tag + 读该版 release notes（哪些量化格式、哪些模型新支持）+ 保留上一版 7 天。
4. **共享卡邻居抖动**。社区云/多租户 GPU 上你的吞吐随邻居负载上下摆，生产用 Secure Cloud 或月付独占；跑吞吐基准时注明"独占卡"口径，否则数字不可复现。
5. **量化模型不匹配/质量漂移**。AWQ/GPTQ/FP8 支持随 vLLM 版本变，起服务前先 `vllm serve --help` + 该版 docs 确认量化格式；量化后务必用自己的真实 prompt 跑一轮评测再切流，别拿 MMLU 分数当业务指标。

## 七、版本与边界

**版本说明**：钉 vLLM 具体 release tag（本文 v0.10.2，发版前查 changelog：新模型支持、量化格式、参数改名），核对宿主 NVIDIA 驱动 ≥ 镜像 CUDA 基线，保留上一版镜像 7 天。

**边界**（超过任一条就换方案）：

- 月用量 <50M 输出 token 且数据可上云 → 直接用 API（mini 档 + DeepSeek 类低价档），自建省不回运维；
- 模型 ≥32B 要 128k+ 上下文 → 48-96GB 显存档（L40S / RTX PRO 6000 / A100 80G），或 4× 80G 张量并行；
- 负载突发（白天高峰夜里空）→ serverless GPU 按秒计费（24GB 档 ~$0.75/h、4090 ~$1.34/h，空闲不计费），比 7×24 Pod 便宜；
- 要 99.9 SLA、多租户、审计/HIPAA → 托管推理服务；
- 训练/fine-tune → 本文不覆盖，vLLM 只做推理，训练上 A100/H100 月付机。

**VRAM-before-cores**：挑 GPU 先看显存装不装得下（模型 + 上下文 KV），再看算力定吞吐，最后才看价格——顺序反了就会买回一张"能跑但并发为 1"的卡。

---
title: "$9,000/年 → $600/年：AnythingLLM 在 VPS 上自建团队 AI 知识库，替代 Glean/Notion AI"
date: 2026-12-10
slug: vps-anythingllm-selfhosted-glean-alternative
tags: ["VPS", "AnythingLLM", "RAG", "Glean", "Notion AI", "知识库", "自托管", "Docker", "Caddy"]
draft: false
image: /images/posts/vps-anythingllm-selfhosted-glean-alternative/featured.png
description: "AnythingLLM（Mintplex-Labs，MIT）'和自家文档聊天'的 RAG 工作台：多用户工作区 + 内置 LanceDB 向量库 + 内置 embedder + agents + REST API + 浏览器扩展，跑在 2C4G~4C8G VPS 上，坐席 $0，替代 Glean Enterprise Flex（不公开价目，buyer-reported $50-75/用户/月，约 100 席起 ≈ $60k+/年，Vendr 174 单中位数 $98,890/年；15 人低配 15×$50 = $9,000/年）与 Notion AI（$10/用户/月，只索引 Notion 内内容，$1,800/年）；自建 ≈ $600/年（独立 4C8G VPS $50/月；已有 Ollama/vLLM 机器 = $0 边际）= 省 93%；LLM 侧三路线：外部 API（质量）/ 本地 Ollama（0 成本）/ 自建 vLLM（0 边际，$0.17-0.35/M 口径）；官方下限 2GB/2vCPU(AVX2)/5GB，云 VM 磁盘 10GB+；30 分钟部署：docker compose 2 容器（anythingllm 钉 v1.20.0 2g/2cpu + ollama 6g/2cpu 可选，3001 回环 + Caddy ACME 边缘，.env：STORAGE_DIR + LLM_PROVIDER + FIRST_ADMIN）；3 告警（Kuma HTTP、/opt/anythingllm 磁盘>80%、Healthchecks 死信 26h）+ 每日 restic（storage 卷：LanceDB + uploads + anythingllm.db，SQLite 先 .backup）→ R2（$0 egress，留 7 代）+ 月度干净机恢复演练（验管理员登录 + 旧工作区可检索）；5 坑（3001 裸奔 = 免费多租户 AI SaaS + 知识库变公共 RAG 接口、LanceDB 单写者并发灌库 OOM、换 embedder 模型向量空间不兼容检索失明、无 AVX2 崩 Illegal instruction + Ollama 模型没 pull、:latest 升级无回滚 + 扩展/服务端版本错配）；版本说明：钉 v1.20.0（2026-11-17，浏览器扩展全功能；v1.19.0 起内置 LLM），留上一版镜像 7 天；边界：>50 人 / SSO-SCIM / 99.9 SLA / 审计 → Glean Enterprise Flex 或托管 RAG SaaS，100M+ chunks → 专用 Qdrant/pgvector + Dify/n8n，纯聊天 UI → Open WebUI + Ollama，<3 人无代码 → AnythingLLM Desktop。RAM-before-cores。"
---

# $9,000/年 → $600/年：AnythingLLM 在 VPS 上自建团队 AI 知识库，替代 Glean/Notion AI

前几轮把日历（Cal.com）、wiki（Docmost）、项目管理（OpenProject）、GPU 推理（vLLM）、客服（Chatwoot）都放上 VPS 了，这次把**"和自家文档聊天"**这一环补齐：**AnythingLLM = RAG 知识库 + 多用户工作台 + agents + REST API + 浏览器扩展**，1~2 个容器跑在 2C4G~4C8G 上，坐席不花钱。

先说清楚这篇文章解决什么、不解决什么：

- **解决**：团队共享的"把文档丢进去、提问、拿到带引用回答"工作台（PDF/Office/URL/Notion/Slack 灌入，内置 LanceDB 向量库 + 内置 embedder，多用户账号 + 每工作区 API key + agents 调用）；
- **不解决**：亿级 chunk 的企业搜索（那是 Glean 本体）、SSO/SCIM、99.9 SLA、审计日志、重工作流编排（那是 Dify/n8n 的地盘）——看"边界"一节。

## 一、成本账：15 人团队

场景：15 个人需要一个"文档问答"入口（内部 wiki、API 文档、合规文档、客户案例）。2026-12-10 口径（Glean 不公开价目表，以下含第三方采购数据，约数，以官网/报价为准）：

| 方案 | 坐席费 | 备注 | 月合计 | 年合计 |
|------|:---:|------|:---:|:---:|
| Glean Enterprise Flex | 15 × ~$50（buyer-reported $50-75/用户/月低配） | 通常约 100 席起签（≈$60k+/年），小团队为不存在的座位付费 | **$750** | **$9,000** |
| Glean（Vendr 中位合同参照） | — | 174 单中位数 $98,890/年（$30k-209k 区间） | ~$8,240 | $98,890 |
| Notion AI 附加 | 15 × $10 | 只索引 Notion workspace 内内容 | $150 | $1,800 |
| ChatGPT Team（参照行） | 15 × ~$25 | 通用助手，做不了自家文档 RAG | ~$375 | ~$4,500 |
| AnythingLLM Cloud Basic（官方托管） | — | Mintplex 托管，$50/$99/月 两档 | $50 | $600 |
| **自建（独立 4C8G）** | $0 | VPS $50/月 + LLM 侧 $0.4-3/月 | **~$50** | **~$600** |

自建总账：4C8G VPS $50/月（如果你的 Ollama/vLLM 栈已经在那台机器上，边际 $0）+ LLM 调用：15 人 × 100 次 RAG 问答/月 = 1,500 次 × ~3k token ≈ 4.5M token/月——走自建 vLLM ≈ $0.76-1.58/月（[vLLM 那篇](/posts/vps-vllm-selfhosted-llm-inference-api) 的 $0.17-0.35/M 口径），走外部 DeepSeek/同类 API ≈ $0.4-3/月（计量）→ **合计 ≈ $600-900/年 vs Glean 低配 $9,000/年，省 ~93%**。

结构差异比数字更重要：Glean/Notion AI 是**每用户计费**，第 15 个人和第 150 个人线性变贵（而且 Glean 有 ~100 席的起签门槛，50 人团队也在付 100 席的钱）；自建是**坐席 $0**，加人只加一点 LLM 调用费。

关键判断（RAM-before-cores，与 Dify/OpenProject/Chatwoot 系列同一口径）：**先定 LLM 路线（外部 API / 本地 Ollama / 内置）→ 定文档量和并发 → RAM，最后才看价格**。官方下限：2GB RAM / 2 vCPU（需 AVX2）/ 5GB 存储；Docker 指南对云 VM 把磁盘线提到 10GB+（uploads + 向量表会涨）。

## 二、为什么是 AnythingLLM

四个理由，都直接省钱或避坑：

1. **MIT 许可 + 功能全在镜像里**：仓库 [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)，MIT；多用户、agents、REST API、浏览器扩展、内置 LanceDB 向量库、内置 embedder（all-MiniLM-L6-v2，384 维，~25MB 模型）全在镜像内；收费的 Cloud 只是"帮你托管"（$50/$99/月），镜像本身没有 license 费；
2. **"文档不出机器" + LLM 可插拔**：uploads、向量、聊天记录全在一个 `storage` 卷里；LLM 侧可以是外部 API（质量路线）、本地 Ollama（0 成本）、甚至你的自建 vLLM（0 边际）——三条路线同一套 UI；
3. **最轻的自建 RAG 入口**：不需要外部 Postgres/Redis（对比 Dify 的 11 个容器），纯 API 路线 2C4G 空闲 ~0.5-1GB；
4. **开箱即用 + 生态**：首次启动建 FIRST_ADMIN 管理员，工作台内一键灌入/聊天/看引用；v1.20.0 的浏览器扩展（Chrome）直接右键加上下文聊天。

## 三、30 分钟部署（docker compose，2 容器）

假设 4C8G VPS，Caddy 已在边缘（见 [Caddy 那篇](/posts/caddy-docker-reverse-proxy)）。

```bash
mkdir -p /opt/anythingllm/storage /opt/ollama
cat > /opt/anythingllm/.env <<'EOF'
STORAGE_DIR=/app/server/storage
# LLM 路线三选一：
# A. 外部 API（质量路线）
LLM_PROVIDER=generic-openai
GENERIC_OPEN_AI_BASE_PATH=https://api.deepseek.com/v1
GENERIC_OPEN_AI_API_KEY=sk-xxxx
GENERIC_OPEN_AI_MODEL_PREF=deepseek-chat
GENERIC_OPEN_AI_MODEL_TOKEN_LIMIT=4096
# B. 本地 Ollama（0 成本，注释掉 A 段）
# LLM_PROVIDER=ollama
# OLLAMA_BASE_PATH=http://host.docker.internal:11434/v1
FIRST_ADMIN=you@company.com   # 仅首次启动生效
EOF
```

`/opt/anythingllm/docker-compose.yml`：

```yaml
services:
  anythingllm:
    image: mintplexlabs/anythingllm:v1.20.0   # 钉版本，禁用 latest
    container_name: anythingllm
    restart: unless-stopped
    env_file: /opt/anythingllm/.env
    ports:
      - "127.0.0.1:3001:3001"        # 回环，公网走 Caddy
    volumes:
      - /opt/anythingllm/storage:/app/server/storage
    extra_hosts:
      - host.docker.internal:host-gateway   # 容器内访问宿主机 Ollama/vLLM
    mem_limit: 2g
    cpus: 2

  ollama:                              # 可选：本地推理路线才需要
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    ports:
      - "127.0.0.1:11434:11434"
    volumes:
      - /opt/ollama:/root/.ollama
    mem_limit: 6g
    cpus: 2
```

```bash
cd /opt/anythingllm
docker compose up -d
docker exec ollama ollama pull qwen2.5:7b      # 本地路线：先拉模型再上线（~4.7GB）
```

Caddyfile 加一段（ACME 自动签证书）：

```
ai.example.com {
    reverse_proxy 127.0.0.1:3001
}
```

启动后：`http://ai.example.com` → FIRST_ADMIN 邮箱进初始化 → 配 LLM provider → 建 workspace → 灌文档 → 聊天（带引用）。多用户是 Docker/服务端模式的默认行为，账号存 storage 卷里的 SQLite。

**RAM 阶梯（RAM-before-cores）：**

| LLM 路线 | 机器 | 空闲占用 | 说明 |
|------|:---:|:---:|------|
| 纯外部 API | 2C4G | ~0.5-1G | 官方下限 2GB，留余量给 embedding 批处理 |
| Ollama + 3B int4 | 4C8G | ~2-3G | 问答速度可用（CPU int4 小模型 ~5-15 tok/s） |
| Ollama + 7B int4 | 4C8G | ~4-5G | 2 vCPU 上 ~1-3 tok/s，慢但 0 边际；并发高 → 8C16G 或换 vLLM |
| 自建 vLLM（GPU 机） | GPU VPS | — | 见 vLLM 篇，$0 边际 + 32 并发 1422 tok/s 口径 |

## 四、3 告警

1. **Kuma**：`http://ai.example.com/` → 200（critical），顺带监控 `127.0.0.1:3001` 回环；
2. **磁盘**：`/opt/anythingllm` >80% critical（uploads + LanceDB 向量表无界增长，Glean 的"FlexCredit 用超"在这里变成"磁盘写满"）；
3. **Healthchecks 死信**：备份 cron 每 24h ping 一次，26h 宽限——备份管道死了没人知道 = 没有备份。

## 五、备份与恢复

- **每日 restic → R2（$0 egress，留 7 代）**：`/opt/anythingllm/storage`（LanceDB 表 + uploads + `anythingllm.db` SQLite）+ `.env` 文件本身（丢了 WORKSPACE API key/LLM key，所有 API 集成孤儿化，和 Chatwoot 丢 SECRET_KEY_BASE 同类故障）；
  - SQLite 一致性：restic 前先 `sqlite3 /opt/anythingllm/storage/anythingllm.db ".backup /tmp/anythingllm.db"` 再传临时副本，或停容器 30 秒；
- **Ollama 模型不备份**：干净机 `ollama pull` 重建（离线环境才 `docker save` 镜像）；
- **每月干净机恢复演练**：起一台新机 → restic 恢复 storage + .env → `docker compose up -d` → 验证三件事：管理员能登录、旧 workspace 的文档可检索、引用文档编号正确。

## 六、5 个坑

1. **3001 裸奔 = 免费多租户 AI SaaS + 你的知识库变公共 RAG 接口**：3001 无认证（多用户靠账号体系，但初始化前是空的），直接映射公网等于白送；更隐蔽的是 workspace API key 泄露——持 key 即可通过 REST API 灌入/查询你的整个知识库（和 NATS 8222、Authentik 9000 裸奔同一类故障模式）。3001 只回环 + Caddy + 管理面走 Tailscale，API key 季度轮换；
2. **LanceDB 单写者 + 内置 embedder 纯 CPU**：多人同时灌 1000 份文档 = 并发 embedding 批处理，2C4G 上 OOM 或写锁争抢，导入任务默默卡住而 Kuma 还是绿的。灌库串行化 + 业务低峰跑；量大就换外部高维 embedder（API 计费）；
3. **换 embedder 模型 = 向量空间不兼容，检索悄悄失明**：内置 MiniLM 是 384 维，换成 OpenAI 768 维后新旧向量不可比，搜索质量断崖且**不报错**。规则：embedder 定了就别换；真要换 = 删库重灌；
4. **无 AVX2 的旧 CPU → LanceDB "Illegal instruction" 直接崩；Ollama 模型没 pull / 名字写错 → 聊天 "model not found"**：上线前 `grep -o avx2 /proc/cpuinfo | head -1` 验一下（老云厂/ARM 混部常见）；部署脚本里 `ollama pull` 放在 `up -d` 之后、对外放量之前；
5. **:latest 升级 = storage 模式迁移无回滚 + 扩展/服务端版本错配**：v1.20.0 的浏览器扩展只有服务端 ≥1.20.0 才全功能。钉版本、留上一版镜像 7 天、升级前 restic 一次；升级后用一条固定问题验检索召回。

## 七、版本说明

- 钉 **v1.20.0**（2026-11-17，最新 release：浏览器扩展全功能聊天条；v1.19.0 起 Docker 有内置 LLM，v1.16.x 加 LLMman/Vertex 源）；
- 升级前读 changelog（向量库/环境名会漂），`docker compose` 里钉 tag，本地留上一版镜像 7 天，升级前 `restic` 备份 storage；
- 官方 Cloud 与自建镜像是同一个代码库，Cloud 的"功能锁定"不存在——CE/开源镜像里 API、多用户、agents 永远全开。

## 八、边界：什么时候不该自建

- **>50 人 / SSO-SCIM / 99.9 SLA / 审计合规** → Glean Enterprise Flex（报价制）或托管 RAG SaaS，自建不背这些；
- **100M+ chunks / 细粒度多租户权限 / 多模态检索** → 专用向量库（Qdrant/pgvector）+ [Dify](/posts/vps-dify-selfhosted-llm-app-platform) 或 [n8n](/posts/n8n-ai-automation-workflows) 工作流路线，AnythingLLM 是轻量入口不是企业底座；
- **只要聊天 UI、不灌文档** → [Open WebUI + Ollama](/posts/open-webui-ollama-vps-deployment)，省一个组件；
- **检索质量要求重（rerank/双语/长文档）** → 自建 [BGE 嵌入 + reranker 管线](/posts/vps-bge-embeddings-reranker-semantic-search) 替换内置 embedder；
- **<3 个人、不想碰服务器** → AnythingLLM Desktop（同为 MIT，单二进制，免费）或 Notion AI 免费档。

**一句话：坐席 $0、文档不出机器、LLM 可插拔——15 人团队的"和文档聊天"入口，$600/年起，RAM-before-cores。**

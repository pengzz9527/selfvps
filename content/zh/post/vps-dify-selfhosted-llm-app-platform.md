---
title: "Dify Cloud 按工作区收 $59-159/月、知识文档还封顶？LLM 应用平台搬上 VPS，$0 边际成本自建 RAG + 工作流引擎"
date: 2026-12-08
slug: vps-dify-selfhosted-llm-app-platform
tags: ["VPS", "Dify", "LLM", "RAG", "工作流", "Agent", "自托管", "Docker", "PostgreSQL", "Weaviate"]
draft: false
image: /images/posts/vps-dify-selfhosted-llm-app-platform/featured.png
description: "16 万 star 的开源 LLM 应用平台 Dify（RAG 知识库 + 可视化工作流 + Agent + 插件市场）在 4C8G VPS 上 $0 边际成本替代 Dify Cloud Professional（$59/工作区/月，3 成员/50 应用/500 知识文档/5GB/5000 消息额度，$708/年）与 Team（$159/工作区/月，$1908/年），且知识文档、应用、成员不再封顶；官方文档最低 2C4G（Docker Compose ≥2.35.0 + OpenSSL），11 容器 + 一次性 init_permissions 任务：api/worker/worker_beat/web/plugin_daemon/postgres/redis/weaviate/sandbox/ssrf_proxy/nginx；30 分钟部署：git clone --branch 1.20.0 --depth 1 + cp .env.example .env + DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$(openssl rand -hex 32) + DB/Redis 密码与 SANDBOX_API_KEY=CODE_EXECUTION_API_KEY + EXPOSE_NGINX_PORT=3000 回环 + Caddy ACME 边缘；小内存把 VECTOR_STORE 切 pgvector 省掉 Weaviate 容器（约 1.5G）；3 告警（Kuma /console、/opt/dify 盘 >80%、Healthchecks 死信 26h）+ 夜间 pg_dump -Fc + 上传卷 restic→R2（$0 出口）+ 月度 weaviate 停机快照与 5433 恢复演练；5 坑（80 裸奔泄漏 /install 管理员创建页、restart 不吃 .env 变更必须 up -d、切向量库不迁数据、sandbox token 缺省、2C4G 下 Weaviate 摄取 OOM）；版本注：钉 1.20.0（最新 release，捆绑 difyctl CLI）留前版镜像 7 天；边界：要 SSO-SCIM/审计/SLA → Dify Enterprise，纯聊天 UI → Open WebUI，重数据管道 → n8n。RAM-before-cores。"
---

# Dify Cloud 按工作区收 $59-159/月、知识文档还封顶？LLM 应用平台搬上 VPS，$0 边际成本自建 RAG + 工作流引擎

"企业级 AI 应用"的标准姿势是 SaaS 平台：给团队配一个 **Dify Cloud** 工作区，把内部知识库丢进去做 RAG，再拖几条工作流接 OpenAI/DeepSeek。账单长这样：

- **Sandbox（免费）**：每月约 200 条消息额度，应用、知识文档数量受限——够试用，不够正经干活；
- **Professional**：$59/工作区/月（3 成员、50 应用、500 知识文档、5GB 知识存储、5,000 消息额度/月、2 万触发事件）——一年 $708；
- **Team**：$159/工作区/月，成员与上限放宽——一年 $1908；
- 而且**两个付费档都是 BYOK**：模型 API key 你自己出，token 按量另付，平台费只是"工作区容器费"；
- **数据在别家**：你的知识库、工作流、会话记录都在 Cloud 的库里，退出路径靠导出。

而 Dify 本身（GitHub ~162k star，langgenius/dify）就是给自托管准备的：官方文档声明最低 **2 核 / 4 GiB 内存**（Docker Compose ≥ 2.35.0 + OpenSSL），一整套 11 个容器（api、worker、worker_beat、web、plugin_daemon、postgres、redis、weaviate、sandbox、ssrf_proxy、nginx）在 **4C8G VPS** 上跑得很宽裕，知识文档、应用、成员**全都不封顶**。整包 $0 边际成本。

> 诚实说在前面：自托管 ≠ 零成本——**模型 token 仍要付**（OpenAI/DeepSeek 按量），除非接本地 Ollama 把 RAG 的 embedding 与推理也打 $0（见 [Ollama 本地 LLM 部署](/posts/vps-ollama-local-llm-deployment)）。本文省的是：(a) 每工作区 $708-1908/年的订阅费；(b) 知识文档/应用/成员三重封顶；(c) 知识库、工作流、会话数据 100% 在自己机器上。本文面向"**小团队 + 内部知识库 RAG + 需要接多家 LLM 供应商 + 不需要 SSO/SLA**"的场景；如果只是想套个聊天 UI 玩单个模型，[Open WebUI](/posts/open-webui-ollama-vps-deployment) 更轻。

## 一、成本账：先算清楚再动手

场景：1 个团队工作区，内部知识库 500-5000 篇文档（产品文档/SOP/客户 FAQ），每天多人调用，工作流接 2-3 家 LLM 供应商。

| 方案 | 价格（约数） | 每工作区 / 年 | 知识文档 | 应用 | 成员 |
|------|:---:|:---:|:---:|:---:|:---:|
| Dify Cloud Sandbox | $0（约 200 消息/月） | $0 | 受限 | 5 | 1 |
| Dify Cloud Professional | ~$59/月 | **$708** | 500 / 5GB | 50 | 3 |
| Dify Cloud Team | ~$159/月 | **$1908** | 更多 | 更多 | 更多 |
| **Dify OSS（你的 VPS）** | **$0** | **$0** | **不限** | **不限** | **不限** |

注意：LLM token 成本是**两侧共担**的——Cloud 与 OSS 都是 BYOK（自带 key），差别只在平台订阅费、数量上限和数据位置。再叠一层：OSS 侧可以把 embedding/检索切到本地 [BGE + FAISS 纯本地语义检索](/posts/vps-bge-embeddings-reranker-semantic-search) 或 Ollama，把 RAG 全链路打到 $0。

结论：**每个工作区省 $708-1908/年，知识库规模不再封顶，数据 100% 在自己手里**。RAG 平台比知识库更值钱，因为它锁住的不只是文档，是你调优过的工作流与插件配置。

## 二、架构：11 个容器分别在干什么

Dify 1.x 的 docker compose 默认捆绑 PostgreSQL + Weaviate，开箱即用：

| 容器 | 角色 | RAM 预算（规划值，非实测） |
|------|------|:---:|
| api（Flask） | 请求入口、应用 API | ~600M-1G |
| worker / worker_beat | Celery 异步任务 + 定时任务（知识摄取、索引） | ~600M |
| web（Next.js） | 控制台与前端 | ~400M |
| plugin_daemon | 1.0+ 插件运行时 | ~300M |
| postgres | 全部应用数据（含 pgvector 可选） | ~300-500M |
| redis | 缓存 + Celery broker | ~100M |
| weaviate | 默认向量库 | ~1-1.5G |
| sandbox | 代码执行（Agent 工具） | ~150M |
| ssrf_proxy | 出站代理，防 SSRF | ~50M |
| nginx | compose 内部网关（默认 80） | ~30M |

合计 idle 约 **4-5G**：4C8G 宽裕，2C4G 是官方最低线（RAG 摄取并发上会开始 swap）。**省内存大招**：`.env` 里把 `VECTOR_STORE` 从默认 weaviate 切到 **pgvector**，直接省掉 Weaviate 容器（约 1.5G），向量索引用已捆绑的 PostgreSQL 承载——2C4G 也能舒服跑。代价是超大规模（千万级 chunk）检索性能不如 Weaviate 调优后好，团队内部知识库无所谓。

## 三、部署：30 分钟 11 容器 + Caddy 边缘

4C8G VPS（2C4G 需切 pgvector）。目录 `/opt/dify`。

```bash
# 1. 拉取指定版本（当前最新 release，含 difyctl CLI）
git clone --branch 1.20.0 --depth 1 https://github.com/langgenius/dify.git /opt/dify
cd /opt/dify/docker
cp .env.example .env

# 2. 必填：Agent 本地沙箱共享 token（缺了 agent sandbox 起不来）
TOK=$(openssl rand -hex 32)
echo "DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$TOK" >> .env

# 3. 替换捆绑的开发凭据
echo "DB_PASSWORD=$(openssl rand -hex 16)" >> .env
echo "REDIS_PASSWORD=$(openssl rand -hex 16)" >> .env
SA=$(openssl rand -hex 32)
echo "SANDBOX_API_KEY=$SA" >> .env
echo "CODE_EXECUTION_API_KEY=$SA" >> .env   # 两者必须同一强密钥

# 4. 端口 + 远端 WebSocket
echo "EXPOSE_NGINX_PORT=3000" >> .env
echo "NEXT_PUBLIC_SOCKET_URL=wss://dify.example.com" >> .env

# 5.（可选，2C4G）省掉 Weaviate 容器
# echo "VECTOR_STORE=pgvector" >> .env

# 6. 启动
docker compose up -d
docker compose ps --all   # 常驻服务应 Up/healthy；init_permissions 是任务型，Exited(0) 为正常
```

`http://<ip>/3000/install` 创建管理员，之后全部走域名：

```
# /etc/caddy/Caddyfile
dify.example.com {
    tls admin@example.com
    encode gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
caddy reload
ufw allow 80,443/tcp && ufw deny 3000/tcp   # 3000 只走回环 + Caddy
```

两个要点：

- **`.env` 之后任何改动都要 `docker compose up -d`（重建）而不是 `restart`**——restart 保留容器旧环境变量，官方文档专门标了这条；
- 服务级覆盖放 `docker/envs/<域>/<服务>.env`（如 `envs/infrastructure/nginx.env` 里 `NGINX_CLIENT_MAX_BODY_SIZE=200M`），公共凭据放 `envs/core-services/api-worker.env`；改完 `docker compose config --quiet` 校验再 `up -d`。

## 四、接模型与第一条 RAG 流水线

1. **模型**：控制台 → 模型供应商，加 OpenAI / DeepSeek / OpenAI 兼容端点；接本地 Ollama 就填 `http://127.0.0.1:11434`（compose 网络内用 `http://host.docker.internal:11434` 或同网段容器名），embedding 模型选 qwen-embed 或本地 bge 系列，全链路不出网；
2. **知识库**：上传 500-5000 篇文档，切分/索引模式在知识库设置里调（默认自动切分 + top-k 召回），摄取走 worker 队列，大文档批跑时盯着 worker 内存；
3. **工作流**：可视化画布 40+ 节点（LLM、代码、条件、迭代器、知识检索、问题分类器…），把"检索 → 组织上下文 → LLM → 引用标注"拖成标准 RAG 应用，或直接建 Agent 应用挂插件市场工具；
4. **API**：应用页生成 API Key，`POST /v1/chat-messages`（`response_mode: streaming`）即可嵌进自己的站点；`difyctl`（1.20 起捆绑在 release 附件里）支持把应用/工作流导出成 YAML 进 Git 做 CI/CD，升级不丢配置。

## 五、监控、备份与告警

**3 告警**（沿用本站标准三件套）：

1. **Kuma**：`https://dify.example.com/console/`（HTTP 200 即活）；
2. **磁盘**：`/opt/dify` 用量 >80%（Weaviate 索引 + `volumes/app/storage` 上传文件是增长大头）；
3. **Healthchecks**：夜间备份任务死信 26h。

**备份**（夜间 cron，restic → R2，$0 出口）：

```bash
# 1. 一致性 DB 快照（零停机）
docker compose -f /opt/dify/docker/docker-compose.yaml exec -T postgres \
  pg_dump -Fc "$DB_USER" > /opt/dify/backups/dify_$(date +%F).pgdump

# 2. 上传卷（知识文档原件 + 附件）
restic -r r2:dify-backup backup /opt/dify/volumes/app/storage

# 3. 月度：Weaviate 停机快照（约 10 秒窗口）+ 全量 volumes
#    docker compose stop weaviate && tar czf /opt/dify/backups/weaviate.tgz -C /opt/dify/volumes weaviate && docker compose start weaviate
```

**恢复演练**：每月 1 号开 `EXPOSE_NGINX_PORT=3001` 起一套 5433 端口 PG，`pg_restore` + 挂回上传卷，跑通一条 RAG 检索即销案。

## 六、5 个坑

1. **80 裸奔**：compose 内 nginx 默认占宿主 80，`/install` 是**公开的管理员创建页**——不做 Caddy/防火墙前，公网 IP 扫到就能建管理员；3000 端口只许回环；
2. **restart ≠ up -d**：改 `.env` 后 `docker compose restart` 吃的是旧变量（官方文档专门标注），必须 `up -d` 重建容器；
3. **切向量库/DB 不迁数据**：`VECTOR_STORE`、数据库类型只在首次启动前生效，启动后再切是空库，已有 RAG 索引不会搬过去；
4. **沙箱 token 缺省**：`DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` / `SANDBOX_API_KEY` 不设或设弱值，agent 代码执行沙箱要么起不来要么等于开门；
5. **2C4G 下 Weaviate 摄取 OOM**：并发跑大文档批摄取时 Weaviate 最先到 OOM-kill（worker 重试掩盖了故障，表现为"索引永远卡在 99%"）——上 4C8G 或切 pgvector。

## 七、版本注与边界

- **版本注**：钉 **1.20.0**（当前最新 release，附件含 `difyctl` CLI 多平台二进制）；升级 = 同目录切新 tag + `up -d`，**前版镜像保留 7 天**再清；
- **边界**：要 SSO/SCIM、审计日志、合规、SLA → **Dify Enterprise**（商业支持）；知识库要千万级 chunk / 99.9 检索 → 拆 PG + Weaviate/Qdrant 到独立 DB 机；**4C8G 是本文甜点位**；纯聊天 UI 需求 → [Open WebUI](/posts/open-webui-ollama-vps-deployment)；重数据管道编排（清洗 ETL）→ [n8n](/posts/n8n-ai-automation-workflows)。

**RAM-before-cores**：11 个容器里 Weaviate + api/worker 是大头，4G 机切 pgvector，8G 机默认 Weaviate 即可，加核不如加内存。

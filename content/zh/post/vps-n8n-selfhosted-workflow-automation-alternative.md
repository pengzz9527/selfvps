---
title: "$4,788/年 → ~$110/年：VPS 自托管 n8n 工作流自动化，替代 Zapier 按任务计费，执行量零上限"
date: 2026-12-18T10:20:00+08:00
lastmod: 2026-12-18T10:20:00+08:00
slug: vps-n8n-selfhosted-workflow-automation-alternative
tags:
  - "n8n"
  - "zapier"
  - "automation"
  - "workflow"
  - "selfhosted"
  - "docker"
  - "postgres"
draft: false
image: /images/posts/vps-n8n-selfhosted-workflow-automation-alternative/featured.png
description: n8n（fair-code，Sustainable Use License 内部业务用途免费、无执行/用户/工作流上限，1,500+ 集成、9,000+ 官方模板，n8n README 2026-12）在 4GB VPS 上 $0 许可替代 Zapier Team：5 人团队 120 个工作流、5 万 tasks/月（平均每跑 4 个动作步骤）按 2026-11 牌价 = Team 50k 档（25 席位）$399/月年付 = $4,788/年（月付 $598.50/月 = $7,182/年；Pro 单席位 50k 档 $289/月年付但只给 1 个用户；超额转 PAYG 更高单任务费率）。自托管 Hetzner CX23（1vCPU/4GB NVMe，€5.99/月 ≈ $89/年）+ Caddy ACME + R2 备份（~$6/年）+ 域名（~$15/年）≈ $110/年，省 98%。20 分钟部署：钉 docker.n8n.io/n8nio/n8n:3.6.6（2026-12-17 发布，v3 稳定线），postgres:16-alpine + N8N_EXECUTIONS_DATA_PRUNE 14 天 + Caddy 反代。5 坑（1GB 死局：50 并发 OOM、webhook 404，2GB 底线 4GB 舒适 + 并发上限；周级滚动发布 + 版本线分裂：2.x 维护到 2027-12、1.x EOL 2027-01-31，必须钉镜像 tag；Sustainable Use License 边界：内部用途免费不限，自动化咨询收费合法，❌ 卖托管 / 嵌入付费产品 / .ee Enterprise 功能要商业协议；SQLite vs Postgres：queue 模式必须 Postgres，执行数据 0.76MB vs 1.8MB/次，开 prune 防磁盘膨胀；凭证 + N8N_ENCRYPTION_KEY 都在库里，pg_dump→R2 每日 + 重建剧本必配）。版本注：钉 3.6.6（2026-12-17 发布）。边界：≤100 tasks/月且两步骤 Zap → Zapier 免费档 $0；要 9,000+ 应用集成 + SSO/SOC2/SLA → Zapier Team/Enterprise；5 万 tasks 多席位 → 自托管；200 万 tasks 多区域 HA → n8n Cloud 或自托管 queue 集群。
---

# $4,788/年 → ~$110/年：VPS 自托管 n8n 工作流自动化，替代 Zapier 按任务计费，执行量零上限

这个系列之前覆盖了错误监控（[Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/)）、ETL（[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/)）、CRM（[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/)）和社媒排期（[Postiz](/zh/post/vps-postiz-selfhosted-social-scheduler-alternative/)）。还剩一块没拆：业务系统之间的「胶水」——表单进 CRM、工单进 Slack、Webhook 进数据库。这块 SaaS 通常是 Zapier，计费逻辑是**按 task 计费：每个成功执行的动作步骤算一个 task**，跑得多交得多，超额更贵。n8n 是同一件事的自托管版本：可视化画布 + JS/Python 代码节点 + AI Agent 节点，1,500+ 集成（n8n README 口径），内部用途**免费且无执行上限**。

## 1. 算账：$4,788/年 的账单怎么来的

场景：5 人小团队，120 个工作流（销售线索进 CRM + 通知 Slack、工单状态同步、报表生成、AI 摘要入库等），月均 **50,000 tasks**（平均每跑触发 4 个动作步骤）。

Zapier 2026-11 牌价（zapier.com/pricing，年付口径，美元）：

| 方案 | 席位 | Tasks/月 | 年付价 | 折算月付 |
|---|---|---|---|---|
| Free | 1 | 100（仅两步 Zap） | $0 | $0 |
| Pro 10k | 1 | 10,000 | $129/月 | $193.50 |
| Pro 50k | 1 | 50,000 | $289/月 | $433.50 |
| **Team 50k** | **25** | **50,000** | **$399/月** | **$598.50** |
| Team 100k | 25 | 100,000 | $599/月 | $898.50 |
| 2M 封顶档 | 25 | 2,000,000 | $3,389/月 | $5,099/月 |

关键结构：**Pro 只有 1 个席位**——5 个人都要建/改 Zap，只能上 Team 档（25 席位，2,000 tasks 起 $69/月年付）。所以 5 万 tasks + 5 用户 = Team 50k = **$399/月年付 = $4,788/年**。月付口径 $598.50/月 = $7,182/年。超额后转 PAYG，单任务费率更高（20k 档 $1.78/千 task，50k 档 $1.09/千 task，越超越贵）。

自托管 n8n 成本（2026-12 牌价）：

| 项目 | 月付 | 年付 |
|---|---|---|
| Hetzner CX23（1vCPU/4GB NVMe） | €5.99 ≈ $7.4 | $89 |
| Cloudflare R2 备份（~1GB pg_dump 快照） | ~$0.5 | ~$6 |
| 域名（n8n.yourdomain.com） | — | ~$15 |
| **合计** | **~$9/月** | **~$110** |

**$4,788/年 → ~$110/年，省 98%。** 而且结构变了：Zapier 是「跑一次算一次钱」，自托管是「机器闲着也按包月付」——所以只有 task 量稳定且超过 ~1 万/月时才划算（§6 边界）。

内存口径（第三方负载测试，n8n 2.42.6 + Postgres，2026-10）：空闲整机 ~510MB；1vCPU 扛 ~10 次/秒简单 webhook 执行；2vCPU ~18 次/秒；4vCPU ~27 次/秒。CPU 不是瓶颈，**内存才是**（见坑 1）。

## 2. 部署：20 分钟，3 个容器

一台 2vCPU/4GB VPS（Hetzner CX23 起步够用；要跑 AI Agent 节点 / 大文件工作流上 4GB+ 8GB 档）。Debian 12/13 或 Ubuntu 24.04。

```yaml
# ~/n8n/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: n8n
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n"]
      interval: 5s
      retries: 10

  n8n:
    image: docker.n8n.io/n8nio/n8n:3.6.6   # 钉死 tag，勿用 :latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"               # 只绑回环，走 Caddy
    environment:
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_ENCRYPTION_KEY=                # 首次启动自动生成并持久化，备份必带
      - N8N_EXECUTIONS_DATA_PRUNE=true
      - N8N_EXECUTIONS_DATA_PRUNE_MAX_AGE=14
      - TZ=Asia/Shanghai
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data

volumes:
  pg_data:
  n8n_data:
  caddy_data:
```

Caddyfile（ACME 自动签证书）：

```
n8n.yourdomain.com {
    reverse_proxy 127.0.0.1:5678
}
```

```bash
mkdir -p ~/n8n && cd ~/n8n
# .env 放 POSTGRES_PASSWORD（openssl rand -hex 32）
docker compose up -d
curl -fsS http://127.0.0.1:5678/healthz   # → {"status":"ok"}
```

首启后进 `https://n8n.yourdomain.com` 建管理员账号（本地部署没有注册流程）。Docker Hub 拉 `n8nio/n8n` 失败时换 `docker.n8n.io/n8nio/n8n:3.6.6`，同一镜像。

## 3. 迁移：Zapier → n8n 怎么搬

- **n8n 支持 Zapier JSON 导入**（Workflows → Import from URL/File，内置 Zapier 节点映射）。但 app 名对不上的部分要手工接：n8n 的 app 节点 + HTTP Request 节点兜底，任何有 API 的服务都能直连。
- **轮询换 Webhook** 是隐形收益：Zapier Pro 轮询间隔 2 分钟（Free 15 分钟），n8n 的 Webhook 触发器是 push，秒级。把 `when X happens` 类触发器全换成 Webhook，延迟从分钟级降到秒级，还少跑大量空轮询。
- **模板库**：n8n 官方 9,000+ 模板，多数场景（Slack 通知、Google Sheets 落库、OpenAI 摘要）有现成可改。
- 凭证要重录一遍（n8n 的 credential 体系不同），这是迁移中实际最花时间的部分。120 个 Zap 的存量，按每个 10 分钟估 ≈ 20 人时。

## 4. 扩展：什么时候上 queue 模式

单机默认模式（主进程内并发）能扛 ~20 并行执行/秒（1GB 主进程内存上限测试口径）。超过就上 queue 模式：

- 依赖 **Postgres**（硬要求，SQLite 不支持）+ **Redis/Valkey**（本系列 [Valkey 自托管](/zh/post/vps-valkey-selfhosted-redis-replacement/) 那篇能直接复用）
- 环境变量：`N8N_QUEUE_BULL_REDIS_HOST`、`N8N_EXECUTOR_TYPE=queue`、`N8N_CONCURRENCY_PRODUCTION_LIMIT`
- 起 1~N 个 worker 容器共用同一套 Postgres，横向加 worker 就横向加吞吐

5 万 tasks/月（≈35 tasks/分钟均值）单机绰绰有余，queue 模式是给 50 万+/月的量级留的。

## 5. 5 个坑

1. **1GB 内存是死局**：第三方负载测试（n8n 2.42.6）里 1GB 机器 50 个并发请求 → OOM 崩溃 4 次、期间 webhook 全 404，靠 `N8N_CONCURRENCY_PRODUCTION_LIMIT=5` 才止住。结论：**2GB 是底线，4GB 舒适**。大文件/Code 节点工作流单条峰值可到 2GB+（2,000 items 在节点间传），8GB 更稳。
2. **周级滚动发布 + 版本线分裂**：n8n 每周发版。2026-12 口径：v3（当前 3.6.6）是稳定线且为 Cloud/Docker 默认；2.x 只收安全补丁到 2027-12；**1.x EOL 2027-01-31**。必须钉镜像 tag（`3.6.6`），`latest` 会让你的自动化在任意一个周四挂掉。升级前先在下线环境跑回归。
3. **License 边界要认**：n8n 是 fair-code（Sustainable Use License），**内部业务用途免费、无执行/用户/工作流上限**；给客户提供自动化咨询/代建工作流也合法（客户只拿产出，不碰编辑器）。**不合法**：把 n8n 当托管服务卖、嵌进自己的付费产品、或删 license 头。`.ee` 目录（SAML SSO、environments 等）要 Enterprise 商业协议。拿不准就发邮件 license@n8n.io。
4. **SQLite vs Postgres**：单机轻负载 SQLite 够用且省 120~300MB 内存；但 queue 模式必须 Postgres，且 Code 密集型执行数据 Postgres 只占 ~0.76MB/次 vs SQLite ~1.8MB/次。两个都开 `N8N_EXECUTIONS_DATA_PRUNE=true`（14 天）+ 定期 prune 工作流，否则执行历史每月吃几个 GB 磁盘。
5. **凭证和加密密钥都在库里**：workflow 定义、credential 密文、`N8N_ENCRYPTION_KEY` 全在 Postgres 里——库丢了等于自动化全失忆。`pg_dump` 每日 + 密钥一起推到 R2（[备份管道这篇](/zh/post/vps-tar-backup-pipeline-r2/) 的套路直接套），留一份异地重建剧本（`docker compose up` 前先把 dump 灌回）。

## 6. 边界：什么时候别自托管

- **≤100 tasks/月、只用两步 Zap** → Zapier 免费档 $0，为它开一台 VPS 不划算。
- **要 9,000+ 应用集成、SSO/SOC2/99.9 SLA、1 分钟级轮询 Team 功能** → Zapier Team/Enterprise，付 $399/买的是集成广度 + 合规，不是计算。
- **5 万~50 万 tasks/月、多用户、无合规要求** → 自托管 n8n（本文）。
- **200 万+ tasks/月、多区域 HA、要厂商兜底** → n8n Cloud 或自托管 queue 集群 + 多副本。
- 纯一次性任务 → 不建工作流，写个 cron + curl 脚本就行。

**版本注**：钉 n8nio/n8n:3.6.6（2026-12-17 发布，v3 稳定线）；Zapier 牌价取自 2026-11-17 的 zapier.com/pricing。

---
title: "$2,700/年 → $360/年：VPS 自托管 Mattermost 做团队 IM，替代 Slack，AI 接你自己的 LLM 零成本"
date: 2026-12-11T21:00:00+08:00
lastmod: 2026-12-11T21:00:00+08:00
slug: vps-mattermost-selfhosted-slack-alternative
tags:
  - "mattermost"
  - "slack"
  - "teamchat"
  - "selfhosted"
  - "docker"
  - "llm"
draft: false
image: /images/posts/vps-mattermost-selfhosted-slack-alternative/featured.png
description: 15 人团队用 Slack 想要 AI（每日复盘、AI 摘要、高级检索）只能走 Business+ 年付 $15/人/月，年账单 $2,700；Pro 版 $7.25/人/月又阉割了这些 AI 功能。Slack 的 AI 是「按席位买断」的，团队越大、AI 越贵。Mattermost 是开源（Team Edition 走 MIT）的团队 IM，一个 Go 二进制 + PostgreSQL + Caddy 反代就能起，消息、文件、频道 100% 留在自有机房。本文完整流程：2C4G VPS 上固定 mattermost-team-edition:12.1.0 + postgres:18-alpine，Caddy ACME 反代 8065 只绑 loopback，容器 uid=2000 挂载六个数据卷，关遥测；关键一步是把官方 Agents 插件（Copilot）的 OpenAI-Compatible 端点指到你已有的 Ollama/vLLM，extra_hosts 用 host-gateway，Ollama 只支持 Chat Completions 要把「Use Responses API」关掉——这样团队 IM 里直接长出一个零边际成本的 LLM 副驾驶：频道摘要、未读聚合、AI 语义检索、MCP 工具调用，全部走你自己的模型，不花一分钱。监控三件套（Kuma /api/v4/system/ping、磁盘 >80%、Healthchecks 26h dead-man）+ restic 每日 pg_dump -Fc + 数据卷推 R2 按 GB 计费、0 出口流量。VPS 月成本约 $30，一年 $360，比 Slack Business+ 省 87%。含 Slack 定价拆解（含 AI 档位）、Mattermost 各版本边界、升级/回滚策略、5 个坑与何时该留在 Slack。
---

我们此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[AnythingLLM](/zh/post/vps-anythingllm-selfhosted-glean-alternative/) 的企业检索，以及 [Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名全部搬到了自有机房。但还有一笔 SaaS 账单每个月都在悄悄抽走真金白银——**团队 IM**。

而且 IM 这笔钱最隐蔽的地方在于：**AI 是锁在高档位里的**。Slack 的每日复盘（daily recaps）、AI 对话摘要、高级 AI 检索、tokenless Slackbot，全都挂在 Business+/Enterprise+ 上，按席位计费。团队越大、想用的 AI 越多，账单越陡。今天把这块补上：**用 Mattermost 自托管替代 Slack，顺手把「AI 副驾驶」接到你自己的 LLM 上，零边际成本。**

## 一、算账：一个 15 人团队在 Slack 上花多少（含 AI 的账）

先拆解 Slack 现行定价（公开价目，2026）：

| 方案 | 价格（年付） | 价格（月付） | 关键限制 / 卖点 |
| --- | --- | --- | --- |
| Free | $0 | $0 | **90 天消息历史**，最多 10 个应用，huddle 仅 1:1 |
| Pro | 约 $7.25/人/月 | 约 $8.75/人/月 | 无限历史、无限应用、群组 huddle、Workflow Builder；**基础 AI** |
| Business+ | 约 $15/人/月 | 约 $18/人/月 | 高级 AI（复盘/摘要/高级检索）、SAML SSO、SCIM、DLP |
| Enterprise+ | 约 $45/企业/人/月（公开参考价） | 联系销售 | 企业检索、多 SAML、无限工作区、HIPAA、无周限 Slackbot |

关键限制不是价格，是 **AI 档位**：Pro 只有基础 Slackbot，真正好用的 AI（每日复盘、AI 摘要、高级检索、tokenless Slackbot 按 $540/人/年 = $45/人/月 计价）都在 Business+/Enterprise+ 上。一个 15 人团队想要「带 AI 的 Slack」，走 Business+ 年付：

```
15 人 × $15/人/月 × 12 个月 = $2,700/年
```

如果按月付（$18/人/月）就是 15 × $18 × 12 = **$3,240/年**。而这还只是聊天——高级 AI 检索、CRM 行、工作流高级分支又都分档收费。

自托管方案：

```
2C4G VPS（$20~30/月，本系列惯用档位）≈ $300/年
+ 域名 $10/年 + R2 备份（几 GB 数据，月 $0.01 档）≈ $15/年
= 一年 $360 上下
+ AI 副驾驶 = 复用本系列已有的 Ollama/vLLM 推理机，边际成本 $0
```

**$2,700 → $360，省 87%。** 而且聊天数据、文件、账号全部留在自己的 VPS；更重要的是——**Slack 要按席位买断的 AI，你用 Mattermost + 自己的 LLM 是 $0**（模型跑在那台已经 24/7 开的推理机上，不额外加钱）。团队从 15 人涨到 150 人，聊天和 AI 的成本都不再随席位线性上涨。

## 二、Mattermost 是什么，能不能替代

[Mattermost](https://mattermost.com) 是一个开源的团队 IM / 协作平台，Go 写的单二进制，定位就是自托管的 Slack。2026 年它分几档，先搞清楚你要哪一档：

| 版本 | 价格 | 授权 | 适合谁 | 关键限制 |
| --- | --- | --- | --- | --- |
| **Team Edition** | 免费 | MIT（编译版） | <250 激活用户、不要 SSO 的小团队 | **没有 SSO**（v11 起 GitLab SSO 已移除）、单服务器 |
| **Entry** | 免费 | 商用（EE 免费档，无需 license key） | <50 人、要 SSO 的评估期团队 | 全功能但限速：10,000 条历史上限、无合规/HA、社区支持 |
| **Professional** | 付费（按席位年订阅） | 商用 | ≤250 人、要 SSO/AD-LDAP、需官方支持 | 单服务器、≤250 |
| **Enterprise / Advanced** | 付费 | 商用 | 强合规、HA、气隔（air-gapped）、>250 人 | 无席位上限，找销售报价 |

技术栈很简单：**一个 Go 二进制 + PostgreSQL**（v12.0 起要求 PG15+，v11.7 要 PG14）。官方给的是 `mattermost/docker` Compose 仓库，跑 `mattermost-team-edition` 镜像 + Postgres，可选 Nginx 前置。资源要求低——官方口径 1~1000 用户只要 1 vCPU + 2 GB（那是 Mattermost 自身，另加 Postgres 内存），正好落在本系列惯用的 2C4G 档位，绰绰有余。

判断一句话：**标准企业内部用（频道、DM、线程、huddle/Calls、文件、应用/机器人集成、AI 副驾驶）Team Edition 全够；要 SSO/合规/审计/HA 或 >250 人，上 Entry/Professional/Enterprise，或者留在 Slack。**

## 三、30 分钟部署：2C4G VPS + Docker Compose

### 3.1 机器准备

延续本系列：Hetzner CX22 / 同档（2C4G 起），Ubuntu 24.04，Docker 已装。

```bash
sudo apt install -y caddy
sudo systemctl enable --now caddy
```

> 团队里要跑 Ollama/vLLM 的话，建议放在**这台推理机**（本系列 [vLLM 那篇](/zh/post/vps-vllm-selfhosted-llm-inference-api/)）上，而不是塞进这台 2C4G——聊天和推理分箱，互不影响、都稳定。

### 3.2 项目结构

```
/opt/mattermost/
├── compose.yaml
├── .env
└── volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
```

### 3.3 Docker Compose（固定版本）

**先说版本策略**：截至 2026-12-11，最新稳定版是 **v12.1（2026-11-16 发布，已 4 周稳定）**；ESR（扩展支持）线是 v11.7。按本系列惯例**不追当天版**，钉死 `12.1.0`，不追 `:latest`：

```yaml
services:
  postgres:
    image: postgres:18-alpine          # v12 要 PG15+；官方 compose 默认 PG18，几年内不踩 EOL
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    environment:
      POSTGRES_USER: mmuser
      POSTGRES_PASSWORD: ${PG_PASSWORD}
      POSTGRES_DB: mattermost
      TZ: ${TZ:-UTC}
    volumes:
      - /opt/mattermost/volumes/db:/var/lib/postgresql/data
    mem_limit: 1600m                   # 2C4G：给 DB 1.5G
    cpus: 2
    healthcheck:
      test: pg_isready -U mmuser -d mattermost || exit 1
      interval: 10s
      timeout: 5s
      retries: 5

  mattermost:
    image: mattermost/mattermost-team-edition:12.1.0
    pull: always
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    environment:
      MM_SQLSETTINGS_DRIVERNAME: postgres
      MM_SQLSETTINGS_DATASOURCE: postgres://mmuser:${PG_PASSWORD}@postgres:5432/mattermost?sslmode=disable&connect_timeout=10
      MM_SERVICESETTINGS_SITEURL: https://chat.example.com
      MM_SERVICESETTINGS_ENABLEOPENSERVER: "false"
      MM_TELEMETRYSETTINGS_ENABLETELEMETRY: "false"    # 关键：关遥测，数据不出机房
      MM_LOGSETTINGS_ENABLECONSOLE: "true"
      MM_LOGSETTINGS_ENABLEFILE: "true"
    volumes:
      - /opt/mattermost/volumes/app/mattermost/config:/mattermost/config
      - /opt/mattermost/volumes/app/mattermost/data:/mattermost/data
      - /opt/mattermost/volumes/app/mattermost/logs:/mattermost/logs
      - /opt/mattermost/volumes/app/mattermost/plugins:/mattermost/plugins
      - /opt/mattermost/volumes/app/mattermost/client/plugins:/mattermost/client/plugins
      - /opt/mattermost/volumes/app/mattermost/bleve-indexes:/mattermost/bleve-indexes
    extra_hosts:
      - "host.docker.internal:host-gateway"   # 关键：让容器里能访问宿主机上的 Ollama/vLLM
    ports:
      - "127.0.0.1:8065:8065"                # 关键：只绑 loopback，Caddy 反代进去
    mem_limit: 2000m
    cpus: 2
    user: "2000:2000"                        # 官方镜像内 app 用户 uid=2000
    healthcheck:
      test: curl -fsS http://localhost:8065/api/v4/system/ping || exit 1
      start_period: 5m
      interval: 30s
      timeout: 10s
      retries: 10
```

`.env`（生成强口令）：

```bash
cat > /opt/mattermost/.env <<'EOF'
PG_PASSWORD=改一个强口令
TZ=Asia/Shanghai
EOF
chmod 600 /opt/mattermost/.env
mkdir -p /opt/mattermost/volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
chown -R 2000:2000 /opt/mattermost/volumes/app/mattermost
```

> 六个数据卷是官方约定的固定集：`config`（配置）、`data`（文件/附件）、`logs`、`plugins`、`client/plugins`、`bleve-indexes`（全文检索索引）。备份时全带，缺一就 404 或搜不动。

### 3.4 Caddy ACME + 反代

`/etc/caddy/Caddyfile`：

```
chat.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8065
}
```

```bash
sudo systemctl reload caddy
docker compose -f /opt/mattermost/compose.yaml up -d
curl -s https://chat.example.com/api/v4/system/ping          # 期望 {"status":"OK"}
```

首次启动会引导创建一个系统管理员账号，即 admin。用浏览器登录，建团队、拉人、开频道，发几条消息、传个附件、开一个 huddle/Calls 通话，确认收发正常。

### 3.5 接入你自己的 LLM（零成本 AI 副驾驶）

这是本文的「AI」部分，也是和 Slack 拉开差距的地方。Mattermost 官方的 **Agents 插件**（`mattermost-ai`，控制台里叫 Copilot）支持「Bring your own LLM」——直接接 OpenAI-Compatible 端点，Ollama 和 vLLM 都在支持列表里：

1. 系统控制台 → **Plugins → Agents/Copilot → Add an AI Bot**；
2. **Service 选「OpenAI Compatible」**；
3. **API URL** 填 `http://host.docker.internal:11434/v1`（Ollama）或你 vLLM 的 `http://host.docker.internal:8000/v1`——注意 3.3 里加的 `host-gateway`，容器里 `localhost` 指到容器自己，**不是**宿主机上的模型，必须走 `host.docker.internal`；
4. **API Key** 留空（Ollama 不需要）；
5. **Default model** 填模型名（如 `qwen2.5:7b`）；
6. **把「Use Responses API」关掉**——Ollama/vLLM 本地端点只支持 Chat Completions，Responses API 打开会直接报错。

接好之后，团队 IM 里就长出了这些**全部走你自己模型、边际成本 $0** 的能力：

- 一键**频道/线程/未读摘要**（"Ask Agents about this channel"）；
- **AI 语义检索**（关键词 + 语义双通道，`bleve-indexes` 卷配合）；
- **MCP 工具调用**：agent 可以以使用者本人的权限搜/发 Mattermost、调 MCP 工具、处理文件——把 [n8n](/zh/post/n8n-ai-automation-workflows/) 的工作流挂进来做自动分诊/汇总都行。

> 边界：在 Team/Entry 上配**单个** LLM 没问题；控制台文档里「为 Copilot 定义多个 LLM」要 **Enterprise** 许可。你要多模型切换就上 Professional/Enterprise，或者用 n8n 自己做路由。

## 四、监控与备份

### 4.1 监控：三件套

| 探针 | 目标 | 频率 | 失败动作 |
| --- | --- | --- | --- |
| Kuma HTTP（本系列自建） | `https://chat.example.com/api/v4/system/ping`（期望 `{"status":"OK"}`） | 1/分钟 | Telegram 告警 |
| 磁盘 >80% | `data` 卷（文件/附件）+ `bleve-indexes` 持续落盘，是主要增长源 | 5 分钟 | Telegram 告警 |
| Healthchecks dead-man | 每日 03:00 跑 restic 成功后 ping；**26h 没 ping = 备份挂了** | 每日 | Telegram 告警 |

### 4.2 备份：restic → R2（0 出口流量）

Mattermost 的数据分两块，恢复优先级不同：**数据库（消息/用户/团队/配置）> 数据卷（文件/附件 + 检索索引 + 插件）**。

```bash
#!/usr/bin/env bash
# /root/bin/mattermost-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) 先 pg_dump 逻辑备份（跨 PG 大版本升级 / 还原到干净机更友好）
docker compose -f /opt/mattermost/compose.yaml exec -T postgres \
  pg_dump -Fc -U mmuser mattermost \
  > /opt/mattermost/volumes/backup/mm-$(date +%F).dump

# 2) restic 全量备卷（六个 app 卷 + pg_dump + .env）
restic -r r2:bucket backup \
  /opt/mattermost/volumes/app /opt/mattermost/volumes/backup \
  /opt/mattermost/.env --tag "mattermost-$(date +%F)"
restic forget --tag "mattermost-*" --keep-daily 7 --keep-weekly 4 --prune
curl -s "https://hc.example.com/ping/mattermost-backup"
```

```bash
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/mattermost-backup.sh >> /var/log/mattermost-backup.log 2>&1" ) | crontab -
```

恢复演练：每月挑一台干净 2C4G，`restic restore` + `pg_restore` 导入，验证能登录、旧频道可搜、附件能开。

### 4.3 成本

```
备份 1~4 GB/月（附件 + 索引）→ R2 标准存储 $0.015/GB·月 ≈ $0.06/月，出口流量 $0
```

## 五、5 个坑与边界

### 坑 1：8065 端口直接暴露 = 给全网免费送多租户聊天 SaaS

compose 里 `127.0.0.1:8065:8065` 的绑定**不能省**：一旦改成 `0.0.0.0`，加上默认开放注册，你的实例就是公网上的匿名多租户聊天服务，频道里全是陌生人。开放注册 + 匿名，等于给全网建了个免费 Slack。

### 坑 2：Team Edition 没有 SSO，别拿它当 SSO 方案

v11 起 GitLab SSO 被移除，Team Edition **不提供 SSO**（SAML/OIDC/LDAP）。如果你的团队刚需 SSO，要么换 **Entry**（免费 EE 档、<50 人、带 SSO 但限速），要么 Professional/Enterprise。拿 Team Edition 硬套 SSO 需求是白折腾。

### 坑 3：升级不保留旧镜像 + PG 大版本是单向的

`:12.1.0` 钉死后，升级 `:12.2.0` 前先 `docker pull mattermost/mattermost-team-edition:12.1.0` 确认本地有旧 tag，compose 改一行重启，10 分钟可回滚。数据库迁移是单向的——**v12 要 PG15+，v11.7 要 PG14（而 PG14 已于 2026-11-12 EOL）**，升级前先把 4.2 的 `pg_dump -Fc` 再跑一遍，逻辑备份是你的退路；跨 PG 大版本时**先升 Postgres 再升 Mattermost**。

### 坑 4：容器里 LLM 端点用 `localhost` = 永远连不上模型

3.5 里最容易翻车：Mattermost 跑在容器里，`localhost:11434` 指到**容器自己**（它没有 Ollama），不是宿主机。必须用 `host.docker.internal`（3.3 的 `extra_hosts: host-gateway` 已经备好）。再加上 Ollama/vLLM 本地端点只支持 Chat Completions，**不开关「Use Responses API」** 会直接请求失败——两个坑叠一起，AI 副驾驶「装了但没反应」。

### 坑 5：Entry 版历史上限 + 免费档不是「无限」

如果你选了 **Entry**（免费 EE 档），它是「全功能但限速」：**10,000 条频道历史上限**（更旧的还在库里但看不了/搜不到）、无合规/HA、社区支持。别按「全功能」的预期上 Entry 又指望无限历史——数据会按你的留存习惯悄悄越过上限。要完整历史 + 无限制，选 MIT 的 Team Edition（<250 人）或付费档。

### 边界：什么时候还是用 Slack

- 强合规/审计/HA/气隔、>250 人、跨组织 Connect、移动端深度体验 → Slack Enterprise+ / 商用；
- 刚需 SSO 且要官方支持、团队 >50 人 → Mattermost Professional/Enterprise 或留 Slack；
- 纯个人 / <5 人临时协作 → Slack Free 或 Discord 更省事，不用开 VPS。

## 六、版本与升级路径

- **当前固定 v12.1.0**（2026-11-16 发布，至本文发布已 4 周，社区反馈稳定）；
- ESR 线 v11.7：保守团队可钉这条；
- 每 2 周 `docker pull` 检查新 tag；升级窗口选周日 02:00，升级前重跑 `pg_dump -Fc`，保留旧 tag 7 天；
- 不追当天版——发版当天先看 release notes 与社区 issue，稳了再跟进。

## 收尾

自托管清单再添一格：**Mattermost 替代 Slack，$2,700/年 → $360/年，AI 副驾驶 $0**。会议（Cal.com）、Wiki（Docmost）、项目管理（OpenProject）、LLM（vLLM）、客服（Chatwoot）、检索（AnythingLLM）、电子签名（Documenso）、团队 IM + AI（Mattermost）——八块 SaaS 全部搬进了同一组 2C4G VPS，年账单从六位数回落到三位数，而 Slack 按席位卖断的 AI，这里是**接你自己的模型、不花一分钱**。

下一篇候选：把这套「监控三件套 + restic/R2 备份 + LLM 副驾驶接线」抽成独立仓库，做成可复用的 VPS 运维基线。

---
title: "Asana/Monday 按席位收 $10-39/月、甘特图和工时还得升档？OpenProject 上 VPS，$0 边际成本自建项目管理"
date: 2026-12-09
slug: vps-openproject-selfhosted-asana-monday-alternative
tags: ["VPS", "OpenProject", "Asana", "Monday", "项目管理", "自托管", "云省钱", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-openproject-selfhosted-asana-monday-alternative/featured.png
description: "OpenProject（AGPL 开源，工作包 + 看板 + 甘特 + 工时 + 预算一体）在 2C4G VPS 上 $0 边际成本替代 Asana/Monday/Smartsheet（约 $10-39/席/月，10 人 $1200-4800/年，且甘特/工时多为付费档）：docker compose 四容器（Rails app + sidekiq worker + PG 16 + Redis 7 cgroup 硬顶，3000 回环 + Caddy ACME 边缘）；3 告警（Kuma HTTP、db/files 卷 >80%、Healthchecks 死信 26h）+ 夜间 pg_dump -Fc + .env 密钥随 restic→R2（$0 egress）+ 月度 5433 恢复演练；5 坑（开放注册变免费多租户 SaaS、缺 sidekiq/Redis 任务静默堆积、丢 secret key 会话全废、:latest 升级卡 Rails 迁移、附件卷无上限增长）；边界：>50 席 / SSO-SCIM / SLA → SaaS。RAM-before-cores；dark gradient covers zh/en。"
---

# Asana/Monday 按席位收 $10-39/月、甘特图和工时还得升档？OpenProject 上 VPS，$0 边际成本自建项目管理

团队要一套项目管理工具，标准姿势是 **Asana / Monday / Smartsheet**，先算一笔账：

- **按席位收费**：Asana 基础档约 $10-11/席/月（年付），Monday 标准档约 $9-10/席/月、高级档 $12-19，Smartsheet Core 约 $19-25——10 人团队一年就是 $1200-4800，而且每加一个人就多一份钱；
- **关键功能锁在付费档**：甘特图（Timeline）、工时跟踪、自动化、报表——Asana 的 Timeline/工时要 Premium 档，Monday 的工时/自动化要高级档。要全套功能的 10 人团队，实际年支出落在 $1500-4800 区间；
- **数据在别家**：工作包、任务依赖、工时、预算、附件全在 SaaS 的库里，走人要导出 CSV/JSON，自动化接自家 Slack/n8n 还得再挂一层。

而项目管理引擎本身并不重：**OpenProject（AGPL 开源，2012 年至今）= 一个 Rails 应用 + PostgreSQL + Redis + 一个后台 worker**，在 2C4G VPS 上 idle 约 0.8-1.4GB。工作包、看板、甘特、Scrum、工时、成本预算、OKR 全在核心里，**全套功能 $0 边际成本**，数据落在你自己机器上。

> 诚实说在前面：OpenProject 的优势是**"全功能免费 + 数据主权"**，不是省运维——运维是你自己的。如果 5 人以下、任务只是简单 to-do，Asana/Monday 免费档或 Todoist 就够，别建这座楼。本文面向"**10-50 人团队 + 要甘特/工时/预算全套 + 项目数据不出内网**"的场景。

## 一、成本账：先算清楚再动手

场景：15 人产品/工程团队，按迭代管理（看板 + 甘特 + 工时），每月 200-400 个工作包流转，需要跨项目报表和成本跟踪。

| 方案 | 价格（约数，年付） | 15 人 / 年 | 甘特/工时 | 数据 |
|------|:---:|:---:|:---:|:---:|
| Asana Basic | ~$10-11/席/月 | **$1800-1980** | 需升 Premium | 在 Asana |
| Asana Premium（全功能） | ~$24-25/席/月 | **$4300-4500** | 含 | 在 Asana |
| Monday Standard | ~$9-10/席/月 | **$1620-1800** | 工时需升高级 | 在 Monday |
| Monday Premium（全功能） | ~$12-19/席/月 | **$2160-3420** | 含 | 在 Monday |
| Smartsheet Core | ~$19-25/席/月 | **$3420-4500** | 含 | 在 Smartsheet |
| **自托管 OpenProject（挂现有 VPS）** | **$0 边际** | **$0** | **全含** | **在你服务器上** |

结论：**年省 $1800-4500，且席位从此不封顶**（SaaS 加一个人多一份钱；OpenProject 加一个人 = 建一个账号，$0）。价格按 2026 年官网年付档取的，动手前对一遍现价。

## 二、资源预算：2C4G 甜点区

| 组件 | 镜像 | cgroup 硬顶 | idle 内存（量级） |
|------|:---:|:---:|:---:|
| App（Rails 应用） | `openproject/openproject:<tag>` | 1200m / 1.5cpu | ~400-700MB |
| Sidekiq worker（后台任务） | 同上 | 500m / 1.0cpu | ~200-400MB |
| PostgreSQL 16 | `postgres:16` | 300m / 0.8cpu | ~100-250MB |
| Redis 7（缓存 + 队列） | `redis:7` | 128m / 0.5cpu | ~10-30MB |
| 合计 | — | **~2.1G** | **~0.8-1.4GB** |

- **2C4G 舒服**，10-20 人并发够用；1C2G 能跑但跨项目报表、PDF/CSV 批量导出会顶到 swap——**先加内存再加核**；
- 与 n8n、文档套件共置同一台机器时，整机按 4C8G 规划；
- 版本注意：OpenProject 主版本迭代快（13/14/15…），**部署前锁定具体 tag 并读该版 changelog 与 `.env.example`**——环境变量名（数据库、Redis、secret key、关闭注册的开关）各版有出入，以锁定版本文档为准。别用裸 `:latest`。

## 三、30 分钟部署：docker compose + Caddy

### 3.1 密钥与环境变量

```bash
mkdir -p /opt/openproject && cd /opt/openproject
openssl rand -base64 32   # -> OPENPROJECT_SECRET_KEY（签会话/加密字段，当私钥管）
openssl rand -base64 16   # -> POSTGRES_PASSWORD
```

```bash
# /opt/openproject/.env
OPENPROJECT_DATABASE_ADAPTER=postgresql
OPENPROJECT_DATABASE_HOST=database
OPENPROJECT_DATABASE_NAME=openproject
OPENPROJECT_DATABASE_USER=openproject
OPENPROJECT_DATABASE_PASSWORD=***
OPENPROJECT_HOST_NAME=https://pm.example.com
OPENPROJECT_SECRET_KEY=<上面第一段随机串>
OPENPROJECT_DISABLE_REGISTRATION=true    # 名字随版本，以锁定版 .env.example 为准
OPENPROJECT_USE_REDIS=true
```

### 3.2 compose（四个容器，端口全回环）

```yaml
# /opt/openproject/docker-compose.yml
services:
  database:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_USER: ${OPENPROJECT_DATABASE_USER}
      POSTGRES_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      POSTGRES_DB: ${OPENPROJECT_DATABASE_NAME}
    volumes: [db:/var/lib/postgresql/data]
    deploy:
      resources:
        limits: { memory: 300m, cpus: "0.8" }

  redis:
    image: redis:7
    restart: always
    command: ["redis-server", "--maxmemory", "96mb", "--maxmemory-policy", "noeviction"]
    deploy:
      resources:
        limits: { memory: 128m, cpus: "0.5" }

  openproject:
    image: openproject/openproject:14   # 锁定 tag；官方另有内置 PG 的 docker-openproject 一体镜像，此处拆出 PG 便于备份
    restart: always
    depends_on: [database, redis]
    ports: ["127.0.0.1:3000:3000"]
    environment:
      OPENPROJECT_DATABASE_ADAPTER: ${OPENPROJECT_DATABASE_ADAPTER}
      OPENPROJECT_DATABASE_HOST: ${OPENPROJECT_DATABASE_HOST}
      OPENPROJECT_DATABASE_NAME: ${OPENPROJECT_DATABASE_NAME}
      OPENPROJECT_DATABASE_USER: ${OPENPROJECT_DATABASE_USER}
      OPENPROJECT_DATABASE_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      OPENPROJECT_HOST_NAME: ${OPENPROJECT_HOST_NAME}
      OPENPROJECT_SECRET_KEY: ${OPENPROJECT_SECRET_KEY}
      OPENPROJECT_DISABLE_REGISTRATION: "true"
      OPENPROJECT_USE_REDIS: "true"
    volumes: [files:/opt/openproject/files]
    deploy:
      resources:
        limits: { memory: 1200m, cpus: "1.5" }

  sidekiq:
    image: openproject/openproject:14   # 与 app 同一 tag，worker 跑通知/提醒/报表导出
    restart: always
    depends_on: [database, redis, openproject]
    command: ["bundle", "exec", "sidekiq"]   # 启动命令随版本，以锁定版本文档为准
    environment:
      OPENPROJECT_DATABASE_HOST: ${OPENPROJECT_DATABASE_HOST}
      OPENPROJECT_DATABASE_NAME: ${OPENPROJECT_DATABASE_NAME}
      OPENPROJECT_DATABASE_USER: ${OPENPROJECT_DATABASE_USER}
      OPENPROJECT_DATABASE_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      OPENPROJECT_SECRET_KEY: ${OPENPROJECT_SECRET_KEY}
      OPENPROJECT_USE_REDIS: "true"
    volumes: [files:/opt/openproject/files]
    deploy:
      resources:
        limits: { memory: 500m, cpus: "1.0" }

volumes:
  db:
  files:
```

> 附件与生成的报表落在 `files` 卷，**备份时必须带上**（见坑 5）。官方 compose 里可选的 Elasticsearch 容器只做大规模全文搜索用，默认不开。

### 3.3 Caddy 边缘 + 启动

```
# /etc/caddy/Caddyfile
pm.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd /opt/openproject
cp .env .env.bak   # 本地备份（后面还会进 restic）
docker compose up -d
docker compose logs -f openproject   # 看到 Rails 启动完成（首次含 DB schema 迁移）即就绪
```

浏览器开 `https://pm.example.com`：

1. **首次向导**：语言/时区/实例名 → 建第一个管理员账号；
2. 管理控制台确认**注册入口是关的**（与 `OPENPROJECT_DISABLE_REGISTRATION` 一致，双保险）；
3. 出站 SMTP（指向自家 Stalwart 或 Postmark/Resend），否则任务通知邮件发不出——**部署后第一件事建一个测试项目 + 指派任务验证全链路**；
4. SSO 二选一：新版内置 LDAP/SAML 直接配，或接 Authentik OIDC（走本站 SSO 网关那篇的接入流程）；
5. 建项目模板（Scrum 看板 / 甘特+工时 / 预算跟踪各一套），后续项目套模板。

## 四、监控与告警（3 条）

1. **Kuma 探活**：`https://pm.example.com/`，期望 200/302，down 1 分钟 = critical（团队工具，挂一天 = 全站停摆半天）；
2. **磁盘**：`/opt/openproject`（db 卷 + files 卷）>80% = critical——附件是只增不减的，写满时导出/写入一起废；
3. **Healthchecks 死信开关**：夜间备份任务成功后 ping，`grace` 26h。

## 五、备份：pg_dump + .env 密钥 + files 卷一起进 restic→R2

**可再生的没有，不可再生的是三样：Postgres 里的工作包/工时/预算 + `.env` 里的 secret key + files 卷的附件。三者必须一起备。**

```bash
# 每晚 03:00（cron），成功即 ping Healthchecks
cd /opt/openproject
mkdir -p backups
docker compose exec -T database pg_dump -Fc openproject > backups/openproject-$(date +%F).dump
/usr/local/bin/restic -r r2:bucket/openproject backup /opt/openproject   # 覆盖 .env（secret key）+ files 卷
```

- 保留策略：restic 保留 7 个日生成 + 4 个周生成；15 人团队一年 DB 增量通常 <1GB，files 卷看附件习惯（截图/文档多则 5-20GB/年），R2 **$0 egress**；
- **月度恢复演练**：scratch 容器起 `postgres:16`，`pg_restore` 到 5433，抽验一条工时记录 + 确认备份的 `OPENPROJECT_SECRET_KEY` 与库里数据匹配——只恢复 dump 不恢复 key，会话和加密字段全废（见坑 3）。

## 六、5 个坑

1. **实例开放注册 = 免费多租户 SaaS**：OpenProject 天生多租户，公网 443 + 注册敞开时，谁都能在你机器上建账号开项目，你的 SMTP 还可能被拿去发垃圾邮件。对策：`OPENPROJECT_DISABLE_REGISTRATION=true` + 管理台关闭注册 + 团队接入走 Authentik OIDC/LDAP 或 Tailscale 白名单。
2. **缺 sidekiq 或 Redis = 任务静默堆积**：通知、到期提醒、报表 PDF/CSV 导出、批量操作全是后台任务；worker 缺了不崩，只是**越用越慢**——导出卡几分钟、通知迟到半天，Kuma 探活还全是绿的。对策：compose 永远四容器齐全，cron 查 sidekiq 队列长度，超阈值告警。
3. **丢 `OPENPROJECT_SECRET_KEY` = 会话失效、加密字段变死数据**：key 用来签会话和加密字段（和 Cal.com 那条 `CALENDSO_ENCRYPTION_KEY` 一个性质）。对策：`.env` 与 pg_dump 同路径 restic 加密备份，恢复演练必须包含"带 key 起库"这一步。
4. **裸 `:latest` 升级 = Rails 迁移半路卡死**：OpenProject 的 DB schema 迁移在应用启动时执行，版本漂移一次就可能把迁移卡在启动循环里，且**迁移跑一半回不去**。对策：锁定 tag；升级前 `pg_dump` 全备 + 读 changelog 看破坏性变更 + 保留上一版镜像 7 天。
5. **附件 + 生成报表让 files 卷无上限增长**：uploads 与 PDF/CSV 导出都进 files 卷，只增不减 → 磁盘写满 → 写入、导出、甚至应用本身一起废。对策：df 告警 >80% + restic 备份含 files 卷 + 给生成类产物定保留策略（旧报表定期清）。

## 七、边界：什么时候该回 Asana/Monday / 云托管

- **>50 活跃席位、要 SSO-SCIM / 99.9 SLA / 审计合规** → Asana/Monday SaaS 或托管实例，本文是单节点；
- **与 n8n + 文档全家桶共置 1C2G** → 升 4C8G，别挤（Rails app + sidekiq + PG 是内存大户，加内存收益 > 加核）；
- **纯个人 / <5 人简单任务** → Todoist、Trello 免费档足够，自托管的动机是"全功能免费 + 数据不出内网 + 接自家自动化"，缺两样以上就不划算；
- **要财务/库存/供应链（ERP 级）** → Odoo / ERPNext，OpenProject 是 PMO/敏捷管理，不是 ERP；
- 反向甜点区：**10-50 人团队、要甘特/工时/预算全套、项目数据要留在内网** → 2C4G + 本文架构，年省 $1800-4500，席位不封顶。

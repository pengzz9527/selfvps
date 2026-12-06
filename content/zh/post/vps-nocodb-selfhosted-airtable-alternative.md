---
title: "Airtable $16-24/用户/月？NocoDB 自托管 1C2G，$0 替代 SaaS 多维表格"
date: 2026-12-06
slug: vps-nocodb-selfhosted-airtable-alternative
tags: ["VPS", "NocoDB", "Airtable", "多维表格", "自托管", "云省钱", "API", "DevOps"]
draft: false
image: /images/posts/vps-nocodb-selfhosted-airtable-alternative/featured.png
description: "NocoDB（单容器 Node.js，SQLite 单文件 ~200MB 空闲 / 512MB-1GB 活跃；Postgres 模式）在 1C2G VPS 上以 $0 边际成本替代 Airtable（$16-24/用户/月，10 人 $160-240/月）、Notion Business（$20-24/用户/月），把多维表格 + 自动 REST API + Webhooks 全放自己服务器，10 人团队年省 $1900-2900。15 分钟部署：单容器 SQLite（--memory=900m/--cpus=1.5 硬顶，8080 只绑回环 + Caddy ACME 公网入口）或 Postgres 后端 compose；关 signup + 2FA；每个 Base 自动生成 REST API + 行级 Webhooks 接 n8n/Gitea；CSV/Excel/Airtable/Notion 一键导入；3 条告警（Kuma /、data 目录 >80%、Healthchecks 备份死信）+ 每晚 restic→R2（$0 egress，整 data volume 含 uploads）；5 个坑（裸跑 8080 泄全量数据+密钥、SQLite vs Postgres 单写者、v0.301+ Fair Code 许可非 OSI、导入类型漂移、附件在 DB 外）；边界：>50 重度用户/SLA/SSO·SCIM → 托管或 Apache 许可 Teable。"
---

# Airtable $16-24/用户/月？NocoDB 自托管 1C2G，$0 替代 SaaS 多维表格

团队一规模化就撞到一个很现实的痛点：**每个项目一套 Airtable / 每张表一个 SaaS 数据库**——排期表、客户表、内容日历、工单、KPI 看板散落各处。Airtable 按席位收费：Pro $16-24/用户/月、Team $20-45/用户/月（10 人就是 **$160-450/月**），低档还有记录数上限；Notion Business $20-24/用户/月。更扎心的是**数据全躺在别人家**：导出要导、删数据要申请、留存策略别人定。

多维表格恰恰是自托管 ROI 很高的场景：**一个 Node.js 容器 + 一个 SQLite 文件（或一套 Postgres），空闲 ~200MB、活跃 512MB-1GB，1C2G 就够跑，$0 边际成本**。NocoDB 一键把 CSV/Excel/Airtable/Notion 导入成多维表格，每个 Base 自动生成 REST API + 行级 Webhooks，个人 5-30 张表、小团队 1-10 人完全够用。

## 一、成本账：先算清楚再动手

场景：小团队 / 个人开发者，1-10 用户，若干张多维表格（排期 / CRM / 内容 / 工单 / KPI），数据不出自己服务器。

| 方案 | 单价（约数） | 10 用户/月 | 备注 |
|------|:---:|:---:|------|
| Airtable Pro | $16-24/用户/月 | $160-240 | 低档有记录数上限 |
| Airtable Team | $20-45/用户/月 | $200-450 | 高上限、协作 |
| Notion Business | $20-24/用户/月 | $200-240 | 页面 + 数据库，按席位 |
| **自托管 NocoDB（挂在现有 VPS）** | **$0** | **$0** | 单容器 ~200MB 空闲 |
| **自托管（独享 2C4G Hetzner 档）** | $5-9/月 | **$5-9** | Postgres 后端，替代上面全部 |

**10 人团队年省 $1900-2900**（以 Airtable Pro 计），且记录 / 关联 / 附件全在自己服务器（导出、删除、留存自己定）。注意：托管 SaaS 数据库真正的价值是 **免运维 + 高记录上限 + 跨端同步**——如果"数据库挂 30 分钟没人排期"对你不致命，自托管是理性选择。

## 二、NocoDB 是什么：一个容器跑完整套多维表格 + API

**NocoDB** 是开源的 "Airtable / Notion 数据库" 平替。许可提醒：**v0.301 起（2026-01）改为 Fair Code / Sustainable Use License（非 OSI 开源），v0.300 及更早是 AGPL-3.0**（详见坑 3）。

- **栈很小**：单个 Node.js 容器。SQLite 单文件模式空闲 **~200MB**、活跃 **512MB-1GB**；Postgres 后端再加 ~100MB。1C2G 单容器够用，2C4G 并发团队舒服。
- **数据模型**：Base（≈ 一个库）→ Table（≈ Sheet，多行多字段，字段类型：文本 / 数字 / 日期 / 多选 / 关联 / 文件等）→ Row / Field。
- **视图全家桶**：同一份数据切 Grid / Kanban / Gallery / Form / Calendar / Gantt 多视图。
- **自动 REST API**：每个 Base 自动生成 CRUD API，直接 `curl` 或接 n8n / Gitea / 自家服务。
- **Webhooks**：行 create / update 触发，驱动下游自动化。
- **权限**：workspace / user / group + RLS（行级）+ 字段级；支持 2FA。
- **导入**：CSV / Excel / Airtable / Notion 一键导入。

一句话：**多维表格 + 自动 API + Webhooks，一个 1C2G 容器 $0 替代 $160-240/月的 Airtable Pro**。

## 三、部署：单容器 SQLite（1C2G）或 Postgres 后端（2C4G）

### 3.1 单容器 + SQLite（最简单，$0 边际，1C2G）

```bash
# 0) 目录与密钥
mkdir -p /opt/nocodb
export NC_AUTH_JWT_SECRET=*** rand -base64 32)   # 写进 /opt/nocodb/.env
# 不设 NC_DB 时默认 SQLite；数据（db + uploads）都在 /usr/app/data
```

```bash
docker run -d --name nocodb \
  --restart unless-stopped \
  -e NC_AUTH_JWT_SECRET="$NC_AUTH_JWT_SECRET" \
  -e NC_PUBLIC_URL="https://db.example.com" \
  -e NC_DISABLE_TELE="true" \
  -e NC_DISABLE_ERR_REPORTS="true" \
  -p 127.0.0.1:8080:8080 \
  -v /opt/nocodb/data:/usr/app/data \
  --memory=900m --cpus=1.5 \
  nocodb/nocodb          # 生产请 pin 明确 tag，如 0.301.5
```

```bash
# 首次通过 127.0.0.1:8080（Tailscale / SSH 隧道）打开：
# 建超级管理员 + 关闭自助注册（signup），8080 永远不直接暴露公网
```

### 3.2 Postgres 后端（并发团队 / 大表，2C4G）

`/opt/nocodb/docker-compose.yml`（8080 只绑回环，cgroup 硬顶防 OOM 拖垮邻居）：

```yaml
services:
  pg:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_DB: nocodb
      POSTGRES_USER: nocodb
      POSTGRES_PASSWORD: ${NC_PG_PASSWORD}
    volumes: ["/opt/nocodb/pg:/var/lib/postgresql/data"]
    deploy: {resources: {limits: {memory: 300M, cpus: "0.8"}}}

  nocodb:
    image: nocodb/nocodb            # 生产请 pin 明确 tag
    restart: unless-stopped
    depends_on: [pg]
    environment:
      NC_DB: "pg://pg:5432?u=nocodb&p=${NC_PG_PASSWORD}&d=nocodb"
      NC_AUTH_JWT_SECRET: ${NC_AUTH_JWT_SECRET}
      NC_PUBLIC_URL: "https://db.example.com"
      NC_DISABLE_TELE: "true"
      NC_DISABLE_ERR_REPORTS: "true"
    ports: ["127.0.0.1:8080:8080"]
    volumes: ["/opt/nocodb/data:/usr/app/data"]   # 应用数据 + 附件
    deploy: {resources: {limits: {memory: 1G, cpus: "1.5"}}}
```

```bash
cd /opt/nocodb && docker compose up -d
```

公网入口走 Caddy（ACME 自动签证书；Caddy 会转发 `X-Forwarded-Proto`/`Host`，NocoDB 靠它拼正确的 https 回调 URL——所以 `NC_PUBLIC_URL` 必须填公网 https 地址）：

```
# /etc/caddy/Caddyfile
db.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8080
}
```

小团队再套一层：Caddy 对根路径加 Basic Auth，或管理员入口只走 Tailscale / SSH 隧道，8080 永远不裸奔。

## 四、接入下游：自动 REST API + Webhooks + 导入

- **REST API**：每个 Base 自动生成。读一行示例：`GET /api/v1/db/data/nq/table/<TABLE_ID>`（带 token / Basic Auth），直接 `curl`、接 n8n / Gitea / 自家服务，无需手写 CRUD。
- **Webhooks**：对某 Base / 某列配 "行新增 / 更新" 触发，推给 n8n、Gitea、自家服务做自动化（排期表改状态 → 自动建 issue）。
- **导入**：CSV / Excel / Airtable / Notion 一键导入成 Table（导入后抽样核对，见坑 4）。
- **权限**：workspace / user / group + RLS（"每个成员只看自己那行"）+ 字段级隐藏；全员开 2FA。

## 五、监控与告警（3 条就够）

1. **Kuma HTTP 探活**：`https://db.example.com/`（回环 `http://127.0.0.1:8080`），down 2 分钟 = critical。
2. **磁盘水位**（cron 每 10 分钟查 `/opt/nocodb/data`，含 DB + uploads）：

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/nocodb/data | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/5/ping" \
  --data "status=down&message=nocodb data 目录 ${USE}% > 80%（DB 或 uploads 膨胀，见坑 5）"
```

3. **Healthchecks 死信开关**：每晚备份成功后 ping 一次，`grace` 26h。

**备份**（restic → Cloudflare R2，$0 egress）：
- SQLite 模式：restic 打整个 `/opt/nocodb/data` 卷（主库 + `uploads/` 附件，**别只备 db 文件**）。
- Postgres 模式：`pg_dump nocodb` + restic `uploads/`。
保留 7 代；每月在 scratch 实例（改端口 / 换 volume）做一次恢复演练。**附件在 DB 外**（坑 5），务必整卷备。

## 六、5 个坑

1. **裸跑 8080 = 全量数据 + API 密钥泄露**：NocoDB 默认 `0.0.0.0:8080`，一暴露公网且没关 signup，所有人能注册、读全表、拿到 API 密钥（同 NATS 8222 / Authentik 9000 那条线）。对策：只绑回环 + Caddy/Tailscale 入口 + 关 signup + 2FA。
2. **SQLite vs Postgres 后端选错**：单容器默认 SQLite，**单写者**，<5 并发 / 小表没问题；并发团队、大表、频繁 import 会锁表变慢 → 上 `NC_DB=pg://`。后期从 SQLite 迁 Postgres 走社区迁移指南，动手前 `restic` 备份。
3. **许可证变了（v0.301+，2026-01 起 Fair Code / Sustainable Use License，非 OSI 开源）**：内部自用（任意公司规模）**免费**；把 NocoDB 当托管 / 多租户服务对外提供需**商业授权**。想要硬开源可 pin `0.300` 及更早（AGPL-3.0）——但别指望它长期停在开源许可。
4. **导入类型漂移**：CSV / Airtable / Notion 导入后，部分日期 / 数字字段变**字符串**、"关联 / 多选" 字段不一定映射上。对策：导入后抽样核对字段类型与取值，再建视图 / API。
5. **附件存在 DB 外 + 单节点 SPOF**：`uploads/` 是独立目录，只备 SQLite / Postgres 会丢附件；且单容器无内置 HA。对策：整 `/opt/nocodb/data` 卷一起 restic→R2；真要 HA 上第二节点 + Postgres 主从（见边界）。

## 七、边界：什么时候该上托管 / 换许可

- **>50 重度用户、要 99.9% SLA / 多地域 / SSO·SCIM / 合规审计** → 回到 Airtable Team/Enterprise（你刚逃掉的那个 SaaS，这时才值），或 NocoDB Cloud 托管；想保持自托管但用**更宽松的 Apache 许可**就换 **Teable**。
- **深度多租户 / 对外提供数据服务** → Fair Code 许可要求商业授权，评估后再上；或直接上托管。
- 反向边界：个人 5-30 张表、1-5 人 → **1C2G 单容器 SQLite 就是天花板**，不用上 Postgres；想加容量**先加内存**（瓶颈是 NocoDB app + Postgres 的 I/O，加核没用）。

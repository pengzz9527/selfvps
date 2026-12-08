---
title: "Confluence 按席位收 $5-18/月、数据还锁在别家？Docmost 上 VPS，$0 边际成本自建团队知识库"
date: 2026-12-08
slug: vps-docmost-selfhosted-confluence-notion-alternative
tags: ["VPS", "Docmost", "Confluence", "Notion", "知识库", "自托管", "云省钱", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-docmost-selfhosted-confluence-notion-alternative/featured.png
description: "AGPL-3.0 核心的团队知识库 Docmost（NestJS + PostgreSQL + Redis 三容器）在 2C4G VPS 上 $0 边际成本替代 Confluence Standard/Premium（约 $5-11/席/月，10 人 $600-1320/年）与 Notion Business（约 $18/席/月，10 人 $2160/年），实时协作编辑、空间/群组、页历史、评论、Draw.io/Excalidraw/Mermaid 全在自己机器上；30 分钟部署：docker compose 三容器（app 1G / PG 300M / Redis 128M cgroup 硬顶，Redis 必须 appendonly yes + maxmemory-policy noeviction，3000 回环 + Caddy ACME 边缘）；开放核心边界：SSO(SAML/OIDC/LDAP)、2FA、页级权限、API、Bases/模板/AI 在 ee/ 目录走企业许可，过期 key 自动回落 OSS 功能内容不丢，社区有 MIT 的 docmost-sso OIDC 过渡方案；3 告警（Kuma HTTP、/opt/docmost 盘 >80%、Healthchecks 死信 26h）+ 夜间 restic 备 DB+附件卷→R2（$0 出口）+ 月度 5433 恢复演练；5 坑（license 范围误判、3000 裸奔泄漏整库、DATABASE_URL 密码 URL 转义、Redis 配错丢协作状态、备份漏附件卷图片全 404）；版本注：pre-1.0（v0.98.0）钉 tag 留前版 7 天；边界：要 SSO-SCIM/审计/SLA → 买 Business key 或回 Atlassian Cloud。"
---

# Confluence 按席位收 $5-18/月、数据还锁在别家？Docmost 上 VPS，$0 边际成本自建团队知识库

团队的知识库、会议纪要、SOP、产品设计文档，标准姿势是 **Confluence / Notion**：

- **Confluence**：Standard 约 $5/席/月（年付、最少 10 席），Premium 约 $11/席/月——10 人团队 $600-1320/年，而且只有 Atlassian 账号生态内才能顺畅协作；
- **Notion Business**：约 $18/席/月——10 人 $2160/年；免费版 500 blocks/页封顶、2 人实时协作，团队一认真用就撞墙；
- **数据在别家**：你的 SOP、架构决策、客户流程说明全在别人的库里，导出是 CSV/Markdown 一条路，批量迁移要逐页点。

而一个团队知识库引擎并不重：**Docmost（AGPL-3.0 核心 + 企业版 ee/ 目录的开放核心模式）= 一个 NestJS/Node 应用 + PostgreSQL + Redis**，实测 idle 约 285MB 内存，1C2G 就能跑，2C4G 很宽裕。整包 $0 边际成本，席位不限，**实时协作编辑（带光标）、空间/群组、页历史、评论、附件、Draw.io/Excalidraw/Mermaid 图表**全在自己机器上。

> 诚实说在前面：Docmost 是**开放核心**——SSO（SAML/OIDC/LDAP）、2FA、页级权限、REST API、Bases（表格/看板/日历/时间线）、模板、AI、Confluence/DOCX/PDF 导入都锁在付费 Business 版里。如果你团队现在就是 Google/AD 登录、不想买 key，本文给了一条社区 OIDC 过渡方案；如果这些是硬需求，先算 Business key 的座位起购价再决定。本文面向"**10 人左右团队 + 内部协作 + 内容资产不出内网 + 不需要 SSO/SLA**"的场景。

## 一、成本账：先算清楚再动手

场景：10 人团队，内部知识库 500-2000 页（SOP/架构/客户流程），每天多人协作编辑，需要页历史 + 评论 + 附件。

| 方案 | 价格（约数） | 10 人团队 / 年 | 实时协作 | 数据 |
|------|:---:|:---:|:---:|:---:|
| Notion Free | $0 | $0 | 仅 2 人、500 blocks/页封顶 | 在 Notion |
| Confluence Standard | ~$5/席/月（年付） | **$600** | 有 | 在 Atlassian |
| Confluence Premium | ~$11/席/月 | **$1320** | 有 | 在 Atlassian |
| Notion Business | ~$18/席/月 | **$2160** | 有 | 在 Notion |
| **Docmost OSS（你的 VPS）** | **$0** | **$0** | 有（无限席位） | **你自己的服务器** |

结论：**每年省 $600-2160，且内容资产（你的 SOP、客户流程）100% 在自己手里**。知识库这类东西，数据主权比大多数 SaaS 都值钱——它锁住的不只是访问，是导出能力。

## 二、部署：30 分钟三容器 + Caddy 边缘

2C4G VPS（1C2G 也够，idle ~285MB，附件多/并发多再上 4G）。目录 `/opt/docmost`。

```bash
mkdir -p /opt/docmost && cd /opt/docmost
# 生成密钥：APP_SECRET ≥32 字符；DB 密码用 hex，免去 DATABASE_URL 里 URL 转义
openssl rand -hex 16 > app_secret.txt
openssl rand -hex 16 > db_pass.txt
chmod 600 app_secret.txt db_pass.txt
```

`docker-compose.yml`（版本钉死，pre-1.0 别信 :latest）：

```yaml
services:
  docmost:
    image: docmost/docmost:0.98.0          # 2026-11 前后版本，钉死
    restart: unless-stopped
    environment:
      APP_URL: "https://docs.example.com"
      APP_SECRET: ${APP_SECRET}
      DATABASE_URL: "postgresql://docmost:${DB_PASS}@db:5432/docmost"
      REDIS_URL: "redis://redis:6379"
    volumes:
      - storage:/app/data/storage
    mem_limit: 1g
    cpus: "1.5"
    ports:
      - "127.0.0.1:3000:3000"              # 只回环，公网走 Caddy

  db:
    image: postgres:18
    restart: unless-stopped
    environment:
      POSTGRES_DB: docmost
      POSTGRES_USER: docmost
      POSTGRES_PASSWORD: ${DB_PASS}
    volumes:
      - pgdata:/var/lib/postgresql/data
    mem_limit: 300m
    cpus: "0.8"

  redis:
    image: redis:8
    # 官方 compose 的关键两行，别删：
    command: ["redis-server", "--appendonly", "yes", "--maxmemory-policy", "noeviction"]
    restart: unless-stopped
    volumes:
      - redis_data:/data
    mem_limit: 128m
    cpus: "0.3"

volumes:
  storage:
  pgdata:
  redis_data:
```

```bash
cat > .env <<EOF
APP_SECRET=$(cat app_secret.txt)
DB_PASS=$(cat db_pass.txt)
EOF
chmod 600 .env
docker compose up -d
```

Caddy 做 ACME 公共边缘（`/etc/caddy/Caddyfile`）：

```
docs.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

三个容器全回环，公网只露 443。总内存占用实测：app ~285MB + PG ~200MB + Redis ~20MB ≈ **500-700MB**，2C4G 富余很大，还能同机塞别的。

## 三、SSO 边界与替代路线

开放核心的 paywall 位置（v0.98.0 实测）：

| 功能 | OSS（AGPL-3.0） | Business/Enterprise |
|------|:---:|:---:|
| 空间/页/实时协作/历史/评论/附件/图表 | ✅ | ✅ |
| 登录（邮箱+密码） | ✅ | ✅ |
| SSO：SAML / OIDC / LDAP | ❌ | ✅ |
| 2FA / 页级权限 / API key / REST API | ❌ | ✅ |
| Bases（表格/看板/日历/时间线）、模板 | ❌ | ✅ |
| AI / MCP、Confluence/DOCX/PDF 导入、附件全文检索 | ❌ | ✅ |
| 审计日志、SIEM、SCIM、阅读确认 | ❌ | Enterprise |

三条路：

1. **不登录 SSO**：内部小团队直接用内置邮箱+密码登录，够用就别花钱；
2. **社区 OIDC 过渡**：MIT 许可的 [docmost-sso](https://github.com/postmaxin/docmost-sso)——独立小服务，只通过 PostgreSQL 和 `authToken` cookie 与 Docmost 交互，接你已有的 OIDC 身份源（Google Workspace / Authentik 均实测），用户"无 Docmost 密码"直达；注意它是第三方 shim，生产用前读一遍源码；
3. **买 Business key**：需要 SAML/LDAP/审计/SLA 就走正门；key 过期后工作区**自动回落 OSS 功能，账号和内容不丢**（官方文档承诺），这意味着你可以先 trial 跑通再决定。

## 四、备份与恢复：DB + 附件卷，一起走

Docmost 的数据分两块：**PostgreSQL 里的页/空间/用户/评论 + `storage` 卷里的附件文件**。只备 DB 不备附件 = 恢复后所有图片 404。

```bash
# 夜间备份：pg_dump + storage 卷 → restic → R2（$0 出口流量）
cat > /opt/docmost/backup.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd /opt/docmost
docker compose exec -T db pg_dump -Fc docmost > /tmp/docmost.dump
docker run --rm -v docmost_storage:/data -v /tmp/backups:/backups \
  -e REPOSITORY=r2:bucket -e RESTIC_PASSWORD="$RESTIC_PW" \
  restic/restic:0.18 restic backup /data /tmp/backups/docmost.dump
EOF
chmod +x /opt/docmost/backup.sh
# 挂到 cron 0 2 * * *；附件多可改指 S3 兼容存储（Minio/R2 直存），备份自然跟着走
```

每月 1 号恢复演练：起一个 5433 端口的临时 PG + 临时 Docmost 容器，`restic restore` + `pg_restore` + 挂载恢复的 storage 卷，打开一个页确认图片/附件可访问。

> 官方备份指南的做法是**停 app 容器、保持 PG 运行**再拷附件，避免拷到写了一半的文件；Redis 不用备（它只存队列/缓存/实时同步状态，不是数据源），恢复前确认 Redis AOF 开着即可。

## 五、告警：三条线

1. **Uptime Kuma**：HTTP 检查 `https://docs.example.com/`，critical（5 分钟 2 连败）；
2. **磁盘**：`/opt/docmost` 的 PG 卷 + storage 卷合计 >80% 告警（附件只增不减，这条会先触发）；
3. **Healthchecks 死信**：备份 pipeline 每 24h ping，26h 没 ping 才告警（留 2h 容错）。

## 六、五个坑

1. **License 范围误判**：想"内部免费用企业功能"是不行的——SSO/2FA/API/Bases 在 `apps/server/src/ee`、`apps/client/src/ee`、`packages/ee` 三个目录走 Docmost Enterprise 许可，需要座位数匹配的 key；内部自用 AGPL 核心功能无限制，但若把 Docmost 作为**对外商业服务**运营，AGPL 网络条款 + 企业功能两条线都要过一遍法务。
2. **3000 端口裸奔**：知识库公开暴露 = 整库泄漏（Confluence 公网暴露导致数据外流的事故不止一例）。`127.0.0.1:3000` + Caddy 是底线；需要"公开分享单页"用官方内置 public sharing，不是开端口。
3. **DATABASE_URL 里的密码转义**：DB 密码含 `@`/`:`/`/` 会直接解析失败或连错库。用 `openssl rand -hex` 生成 hex 密码一劳永逸；`.env` 权限 600，APP_SECRET 至少 32 字符（占位符没改 app 直接起不来）。
4. **Redis 配错 = 协作状态和队列静默丢失**：官方 compose 的 `redis-server --appendonly yes --maxmemory-policy noeviction` 两行必须原样保留；换成默认配置（AOF 关 + allkeys-lru），重启丢队列任务、内存满时丢实时同步键，页面编辑静默坏掉且无报错。
5. **备份漏附件卷**：只 `pg_dump` 不备 `/app/data/storage`（或指向的 S3 bucket），恢复后页里每个图片/附件全 404，且页历史里的引用也全废。restic 把 dump 和卷一起走，或附件直接放 R2/Minio（$0 出口）。

另外一句：**pre-1.0 版本钉死 tag**（0.98.0），`docker compose pull` 前留前版镜像 7 天——0.x 阶段的升级不保证迁移平滑。

## 七、边界：什么时候别自建

- 团队 **>30 人**、需要 SAML/LDAP 统一登录、审计日志、SLA → 直接 Business key（自托管+付费 key）或回 Atlassian Cloud，别跟 open-core 的 paywall 死磕；
- 纯内容协作、**不碰代码/不碰内网系统**、人少（≤5）→ Notion Free 或 BookStack（MIT，免费自带 LDAP/SAML/OIDC）更省事；
- 有强迁移需求（从 Confluence 导入几千页）→ Confluence 导入器在 Business 版里，OSS 版没有，先导出 Markdown 手动灌或买 key 导入；
- 内存规划：**内存先于核数**——附件大文件上传 + 多人实时编辑时 app 容器吃内存，2C4G 是舒适区，1C2G 是下限。

## 小结

Docmost 把"团队知识库"这件事的最小可运行形态压到了 **一个 Node 容器 + PG + Redis**，$0 边际成本换掉 Confluence/Notion 的席位账单（10 人 $600-2160/年），把 SOP/客户流程这类**内容资产的数据主权**拿回自己机器。代价是认清新边界：SSO/2FA/API/Bases 是付费线，附件卷和 DB 要一起备，pre-1.0 钉版本。三条部署、三条告警、一个夜间 restic→R2，周末一下午的事。

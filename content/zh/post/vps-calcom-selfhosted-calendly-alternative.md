---
title: "Calendly 按席位收 $12-20/月、自动化还得另买 Zapier？Cal.com（Cal.diy）上 VPS，$0 边际成本自建日程预约"
date: 2026-12-07
slug: vps-calcom-selfhosted-calendly-alternative
tags: ["VPS", "Cal.com", "Cal.diy", "Calendly", "日程预约", "自托管", "云省钱", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-calcom-selfhosted-calendly-alternative/featured.png
description: "Next.js + PostgreSQL + Redis 的日程预约引擎 Cal.com（2026 起 OSS 树改名 Cal.diy，MIT 许可）在 2C4G VPS 上 $0 边际成本替代 Calendly Professional/Team（约 $12-20/席/月，10 人团队 $1440-2400/年）：docker compose 三容器（web 1.2G / PG 300M / Redis 128M cgroup 硬顶，3000 回环 + Caddy ACME 边缘）；Google/M365 OAuth + CalDAV + iCal + 每事件 webhook 接 n8n 替代 Zapier；CALENDSO_ENCRYPTION_KEY 绑定日历连接凭证，丢 key = 所有日历失联，须随 .env 一并 restic→R2；3 告警（Kuma HTTP、db 卷 >80%、Healthchecks 死信 26h）+ 夜间 pg_dump -Fc + 周 restic + 月度 5433 恢复演练；5 坑（开放注册变免费多租户 SaaS、加密 key 丢失、NEXT_PUBLIC_WEBAPP_URL 构建时烘焙、旧教程缺 Redis 任务队列坏、:latest 升级炸 Prisma 迁移）；边界：>50 席 / SSO-SCIM / SLA / HIPAA → 云托管。"
---

# Calendly 按席位收 $12-20/月、自动化还得另买 Zapier？Cal.com（Cal.diy）上 VPS，$0 边际成本自建日程预约

团队要一个"外部客户/用户来约你"的日程系统，标准姿势是 **Calendly**：

- **按席位收费**：Professional 约 $12-15/席/月（年付），Team 档约 $16-20/席/月——10 个人就是 $1440-2400/年，而且只买席位，自动化另算；
- **自动化二次收费**：Calendly 和 Slack/CRM/邮件之间的流转，官方集成有限，多数场景要再挂 Zapier（约 $23/月起）；
- **数据在别家**：客户名、邮箱、会议记录存在 Calendly 的库里，你要拿回来只有导出 CSV 一条路。

而日程预约引擎本身并不重：**Cal.com（2026 起 OSS 树改名为 Cal.diy，MIT 许可）= 一个 Next.js 应用 + PostgreSQL + Redis**，在 2C4G VPS 上 idle 不到 1GB 内存。整包 $0 边际成本，席位不限，客户数据落在你自己机器上。

> 诚实说在前面：Cal.com 的核心卖点是**团队席位费 + 按席位的 SaaS 账单**，不是功能阉割。如果你只是个人、一年约 20 次会，Google/M365 日历共享就够了，别建这座楼。本文面向"**10 人左右团队 + 要 webhook 自动化 + 客户数据不出内网**"的场景。

## 一、成本账：先算清楚再动手

场景：10 人团队，对外销售/咨询/支持预约，每月产生 200-500 场会议，需要日历同步（Google Workspace 或 M365）+ 会后自动通知 Slack/CRM。

| 方案 | 价格（约数） | 10 人团队 / 年 | 自动化 | 数据 |
|------|:---:|:---:|:---:|:---:|
| Calendly Free | $0 | $0 | 无（仅基础日历同步） | 在 Calendly |
| Calendly Professional | ~$12-15/席/月（年付） | **$1440-1800** | 官方集成有限 | 在 Calendly |
| Calendly Team | ~$16-20/席/月（年付） | **$1920-2400** | 官方集成 + API | 在 Calendly |
| Calendly + Zapier | 上 + ~$23/月 | 再 +$276 | 付费自动化 | 分散两处 |
| **自托管 Cal.com（挂现有 VPS）** | **$0 边际** | **$0** | **webhook 直连 n8n，$0** | **在你服务器上** |

结论：**年省 $1500-2700，且席位从此不封顶**（Calendly 加一个人就加一份钱；Cal.com 加一个人 = 注册一个账号，$0）。SMTP 通知用自家 Stalwart/Postmark 则再省 $0-4/月。价格按 2026 官网年付档取的，动手前对一遍现价。

## 二、资源预算：2C4G 甜点区

| 组件 | 镜像 | cgroup 硬顶 | idle 内存（量级） |
|------|:---:|:---:|:---:|
| Web（Next.js 应用 + 内置 job worker） | `calcom/cal.com:<tag>` | 1200m / 1.5cpu | ~500-800MB |
| PostgreSQL 16 | `postgres:16` | 300m / 0.8cpu | ~80-150MB |
| Redis 7（队列 + 缓存 + 限流） | `redis:7` | 128m / 0.5cpu | ~10-30MB |
| 合计 | — | **~1.6G** | **~0.6-1GB** |

- **2C4G 舒服**，1C2G 能跑但并发预约高峰期（多人同时刷日历查忙闲）会顶到 swap，能升级就升内存（先加内存再加核）；
- 与 n8n、CRM 等共置同一台机器时，整机按 4C8G 规划；
- 版本注意：2026 年项目把 OSS 树改名为 **Cal.diy**（`calcom/cal.diy`，MIT，企业代码剥离；旧 `calcom/cal.com` 仓库与文档重定向到 cal.diy，`calcom/docker` 归档）。**部署前锁定具体 tag 并核对那个版本的许可证**（历史上核心为 AGPL-3.0，新树为 MIT），别用裸 `:latest`。

## 三、30 分钟部署：docker compose + Caddy

### 3.1 环境变量

```bash
mkdir -p /opt/calcom && cd /opt/calcom
openssl rand -base64 32   # -> NEXTAUTH_SECRET
openssl rand -base64 32   # -> CALENDSO_ENCRYPTION_KEY（日历连接凭证的加密密钥，当私钥管）
```

```bash
# /opt/calcom/.env
POSTGRES_USER=calcom
POSTGRES_PASSWORD=***
POSTGRES_DB=calcom
NEXTAUTH_SECRET=<上面第一段随机串>
CALENDSO_ENCRYPTION_KEY=<上面第二段随机串>
NEXTAUTH_URL=https://booking.example.com
NEXT_PUBLIC_WEBAPP_URL=https://booking.example.com
DATABASE_URL=postgresql://calcom:<POSTGRES_PASSWORD>@database:5432/calcom
DATABASE_DIRECT_URL=postgresql://calcom:<POSTGRES_PASSWORD>@database:5432/calcom
```

### 3.2 compose（三个容器，端口全回环）

```yaml
# /opt/calcom/docker-compose.yml
services:
  database:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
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

  calcom:
    image: calcom/cal.com:v6.2.0   # 锁定 tag；改名 cal.diy 后核对现行 tag 与许可证
    restart: always
    depends_on: [database, redis]
    ports: ["127.0.0.1:3000:3000"]
    environment:
      DATABASE_URL: ${DATABASE_URL}
      DATABASE_DIRECT_URL: ${DATABASE_DIRECT_URL}
      REDIS_URL: redis://redis:6379
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      CALENDSO_ENCRYPTION_KEY: ${CALENDSO_ENCRYPTION_KEY}
      NEXTAUTH_URL: ${NEXTAUTH_URL}
      NEXT_PUBLIC_WEBAPP_URL: ${NEXT_PUBLIC_WEBAPP_URL}
      CALCOM_TELEMETRY_DISABLED: "1"
    deploy:
      resources:
        limits: { memory: 1200m, cpus: "1.5" }

volumes:
  db:
```

> 官方 compose 里还有可选的 `calcom-api`（API v2 独立容器，80 端口）和 `Prisma Studio`（5555 数据库浏览器）——生产环境删掉 Studio，API v2 需要时再按版本文档加并同样锁回环。

### 3.3 Caddy 边缘 + 启动

```
# /etc/caddy/Caddyfile
booking.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd /opt/calcom
cp .env .env.bak   # 备份在本地（后面还会进 restic）
docker compose up -d
docker compose logs -f calcom   # 看到 Prisma migrate + Next 启动完成即就绪
```

浏览器开 `https://booking.example.com`：注册第一个账号（超级管理员）→ Settings 里**关闭公开注册**（否则你的实例会变成全互联网可注册的免费多租户 SaaS，见坑 1）→ 连接日历。

### 3.4 日历连接与通知

- **Google Workspace / Microsoft 365**：OAuth 连接后双向同步忙闲（OAuth token 用 `CALENDSO_ENCRYPTION_KEY` 加密存库，这就是那条 key 当私钥管的原因）；
- **CalDAV / iCal 只读源**：给不想开 OAuth 的人用；
- **SMTP 出站**：按锁定版本的 `.env.example` 配 SMTP（指向自家 Stalwart 或 Postmark/Resend 均可），否则预约确认邮件发不出——**部署后第一件事发一笔测试预约验证全链路**；
- **自动化**：每个事件类型可挂 webhook（会议创建/确认/取消各一个事件），直连 n8n（同机或跨机 Tailscale）→ Slack 通知、CRM 建任务、Google Doc 生成会议记录模板。这一步替代 Calendly 场景里最常见的 Zapier 支出。

## 四、监控与告警（3 条）

1. **Kuma 探活**：`https://booking.example.com/`，期望 200，down 1 分钟 = critical（预约页挂 1 分钟 = 客户在流失，比内部工具严重）；
2. **db 卷磁盘**：`/opt/calcom`（compose 卷）>80% = critical——PG 写满不会自动拒写那么优雅，但 `pg_dump` 也会一起写不进去；
3. **Healthchecks 死信开关**：夜间备份任务成功后 ping，`grace` 26h。

## 五、备份：pg_dump + .env 一起进 restic→R2

**可再生的没有，不可再生的是两样：Postgres 里的预约/用户/日历连接 + `.env` 里的两个 key。两者必须一起备。**

```bash
# 每晚 03:00（cron），成功即 ping Healthchecks
cd /opt/calcom
mkdir -p backups
docker compose exec -T database pg_dump -Fc calcom > backups/calcom-$(date +%F).dump
# .env（含 CALENDSO_ENCRYPTION_KEY）随 restic 同仓库加密
/usr/local/bin/restic -r r2:bucket/calcom backup /opt/calcom
```

- 保留策略：restic 保留 7 个日生成 + 4 个周生成；pg_dump 全库，10 人团队一年增量通常 <100MB，R2 **$0 egress**；
- **月度恢复演练**：scratch 容器起 `postgres:16`，`pg_restore` 到 5433，抽验一条日历连接记录 + 用备份的 `CALENDSO_ENCRYPTION_KEY` 验证 OAuth token 能解密——只恢复 dump 不恢复 key，日历全部失联（见坑 2）。

## 六、5 个坑

1. **实例开放注册 = 免费多租户 SaaS**：Cal.com 天生支持多租户，公网 443 + 注册敞开时，谁都能在你机器上建账号预约你的日历。对策：Settings 关公开注册 + 团队接入走 Authentik OIDC 或 Tailscale 白名单 + Kuma 盯首页（注册洪泛也是 down 的前兆）。
2. **丢 `CALENDSO_ENCRYPTION_KEY` = 所有日历连接作废**：OAuth token 用它加密落库，key 丢了数据库里的 token 就是死数据，每个成员要重新走一遍 OAuth。对策：key 与 pg_dump 同路径 restic 加密备份，恢复演练必须包含"带 key 解密 token"这一步。
3. **`NEXT_PUBLIC_WEBAPP_URL` 构建时烘焙进静态文件**：换域名/端口后日历链接、webhook URL 全部指向旧地址，页面却不报错。对策：改域名 = 重新 build/换镜像 + 清浏览器缓存 + 通知客户更新预约链接；CI 里把 URL 做成参数。
4. **照着旧教程部署 = 缺 Redis**：早期教程的 compose 没有 Redis，新版把队列/缓存/限流都压在 Redis 上。缺了它不崩，而是**任务静默堆积**——预约确认邮件迟到、webhook 重发风暴。对策：compose 永远三容器齐全，`redis-cli ping` 进巡检。
5. **裸 `:latest` + 升级顺序错误炸 Prisma 迁移**：Cal.com 升级必须"先 migrate 再起新版"，`latest` 漂移一次就可能把 schema 迁移卡在启动循环里。对策：锁定 tag；升级 = 拉新 tag 镜像 + `docker compose exec calcom prisma migrate deploy`（或按该版本文档）+ 回滚保留上一版镜像 7 天。

## 七、边界：什么时候该回 Calendly / 云托管

- **>50 席、要 SSO-SCIM / HIPAA / 99.9 SLA / 跨地域 HA** → Cal.com Cloud 或托管实例，本文是单节点；
- **与 n8n + CRM + 文档全家桶共置 1C2G** → 升 4C8G，别挤（Next.js + PG + Redis 是内存大户，加内存收益 > 加核）；
- **纯个人、低频预约** → Google/M365 日历共享 + iCal 足够，自托管的动机是"团队席位 + 数据不出内网 + webhook 自动化"三件套，缺两样以上就不划算；
- 反向甜点区：**10-50 人团队、数据要留在内网、要接 n8n/Slack/CRM 自动化** → 2C4G + 本文架构，年省 $1500-2700，席位不封顶。

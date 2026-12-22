---
title: "$360-8,160/年 → ~$135/年：VPS 自托管 Supabase 开源 BaaS，替代 Supabase Cloud 按 MAU + 按小时计算计费，300K MAU 的 $650/月税直接归零"
date: 2026-12-22T10:20:00+08:00
lastmod: 2026-12-22T10:20:00+08:00
slug: vps-supabase-selfhosted-backend-as-a-service-alternative
tags:
  - "supabase"
  - "postgres"
  - "baas"
  - "selfhosted"
  - "docker"
  - "caddy"
  - "auth"
  - "database"
draft: false
image: /images/posts/vps-supabase-selfhosted-backend-as-a-service-alternative/featured.png
description: "Supabase（supabase/supabase，核心组件全开源、自托管零许可成本，~12 容器全家桶：Postgres + GoTrue Auth + PostgREST + Realtime + Storage + Edge Runtime + Kong 网关 + Studio 管理端）在 2C8G VPS 上 $0 许可替代 Supabase Cloud：Pro 单人档 $30/月 = $360/年（$25 平台费 + Small 计算 $15 − $10 抵扣），300K MAU 消费级档 MAU 超额 $650/月 = ~$8,160/年（2026-12 牌价，MAU $0.00325/个）。自托管 = Hetzner CX32（2vCPU/8GB NVMe，€8.70/月 ≈ $110/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $135/年，省 62%–98%。30 分钟部署：官方 docker quickstart（main 分支 compose 钉 supabase/postgres:17.6.1.136 PG17 线 + .supabase-version 版本锚定）+ Caddy 回环反代 Kong 8000。5 坑（4GB = OOM 死线：12 容器冷启动 2.9-3.6GB，官方推荐 8GB；Logflare+Vector 日志分析可选 overlay 占 1.8GB，小 VPS 不启用；别把 supabase/postgres 镜像换成裸 postgres（缺 Supabase roles/扩展）；service_role key 绕 RLS = 根权限，.env 不入 git；storage local 后端容量/IO 吃 VPS 盘，大媒体库换 R2/MinIO）。版本注：钉 17.6.1.136（2026-12-22 main 验证）；15.8.1.x 线仍广泛在用，15→17 走官方 upgrade-pg17.sh。边界：MAU ≤100K 单项目 → Pro $360/年 够用；300K+ MAU / 多项目矩阵 / 数据主权 → 自托管。"
---

# $360-8,160/年 → ~$135/年：VPS 自托管 Supabase 开源 BaaS，替代 Supabase Cloud 按 MAU + 按小时计算计费，300K MAU 的 $650/月税直接归零

这个系列已经把工具侧的 SaaS 账单搬空了：[Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/) 的错误监控、[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/) 的数据同步、[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 的 CRM、[Postiz](/zh/post/vps-postiz-selfhosted-social-scheduler-alternative/) 的社媒排期、[n8n](/zh/post/vps-n8n-selfhosted-workflow-automation-alternative/) 的工作流、[Lago](/zh/post/vps-lago-selfhosted-usage-billing-alternative/) 的用量计费、[Fider](/zh/post/vps-fider-selfhosted-feedback-roadmap-alternative/) 的反馈投票、[PostHog](/zh/post/vps-posthog-selfhosted-product-analytics-alternative/) 的产品分析。还有一张最底层的账单没动——**你自己 App 跑在哪个 BaaS 上**。Supabase Cloud（或者 Firebase、AWS Amplify 那一类）的计费结构是双税：**按 MAU（月活）收人头税 + 按小时收计算税**，用户越多越贵、项目越多越贵，而且数据、密钥、扩展策略全部在对方机房。Supabase 核心全开源（Apache/MIT 系许可），同一套组件——Postgres + GoTrue Auth + PostgREST + Realtime + Storage + Edge Functions——可以原样跑在自己的 VPS 上，人头税直接归零。

## 一、算账：Supabase Cloud 2026-12 牌价怎么收钱

场景设定：一个独立开发者的 SaaS，产品库 + staging 两个项目，计算选 Small（1 vCPU/4GB 档），用户规模分三档。Supabase Cloud 2026-12 牌价（supabase.com/pricing，第三方 2026-10/12 交叉核对）：

- 平台费（Pro 起，按组织）：**$25/月**，含第一个项目；追加项目 $10/月起
- 计算（按小时，按项目）：Micro $10/月、Small $15/月、Medium $60/月、Large $110+/月；Pro 含 $10/月计算抵扣（只够抵一个 Micro）
- MAU：Pro 含 100,000，超出 **$0.00325/个**；磁盘 8GB/项目起、超出 $0.125/GB；流量 250GB + 缓存 250GB，超出 $0.09/GB（缓存 $0.03）；文件存储 100GB，超出 $0.0213/GB
- Team 档：**$599/月**起（备份保留 14 天、SSO 等企业项）
- Free：$0（500MB 库、1GB 文件、5GB 流量、50K MAU），**闲置 1 周自动暂停、无备份**——生产别用

| 场景 | 2026-12 牌价 | 年化 |
|---|---|---|
| Pro 单人（仅生产，Small 计算） | $25 + $15 − $10 抵扣 = **$30/月** | **$360** |
| Pro + staging（双项目都 Small） | $25 + $10 追加 + $15×2 − $10 = **$55/月** | **$660** |
| Pro 300K MAU（消费级 App） | $25 + 200K×$0.00325（$650）+ $15 − $10 = **~$680/月** | **~$8,160** |
| Team（多人 + SSO + 14 天备份） | **$599/月**起 | **$7,188 起** |
| Supabase 自托管 | 2C8G VPS ≈ $110/年 + R2 备份 ~$8/年 + 域名 ~$15/年 | **~$135** |

关键结构：

- **人头税与用户规模线性挂钩**：300K MAU 时仅 MAU 超额一项就是 $650/月，占账单 96%。自托管后这一项 = 0，3M MAU 和 300K MAU 账单一样（§四 边界）。
- **多项目矩阵是隐形税**：staging、per-tenant、per-feature 每开一个项目就是一份计算账单（$10-15/月起 + 追加费）。
- **省 62%-98%**：单人档 $360→$135 省 62%；300K MAU 档 $8,160→$135 省 98%。注意单人档自托管的 oncall 成本（12 个容器）折下来每月 ~$15，**只有规模上去或有多项目/数据主权需求时才算得过来**——§四 写明了什么时候留在 Cloud。

自托管成本（2026-12 Hetzner 牌价）：

| 项目 | 年付 |
|---|---|
| Hetzner CX32（2vCPU/8GB NVMe，€8.70/月） | ≈ $110 |
| Cloudflare R2（pg_dumpall + 基备 + storage 桶备份，~10GB） | ~$8 |
| 域名（api/studio 子域，Caddy ACME $0） | ~$15 |
| **合计** | **~$135** |

## 二、自托管 Supabase = 哪 12 个容器

官方 docker 部署（main 分支，2026-12）全家桶及其职责：

| 组件 | 运行时 | 冷启动内存 | 生产内存 | 职责 |
|---|---|---|---|---|
| db（supabase/postgres） | C | 420MB | 2,400MB（2GB shared_buffers） | Postgres 15.8/17.x + 内置扩展 + Supabase roles |
| supavisor + realtime | Elixir/BEAM | 680MB | 1,350MB | 连接池（默认 Supavisor）+ WebSocket 订阅 + Postgres CDC |
| kong + gotrue + postgrest | Lua/C++ / Go / Haskell | 490MB | 820MB | API 网关（路由 /rest、/auth、/storage、/realtime）+ Auth（15+ 主流 OAuth）+ REST 层 |
| storage + imgproxy + edge-runtime | Node / Go / Deno | 460MB | 950MB | S3 兼容文件存储 + 图片变换 + Deno 边缘函数 |
| studio + postgres-meta | Next.js / Node | 380MB | 580MB | Web 管理端 + 数据库管理 REST API |

合计冷启动 **~2.9-3.6GB**（第三方 2026-12 负载测试，Netcup 12 容器实测）——这就是官方"最小 4GB、推荐 8GB+"的由来（§三 坑 1）。可选 overlay：`docker-compose.logs.yml`（Logflare + Vector 日志分析，再吃 1.8GB）、imgproxy（不需要图片变换可关）。

你拿到的能力 = Supabase Cloud 的全集减去托管运营：Postgres 17（pg_graphql、pg_net、pg_cron 等扩展预装）、Auth（邮箱 OTP/密码/15+ 主流 OAuth 提供者）、PostgREST 自动 REST API（RLS 行级安全直接生效）、Realtime（Postgres 变更 → WebSocket 推送）、Storage（S3 协议 + 签名 URL + 图片变换）、Edge Functions（Deno 运行时）、Studio 管理端、Supavisor 连接池。**没有的**：Cloud 的 PITR、多区域副本、Smart CDN、$0 每日 7 天备份——这些自托管全部要自己搭（§四 备份三件套）。

## 三、30 分钟部署：2C8G VPS + 官方 docker + Caddy 回环

### 3.1 机器准备

- 2C8G / 80GB SSD VPS（Hetzner CX32 起步；官方最低 4GB 是"开发 + 小生产"死线，生产建议 8GB，重负载 4C16G）
- Docker Engine 28 + Compose v2
- 域名 A 记录：`api.yourdomain.com`、`studio.yourdomain.com` → VPS IP，80/443 放行

### 3.2 官方 quickstart（钉版本）

```bash
# 官方手动安装（Linux）：
git clone --depth 1 https://github.com/supabase/supabase
cd supabase/docker

# 生成密钥（JWT 非对称密钥对 + 各组件 secret），写入 .env：
./new-project.sh   # 交互式：填 SUPABASE_PUBLIC_URL / API_EXTERNAL_URL / SITE_URL，自动生成全部密钥
# 或手动：./generate-keys.sh + 逐行填 .env（POSTGRES_PASSWORD / DASHBOARD_PASSWORD / 各 *_KEY）

# 生产钉住版本（.supabase-version 机制记录 compose 锚定的 release，update.sh 负责升级）：
docker compose up -d
```

main 分支 compose（2026-12-22 验证）钉 `supabase/postgres:17.6.1.136`（PG17 线）+ `supabase/postgres-meta:v0.100.1`。老项目还在 15.8.1.x 线（PG15）的话原地升级走官方 `utils/upgrade-pg17.sh`，**永远先备份**。

### 3.3 回环反代（Caddy 边缘，本系列标准）

```
# /etc/caddy/Caddyfile
api.yourdomain.com {
    reverse_proxy 127.0.0.1:8000     # Kong 网关：REST/Auth/Storage/Realtime 全部入口
}
studio.yourdomain.com {
    reverse_proxy 127.0.0.1:3000     # Studio（admin_access=true，DASHBOARD_PASSWORD 守门）
}
```

compose 里所有服务端口绑 127.0.0.1（Kong 8000、db 5432、Studio 3000），对外攻击面 = Caddy 两个 443 端点。Studio 管理端是读写型 UI（建表/删库/看密钥），**不要裸开公网**——弱密码 + 公网 = 进 Studio 就是进数据库。

### 3.4 验证

1. `curl -I https://api.yourdomain.com/rest/v1/` → 401（要 JWT，说明 PostgREST 活着）
2. Studio 登录（DASHBOARD_PASSWORD）→ Tables 建一张表 + RLS 策略 → PostgREST 立即出现对应 REST 端点
3. Auth 注册/登录一个邮箱用户（需 SMTP，见 §三 坑 4）→ Realtime 订阅该表变更 → 客户端收到推送
4. `psql` 连 `localhost:5432`（Supavisor 池端口 6543）确认连接池正常

## 四、监控 + 备份三件套（本系列标准）

```bash
# 1. Uptime Kuma 外网拨测：api /rest/v1（401 即存活）、studio（200）、5432 端口，60s 间隔
# 2. compose 内置健康检查：db pg_isready（10s）、kong /health
# 3. 磁盘水位告警：supabase/storage 桶 + pg 数据目录 >80% 告警（local 后端 = 盘满即服务挂）
```

备份（数据在 Postgres + storage 桶两处，Cloud 的每日自动备份在自托管 = $0 且不存在，自己搭）：

```bash
# /etc/cron.daily/supabase-backup（本系列标准：逻辑全备 + 物理基备 + WAL → R2）
# 1. 每日全量逻辑备份（pg_dumpall 含全部 Supabase roles，逐库 pg_dump 会漏掉它们）
pg_dumpall -U postgres -f /var/backups/supabase/$(date +%F).all.sql
# 2. 每周物理基备（崩溃恢复 / PITR 基础，周日跑）
pg_basebackup -U postgres -D /var/backups/supabase/base/ -F tar -z -X stream
# 3.（可选）连续 WAL 归档 → 真 PITR：
#    postgres.conf: archive_command = 'test ! -f /var/lib/postgresql/wal/%f && cp %p /var/lib/postgresql/wal/%f'
# 4. storage 桶（local 后端的文件数据，唯一第二数据源）
rclone copy /var/backups/supabase/ r2:backups/supabase/
rclone copy /var/lib/supabase/storage/ r2:backups/supabase/storage/
# 本地留 4 周日备 + 12 个月月备；季度做一次恢复演练（新实例还原 + 核对表数/用户数/存储桶）
```

## 五、五个坑

1. **4GB = OOM 死线，别信"最小 4GB"字面意思**。12 容器冷启动 2.9-3.6GB，4GB VPS 上 edge functions 并发 + Realtime BEAM 虚拟机 + imgproxy WebP 一并发，内核 OOM-killer 专挑 postgres 下手（第三方 2026-12 实测：4GB 机器内存破 95% 后崩）。生产直接 8GB（CX32）；要跑重 edge function / 大 Realtime 连接数上 4C16G。4GB 档只配开发。
2. **Logflare + Vector 日志分析 = 1.8GB，小 VPS 不开**。官方已把日志分析栈拆成可选 overlay（`docker-compose.logs.yml`），标准 compose 不带——别手滑全开。需要日志聚合就发 Loki（[本系列 Loki 文](/zh/post/vps-loki-selfhosted-log-aggregation/)），单此一项把 4GB 需求打回 2GB 档。
3. **supabase/postgres 镜像 ≠ 裸 postgres，别替换**。镜像预装 Supabase 专属 roles（anon / authenticated / service_role / supabase_storage_admin / supabase_realtime / supabase_replication...）+ pg_graphql / pg_net 等扩展 + 定制 postgres.conf（shared_buffers 预设）。手滑换成 `postgres:17` 官方镜像，启动即 "role does not exist" 全栈挂。升级 PG15→PG17 用官方 `utils/upgrade-pg17.sh` 原地升（先全量备份），compose 钉死 tag，禁止 floating。
4. **`service_role` key 绕 RLS = 数据库 root**。Auth 发的 JWT 里 service_role 权限跳过所有行级安全策略；`.env`（含 JWT 非对称密钥对、DASHBOARD_PASSWORD、ANON_KEY/SERVICE_ROLE_KEY）只留在服务器、**永远不进 git**（`.env` 加 .gitignore 第一条），怀疑泄露 = 重新 `./generate-keys.sh` + 全端点密钥轮换。Auth 邮箱 OTP / 密码重置走 SMTP，不配 SMTP 用户能注册收不了验证码 = 半残。
5. **Storage local 后端 = 容量与 IO 吃 VPS 盘**。默认 `STORAGE_BACKEND=local`，文件落 ext4，容量 = 系统盘（CX32 的 80GB）、IOPS 受 VPS 档位限制。小 App 够用；媒体库过 TB（照片/视频 UGC）本地扛不住 → 挂 [MinIO](/zh/post/vps-minio-object-storage-cost-saving/) 换 S3 后端，或文件直接走 R2（[本系列 R2 零出口费文](/zh/post/cloudflare-r2-zero-egress/)）——文件存储和计算分离，才是自托管 BaaS 的正确形态。

## 六、版本注

钉 `supabase/postgres:17.6.1.136`（main 分支 docker-compose，2026-12-22 验证）+ `supabase/postgres-meta:v0.100.1` + `.supabase-version` 锚定，升级走官方 `update.sh`，永远先备份。15.8.1.x 线（PG15）存量项目仍广泛在用，原地升级走 `utils/upgrade-pg17.sh`。许可：核心组件全开源（GoTrue / PostgREST / Realtime / Storage / Edge Runtime 均开源许可），自托管**零许可成本、无 AGPL 传染性**（与 Fider 的 AGPL 不同，改源码做 SaaS 也不触发开源义务——但 Supabase 商标与平台代码是另一回事，对外宣传别称"Supabase"）。

## 七、边界：什么时候留在 Supabase Cloud

- **MAU ≤100K、单项目、$360/年 不肉疼** → Supabase Pro。自托管 12 个容器的 oncall 成本折下来每月 ~$15，小规模下 Cloud 的 $30/月（Pro 单人档）其实比自托管 + 你的 oncall 时间便宜——**省钱要算人力账**。
- **要 PITR / 多区域副本 / Smart CDN / SSO / 企业审计** → Team（$599/月起）或 Enterprise，自托管等价能力要自建 DR（[本系列多区域 DR 文](/zh/post/high-availability-multi-region-vps-dr/)）。
- **300K+ MAU**（超额 $650+/月）/ 多项目矩阵（staging + per-tenant 每个一份计算账单）/ 数据主权与驻留合规 → 自托管，人头税归零是量级差。
- **重媒体库 >1TB** → 留在 Cloud（含 100GB 存储 + 超出 $0.0213/GB + Smart CDN），或自托管但 storage 后端换 R2/MinIO——别拿 VPS 系统盘硬扛 UGC 视频。

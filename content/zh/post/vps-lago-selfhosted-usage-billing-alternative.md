---
title: "0 元自托管 Lago：替代 Chargebee Flow / Stripe Billing 的计量计费引擎，2C4G VPS + R2 全栈部署与 5 个坑"
date: 2026-12-19T10:20:00+08:00
lastmod: 2026-12-19T10:20:00+08:00
slug: vps-lago-selfhosted-usage-billing-alternative
tags:
  - "lago"
  - "usage-billing"
  - "metering"
  - "invoicing"
  - "stripe-billing"
  - "chargebee"
  - "self-hosted"
  - "云省钱"
draft: false
image: /images/posts/vps-lago-selfhosted-usage-billing-alternative/featured.png
description: 按量计费（usage-based）在 2026 年成了默认选项——给人类和 AI agent 客户计量 token、算力、API 调用。做这件事的 SaaS 平台（Chargebee Flow $0+0.80% 开票额或 $99+0.65%、Stripe Billing 0.7% PAYG、Recurly $249+0.9% 超 $40K 部分）都抽你自己营收的水。跑在它们背后的开源引擎 Lago（AGPLv3，getlago/lago，~11k stars）可以自托管到 2C4G VPS：api+worker+clock+front、Postgres、Valkey、gotenberg 出发票 PDF、R2 存文件，固定 ~$5–15/月，与开票额脱钩。$100K/月开票时平台费 $700–750/月，自托管一年省 ~$8.5k。5 个坑：密钥只在安装时生成一次（升级重生成会让旧加密数据不可读）、钉死 release tag 别用 :latest、external_subscription_id 对不上活跃订阅的事件「静默不后处理」、AGPLv3 只要不改 Lago 本体就没有义务（Agent SDK/MCP 是 MIT）、把它当财务系统备份（夜备 Postgres + R2 发票桶 + 季度演练恢复）。注意：收单费（Stripe 2.9%+30¢）不在节省范围——省的是平台费不是通道费。$50K/月开票以下建议直接用 SaaS。
---

# 0 元自托管 Lago：替代 Chargebee Flow / Stripe Billing 的计量计费引擎，2C4G VPS + R2 全栈部署与 5 个坑

**一句话版本。** Lago 是 AGPLv3 开源的「计量 → 定价 → 开票」引擎，架在你的收单方（Stripe/Adyen/GoCardless）之上：你发 usage 事件，它算发票，钱由收单方走。自托管到 2C4G VPS，基础设施成本**固定 ~$5–15/月**，和你开了多少票无关。2026-12 的 SaaS 计费平台全在抽你的营收：**Chargebee Flow（2026-08 改版后）$0 + 0.80% 月开票额**（或 **$99 + 0.65%**，$66K 处交叉），**Stripe Billing 0.7% 按量**（或年付 $620/月至 $100K、之后 0.67%），**Recurly Starter $249 + 0.9%**（每月初 $40K 之后）。**$100K/月开票时，光平台费就是 $700–750/月**——自托管直接删掉。先说实话：**收单/卡组织费（如 Stripe 2.9% + 30¢）不在其中**——你省的是「计费平台」费，不是「支付通道」费。全文：算账 → 架构 → 15 分钟部署 → 接钱 → 5 个坑。

## 一、为什么 2026 年是自托管计费引擎的年份

三件事在同一年凑齐了：

- **按量计费成了默认。** 不止 SaaS 席位——你在计量 token、GPU-秒、API 调用，还有给自己开账的 *AI agent* 客户。Lago 2026 的定位明确写着 "agentic-first monetization infrastructure"，带 per-token 模板（复刻 OpenAI 式定价），Agent SDK 与 MCP server 是 MIT 协议。
- **SaaS 平台的定价页变狠了。** Chargebee 2026-08 砍掉免费 Starter，全部换成 "Flow"：$0 + 0.80% 或 $99 + 0.65%，基数是你的**开票额**——你做得越大，平台抽成越多。
- **引擎本身是真开源。** `getlago/lago`，AGPLv3，~11k stars，一套 Docker Compose 起全套（api + worker + clock + front）。它把计量、价格目录、credits/wallets、发票**留在 Stripe 之外**——Stripe 只管收钱。这个解耦是对的：你的定价模型是你的资产，不该是某个 SaaS 厂商的数据库。

## 二、算账：按营收抽成 vs 一笔固定 VPS 账单

下表是 **2026-12 公开价目**（Chargebee 与 Lago 官网定价页，2026-11/12 核对；Stripe/Recurly 来自同期对比表）：

| 平台 | 2026-12 公开价 | $25K/月开票 | $100K/月 | $500K/月 |
|---|---|---|---|---|
| Chargebee Flow | $0 + 0.80%，或 $99 + 0.65%（$66K 交叉） | $200 | $749 | $3,349 |
| Stripe Billing | 0.7% PAYG，或 $620/月（年付至 $100K）后 0.67% | $175 | $620–700 | ~$3,500 |
| Recurly Starter | $249/月 + 超每月初 $40K 部分 0.9% | $249 | $789 | $4,389 |
| Lago Cloud（Launch） | 一次性前 $100K 免、之后 0.7%；一次性前 5M 事件免、之后 $20/M | ~$175 | ~$700 | ~$3,500 |
| **自托管 Lago（本文）** | AGPLv3 免license费；2C4G VPS + R2 | **~$5–15** | **~$5–15** | **~$5–15** |

结构性差异一句话：**计费平台按你的成功抽成。** $25K/月时账单无所谓，SaaS 够用；到了 $100K+/月，你在花 $700–790/月让一个厂商替你保管*你自己的*定价模型。自托管把它变成一笔不随营收涨的 VPS + 对象存储账单。$100K/月时**年省 ~$8.5K**，且价格目录躺在自己机房里。

看最后一列：即使 $500K/月开票，自托管基础设施仍 <$15/月。真正的天花板是事件吞吐，不是美元（见 §六）。

## 三、2C4G VPS 上的架构

Lago 的 Compose 栈：

| 组件 | 作用 | 备注 |
|---|---|---|
| `api` | REST + GraphQL，:3000 | 事件接入、所有读 |
| `worker` | Sidekiq 后台任务 | 出账、webhook、PDF |
| `clock` | 周期性计费跑批 | 定时计量聚合 |
| `front` | UI，:80 | 注册、计划、发票、API key |
| `postgres` | 主库 + **默认事件库** | 官方验证 **~10K events/sec** |
| `valkey` | 队列 + 缓存 | 生产建议缓存与队列拆两个实例 |
| `gotenberg` | 发票 PDF | 经 `LAGO_PDF_URL` 访问（默认 `http://pdf:3000`） |
| S3 兼容（R2） | 发票 PDF、导出文件 | `LAGO_AWS_S3_*` 环境变量；R2 出口 $0 |

**内存：4G 从容，2G + 2–4G swap 可跑。** 除事件库外全是无趣的小服务——这不是有状态分布式系统项目。高吞吐路径：按组织可选 **ClickHouse 事件库**（Kafka/Redpanda 管道喂入），支撑十亿级事件与亚秒聚合——本文的 VPS 规模用不到。

## 四、15 分钟部署

开一台 2C4G VPS（Hetzner/DO/Lightsail，20–40G 盘），装好 Docker + Compose，然后：

```bash
# 1. 代码取最新 *release tag*——不用 :latest，不用 main
git clone https://github.com/getlago/lago.git && cd lago
git fetch --tags
git checkout $(git describe --tags --abbrev=0)

# 2. 密钥只生成一次（重复执行会保留既有值，不会覆盖）
touch .env && chmod 600 .env
[ -n "$(tail -c1 .env)" ] && echo >> .env
grep -q '^LAGO_RSA_PRIVATE_KEY=*** .env || echo "LAGO_RSA_PRIVATE_KEY=*** genrsa 2048 | openssl base64 -A)\"" >> .env
grep -q '^SECRET_KEY_BASE=*** .env || echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env
for key in LAGO_ENCRYPTION_PRIMARY_KEY LAGO_ENCRYPTION_DETERMINISTIC_KEY LAGO_ENCRYPTION_KEY_DERIVATION_SALT; do
  grep -q "^${key}=." .env || echo "${key}=$(openssl rand -hex 32)" >> .env
done
```

再往 `.env` 里加：

```bash
# 发票/导出文件存储——R2 按 S3 兼容接
LAGO_AWS_S3_ENDPOINT=https://<ACCOUNT>.r2.cloudflarestorage.com
LAGO_AWS_S3_REGION=auto
LAGO_AWS_S3_BUCKET=lago-invoices
LAGO_AWS_S3_ACCESS_KEY_ID=***
LAGO_AWS_S3_SECRET_ACCESS_KEY=***

# 发信（SES / SendGrid / Mailgun；默认 login 认证 + STARTTLS，保持默认即可）
LAGO_FROM_EMAIL=billing@yourdomain.com
LAGO_SMTP_ADDRESS=... LAGO_SMTP_PORT=587 LAGO_SMTP_USERNAME=*** LAGO_SMTP_PASSWORD=***

# 挂在 TLS 反代后面的地址
LAGO_API_URL=https://billing.yourdomain.com
LAGO_FRONT_URL=https://billing.yourdomain.com
```

```bash
docker compose up -d
# 浏览器开 https://billing.yourdomain.com，注册（组织名/邮箱/密码）
# API key 在 UI 里拿：Developer → API keys
```

TLS 一把 Caddy/Traefik 就够，本站 [Caddy 反代](/zh/post/caddy-docker-reverse-proxy/) 文章的套路——一行 `tls yourdomain.com`。要**一次性 staging 实例**，官方给了单行命令：`docker run -d --name lago --stop-timeout 40 -v lago_data:/data -p 80:80 -p 3000:3000 getlago/lago:latest`（all-in-one 镜像，只用于测试/预发；`--stop-timeout 40` 让排队任务排空再停，避免发票写到一半被杀）。

## 五、把钱接进来

1. **收单方：** UI → Settings → 接 Stripe（先 test mode，再切生产 key）。Adyen、GoCardless 也支持——这就是解耦的意义。
2. **计量项 + 计划：** 定义 billable metric（如 `ai_inference`，per-event、按 `model`/`type` 过滤——官方带「复刻 OpenAI 定价」模板），再把订阅组件 + 用量组件组合成 plan。
3. **应用侧发事件：**

```python
import requests, time, uuid

LAGO = "https://billing.yourdomain.com"
KEY  = "lago_api_key_..."

def emit(code: str, sub_id: str, props: dict, txn: str | None = None) -> None:
    r = requests.post(
        f"{LAGO}/api/v1/events",
        headers={"Authorization": f"Bearer {KEY}"},
        json={"event": {
            "transaction_id": txn or str(uuid.uuid4()),  # 去重键——重放安全
            "external_subscription_id": sub_id,
            "code": code,
            "timestamp": int(time.time()),
            "properties": props,          # 例 {"model": "8k", "type": "input", "tokens": 820}
        }},
        timeout=10,
    )
    r.raise_for_status()

emit("ai_inference", "sub_8832", {"model": "8k", "type": "input", "tokens": 820})
```

等价 `curl`：`POST $LAGO_URL/api/v1/events`，body 同一个 `event` 对象。`transaction_id` 保证幂等——重试不会重复计费。补数据洪水用 `LAGO_EVENTS_MAX_PAST_DAYS` / `LAGO_EVENTS_MAX_FUTURE_HOURS` 兜底。

4. **webhook 回推你的应用**（发票/付款生命周期事件）：`LAGO_WEBHOOK_ATTEMPTS` 默认 3 次，签名用你的 `LAGO_RSA_PRIVATE_KEY` 验。

## 六、5 个坑（发第一张发票之前读完）

1. **升级时绝不重新生成密钥。** 文档里的密钥生成块会写*新的*加密密钥——安装后再跑一遍，之前加密的数据就读不出来了（v1.58.0 迁移说明明确点名）。只在安装时生成一次；升级就是同一个 `.env` 下 `docker compose pull && docker compose up -d`。
2. **钉死 release tag。** Compose 文件惯例写 `latest`，但官方文档说生产别用——按 §四 第 1 步 checkout release tag，每次升级前重新 checkout 新版 tag。
3. **孤儿事件静默失败。** `external_subscription_id` 对不上任何*活跃* Lago 订阅的事件，**会被接进来但不会后处理**——不报错，只是永远不进发票。批量发事件前先确认订阅存在且活跃。
4. **AGPLv3 没问题——只要不改。** 原样跑 Lago 给自己客户开票，是最正常用法，没有义务。如果你*修改* Lago 并以网络服务形式提供，AGPLv3 要求公布修改内容。（Agent SDK 和 MCP server 是 MIT，你的接入代码不受影响。）
5. **这是财务系统，按财务系统备份。** 夜备 Postgres（或 PITR）**加** R2 发票桶；每季度演练恢复一次。本站 [restic → S3/R2 自动备份](/zh/post/vps-restic-automated-backup-s3/) 就是现成套路，[R2](/zh/post/cloudflare-r2-zero-egress/) 把出口费锁死在 $0。

**吞吐余量：** 默认 Postgres 事件库官方验证 ~10K events/sec——折 8.6 亿事件/天，够你用很久。再往上走，是官方文档的 ClickHouse 事件库（Kafka/Redpanda 管道）路径；已有历史事件的库要切，先跑官方迁移配方，别手改。

## 七、什么时候继续用 SaaS

Lago Cloud Launch 的费率是「一次性前 $100K 免、之后 0.7%」，和 Stripe Billing 按量同价。你**每月开票低于 ~$50K** 时，这只是一条 $14–350/月的账单，自己扛 Postgres + R2 + TLS + on-call 不划算。自托管赢在：(a) 月开票 **$50K+**，0.65–0.9% 抽成在吃你每月 $350–900+；(b) 账单数据必须留在自己辖区/机房（数据驻留）；(c) 拒绝在「定义你定价的那个系统」上被厂商锁定。低于这些门槛，付 SaaS 的钱，把省下的时间花在产品上。

*相关阅读：*[自托管 Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/)（同一个「删 SaaS 账单」套路用在错误追踪上）、[restic 自动备份到 S3/R2](/zh/post/vps-restic-automated-backup-s3/)、[Cloudflare R2 零出口流量](/zh/post/cloudflare-r2-zero-egress/)。

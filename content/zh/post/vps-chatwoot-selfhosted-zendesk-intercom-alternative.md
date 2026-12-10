---
title: "$16,500/年 → $600/年：Chatwoot 在 VPS 上自建全渠道客服，替代 Zendesk/Intercom"
date: 2026-12-10
slug: vps-chatwoot-selfhosted-zendesk-intercom-alternative
tags: ["VPS", "Chatwoot", "客服", "Zendesk", "Intercom", "工单", "自托管", "Docker", "Caddy"]
draft: false
image: /images/posts/vps-chatwoot-selfhosted-zendesk-intercom-alternative/featured.png
description: "Chatwoot（MIT）全渠道客服收件箱跑在 4C8G VPS：Web widget + 邮件 + WhatsApp/Telegram/Instagram + 完整 REST API/Webhook，替代 Zendesk Suite Team（10 坐席 + 600 AI 解决/月 = $16,500/年）与 Intercom Essential + Fin（$10,608/年）；自建 ≈ $600/年（已有 VPS 上 $0 边际成本）= 省 96%；2026-07-16 Chatwoot Cloud 免费版砍掉 API/Webhook（Hacker 档：2 坐席 / 500 会话 / 无 API），Cloud 付费 $19-99/坐席；docker compose 4 容器（rails + sidekiq + pgvector/pg16 + redis，cgroup 硬顶 2G/1.5G/1G/512M，3000 回环 + Caddy ACME 边缘，.env：SECRET_KEY_BASE + POSTGRES/REDIS 密码 + FRONTEND_URL widget HTTPS + ENABLE_ACCOUNT_SIGNUP=false）；官方 RAM 4GB=10k 会话/天、8GB=20k/天 + 升级 1GB swap，实测空闲 ~1.1GB；3 告警（Kuma /app、磁盘>80% + sidekiq 内存 0.9× 上限、Healthchecks 死信 26h）+ 每日 pg_dump -Fc + 附件卷 tar + .env restic→R2（$0 egress）+ 月度干净机恢复演练（丢 SECRET_KEY_BASE = 会话与渠道凭据全孤儿）；5 坑（官方 compose 默认 latest 含 enterprise/ 目录→钉 v4.20.3-ce、API key 泄露 = 会话语公开写权限、signup 翻 true = 免费多租户 SaaS、WhatsApp Meta 审核卡壳、sidekiq OOM exit 137 + 换裸 PG 坏启动）；版本说明：钉 v4.20.3-ce（2026-12-02，19 项安全修复 + message_type API 变化 + Ruby 3.4.13），留上一版镜像 7 天；边界：SSO/SAML/SLA/审计/Captain AI/voice = 付费档（Premium $19 / Enterprise $99 每坐席/月），呼叫中心 → 托管，<50 会话/月 → 共享邮箱，HIPAA/99.9 → 托管 SaaS。RAM-before-cores。"
---

# $16,500/年 → $600/年：Chatwoot 在 VPS 上自建全渠道客服，替代 Zendesk/Intercom

前几轮把日历（Cal.com）、知识库（Docmost）、项目管理（OpenProject）、GPU 推理（vLLM）都放上 VPS 了，这次把**客服**这一环补齐：**Chatwoot = 全渠道收件箱 + 工单 + 帮助中心 + 群发**，一个 4 容器 docker compose 跑在 4C8G 上，坐席数不花钱。

先说清楚这篇文章解决什么、不解决什么：

- **解决**：多坐席共享收件箱（Web widget + 邮件 + WhatsApp/Telegram/Instagram/Facebook/LINE），自动化规则/宏/常用回复/活动群发，完整 REST API + Webhook（可以接你已有的 n8n/vLLM 栈），坐席数量无上限、不按坐席计费；
- **不解决**：电话 IVR 呼叫中心、SSO/SAML、SLA 策略、审计日志、Captain AI（这些都是 Chatwoot 付费 Enterprise 特性），99.9 SLA/HIPAA 合规——看"边界"一节。

## 一、成本账：10 坐席 + 600 AI 解决/月

场景：10 个坐席，月 1,000 通会话，其中 600 通由 AI 自动解决（工单分诊/常见问答）。2026-11-03 官方页价格（年付，约数，以官网为准）：

| 方案 | 坐席费 | AI 计费 | 月合计 | 年合计 |
|------|:---:|:---:|:---:|:---:|
| Zendesk Suite Team（聊天+邮件+知识库） | 10 × $55 = $550 | 每坐席含 5 次，(600−50) × $1.50 = $825 | **$1,375** | **$16,500** |
| Intercom Essential + Fin | 10 × $29 = $290 | 600 × $0.99 = $594 | $884 | $10,608 |
| Intercom Advanced + Fin | 10 × $85 = $850 | + $594 | $1,444 | $17,328 |
| Chatwoot Cloud Business | 10 × $39 = $390 | — | $390 | $4,680 |
| **自建 CE（独立 4C8G 机）** | $0 | vLLM 1.2M token ≈ $0.2-0.4 | **~$50** | **~$600** |

自建总账：4C8G VPS（$40-60/月；如果 n8n/vLLM 那套栈已经在那台机器上，边际成本 $0）+ AI 分诊 600 通 × ~2k token = 1.2M token，走自建 vLLM ≈ $0.2-0.4/月（[昨天 vLLM 那篇](/posts/vps-vllm-selfhosted-llm-inference-api) 的 $0.17-0.35/M 口径）→ **约 $600/年 vs Zendesk $16,500/年，省 96%**。而且 SaaS 的 AI 是"每解决一通 $1-2"，量越大越贵；自建是"边际 ~$0.0002/通"，已经包含在 GPU/算力账单里。

一个 2026 年的直接催化剂：**2026-07-16 Chatwoot Cloud 把 API/Webhook 从免费档砍掉了**（官方公告：免费版 Hacker 档 = 2 坐席 / 500 会话/月 / 30 天数据保留 / 无 API，理由是免费档 API 被规模化刷 spam 拖垮基础设施）。如果你现在跑在 Cloud 免费档、集成已经开始 403，这篇就是迁移路径；Cloud 付费档 $19-99/坐席/月，自建付费档 Premium $19 / Enterprise $99 每坐席/月——**CE 版 API/Webhook 永远全开**。

关键判断（RAM-before-cores，与 Dify/OpenProject 系列同一口径）：**先定日会话量 → 定 RAM，再定渠道数和 CPU，最后看价格**。官方口径：4GB = 支撑 10k 会话/天（必须下限），8GB = 20k/天；升级时另加 1GB swap（迁移会额外起一个 Rails 进程）。

## 二、为什么是 Chatwoot

四个理由，都直接省钱或避坑：

1. **MIT 许可 + API 全开**：仓库 `enterprise/` 目录单独商用许可，Community Edition 镜像（`-ce` tag）只含 MIT 代码；live chat、邮件、共享收件箱、自动化、宏、常用回复、帮助中心、REST API、Webhook 全部免费无坐席上限；
2. **全渠道一个仪表盘**：Web widget（Candybar）、邮件（IMAP/SMTP 任意邮箱）、WhatsApp（Meta Cloud API）、Telegram、Instagram、Facebook Messenger、LINE、SMS/Voice（Twilio）；坐席间轮询/优先级分配、联系人与公司档案、CSAT 调查；
3. **数据主权 + 可编排**：会话/联系人/附件全在自己机器上，能直接喂给已有的 Dify/RAG/LLM 栈做知识检索；Webhook 事件接 [n8n](/posts/n8n-ai-automation-workflows) 替代 Intercom/Zapier 的按会话收费；
4. **轻量**：4 个容器，实测 4GB 机空闲 ~1.1GB（rails ~400M / sidekiq ~500M / pgvector ~70M / redis ~10M），2 vCPU 跑 9 msg/s 时 p95 0.17s（2026-10 社区实验室数据，口径供参考）。

## 三、30 分钟部署：docker compose 4 容器 + Caddy 边缘

假设：4C8G VPS（4GB 是下限，2GB 只能试验），Docker ≥24，Caddy 反代（[Stalwart 那篇](/posts/vps-stalwart-selfhosted-mail-server) 同款边缘）。

```bash
# 1) 拉钉版本 compose + .env 模板（v4.20.3 = 2026-12-02 最新 release）
mkdir -p /opt/chatwoot && cd /opt/chatwoot
wget -O docker-compose.yaml https://raw.githubusercontent.com/chatwoot/chatwoot/v4.20.3/docker-compose.production.yaml
wget -O .env https://raw.githubusercontent.com/chatwoot/chatwoot/v4.20.3/.env.example

# 2) 官方 compose 默认是 latest（含 enterprise/ 目录）→ 换成钉版 CE 镜像
sed -i 's|chatwoot/chatwoot:latest|chatwoot/chatwoot:v4.20.3-ce|' docker-compose.yaml
# 给各 service 加 cgroup 硬顶（4C8G 口径）：
#   rails:    mem_limit: 2G
#   sidekiq:  mem_limit: 1500M
#   postgres: mem_limit: 1G
#   redis:    mem_limit: 512M

# 3) .env 关键字段
#   SECRET_KEY_BASE=$(openssl rand -hex 64)   # 会话/加密主密钥，当私钥管，永不外泄
#   POSTGRES_PASSWORD / REDIS_PASSWORD: 长随机串（redis 容器以 --requirepass 起）
#   FRONTEND_URL=https://support.example.com  # widget 公网 HTTPS 地址，错了 WS 静默失联
#   FORCE_SSL=true
#   ENABLE_ACCOUNT_SIGNUP=false               # 保持关，坐席走管理员手动加
#   DISABLE_TELEMETRY=true                    # 关掉给官方的使用统计
#   ACTIVE_STORAGE_SERVICE=local               # 附件落本地卷，备份好打
#   SMTP_ADDRESS / SMTP_USERNAME / SMTP_PASSWORD: 发件邮箱（可用 Stalwart 子域）

# 4) 起数据层 + 初始化 DB（必须 pgvector/pgvector:pg16，别换裸 postgres）
docker compose up -d postgres redis
docker compose exec -T rails bundle exec rails db:chatwoot_prepare

# 5) 起全部（3000/5432/6379 只绑回环，Caddy 做公网边缘）
docker compose up -d

# 6) Caddyfile
#   support.example.com {
#     reverse_proxy 127.0.0.1:3000
#     header - Server
#   }

# 7) 冒烟
curl -sI https://support.example.com/app | head -1      # 200/302
curl -s https://support.example.com/widget.js | head -c 120
```

widget 一行嵌入产品站 `<head>`：

```html
<script type="text/javascript" async
  src="https://support.example.com/widget.js"></script>
```

首次登录 `https://support.example.com/app` 建 workspace + 管理员，手动加 10 个坐席；邮件渠道接已有邮箱；WhatsApp 渠道需要 Meta app + 号码注册 + 模板审核（坑 4）。

**2C4G 轻量档**：app 1.5G / sidekiq 1G / postgres 512M / redis 256M + 1GB swap，日会话量 ~2,000 以内可撑；邮件突发 OOM（exit 137）就上 8G。

## 四、3 告警 + 备份与月度演练

Kuma/Healthchecks 跑在你惯用的监控 VPS 上（[Uptime Kuma](/posts/vps-uptime-kuma-monitoring)、[Healthchecks](/posts/vps-healthchecks-selfhosted-cron-monitoring) 那两篇的现成组件）：

1. **Kuma HTTP**：`https://support.example.com/app` critical——仪表盘挂了立刻知道；
2. **磁盘 + worker 内存**（宿主机 cron 每 15min）：`/opt/chatwoot` 与 `storage_data` 卷 >80% critical（附件只增不减，这是第一个静默杀手）；`docker stats --no-trunc` 看 sidekiq MEMUSAGE 接近 cgroup 上限 ×0.9 → 页面告警（此时 job 已经开始堆积了）；
3. **Healthchecks 死信**：夜间备份 job 26h 不 ping 触发。

备份面很薄，但要全：

- **DB**：夜间 `docker compose exec -T postgres pg_dump -Fc chatwoot`（会话/联系人/收件箱/自动化规则全在库里）；
- **附件卷**：`docker run --rm -v chatwoot_storage_data:/data -v /root/backup:/backup alpine tar czf /backup/chatwoot-storage.tgz -C /data .` 进同一个 restic 仓库；
- **.env**：SECRET_KEY_BASE + SMTP + FB/IG/Twilio/WhatsApp 渠道凭据进同一仓库（restic 端到端加密）或你的 Vault（[Vault 那篇](/posts/vps-vault-selfhosted-secrets-management)）；
- restic → R2（$0 egress，[tar 备份管线那篇](/posts/vps-tar-backup-pipeline-r2) 同款），保留 35 天；
- **月度演练**：干净机（或本地 Docker）pgvector/pg16 恢复 + 同一 .env 起 rails + widget/API 冒烟——登录失败就是 SECRET_KEY_BASE 对不上（主密钥丢 = 全部会话与加密渠道凭据变孤儿，和 Cal.com 的 CALENDSO_ENCRYPTION_KEY 同型事故）。

## 五、5 个坑

1. **官方 compose 默认 `latest`（非-ce 镜像）= 容器里带着 enterprise/ 目录**。`chatwoot/chatwoot:v4.20.3` / `latest` 镜像含 `enterprise/` 代码（单独商用许可）：没有订阅就在生产里启用 Captain AI/审计日志/SSO = 许可违规，`latest` 还顺带漂移。钉 `v4.20.3-ce`（纯 MIT），升级前读 changelog（v4.20.3 = 19 项应用安全修复 + API 破坏性变化：建消息必须传 `message_type` 名字）。
2. **API/Webhook 是真正的公网攻击面**。完整 API 是它的价值（也是 Cloud 免费档 7 月砍 API 的原因），但 API key 泄露 = 任何人可读写你的会话和联系人：key 按坐席/集成分发并定期轮换、Webhook 校验 HMAC 签名、别把 key 写进前端 JS 或仓库。
3. **`ENABLE_ACCOUNT_SIGNUP` 翻回 true = 免费多租户 SaaS**。.env.example 默认 false（正确）；很多教程图省事翻回 true → 找到域名的人都能注册坐席账号进共享收件箱（NATS 8222、NocoDB 8080 同款事故族）。保持关，坐席走管理员手动加。
4. **WhatsApp 渠道是最容易卡住的**。Meta Cloud API 要企业验证 + 号码注册 + 模板审核，个人号不能用；很多"Chatwoot 挂了"其实是"WhatsApp 渠道没审下来"。先上 widget + 邮件（30 分钟可用），Meta 审过了再注册专用号；想省掉这关就把 WhatsApp 移出 SLA 范围。
5. **Sidekiq OOM + 裸 Postgres 替换**。worker 在邮件突发/报表 job 下 >1GB（2GB 机 exit 137，通知/邮件/Webhook 静默堆积，Kuma 还是 200）；把 `pgvector/pgvector:pg16` 换成裸 postgres 或 PG17 = 启动报 `extension "vector" not available`。cgroup 硬顶 + 升级 1GB swap + 钉镜像版本，三件缺一不可。

## 六、版本与边界

**版本说明**：钉 `chatwoot/chatwoot:v4.20.3-ce`（2026-12-02 release；升级前读 changelog：安全修复项、Ruby 3.4.13、`message_type` API 变化），`pgvector/pgvector:pg16` + `redis:alpine` 跟 compose 走并钉 tag，保留上一版镜像 7 天，升级前先打 DB dump。

**边界**（超过任一条就换方案）：

- 要 SSO/SAML、SLA 策略、审计日志、Captain AI、自定义角色/品牌 → Chatwoot 付费自建档（Premium $19/坐席/月，Enterprise $99/坐席/月）或 Cloud Business（$39/坐席/月，含 API）；
- 电话/VoIP 呼叫中心（IVR 树、话务排队）→ 托管联络中心（Zendesk voice 档）；Chatwoot 的 voice 也是 Enterprise 特性；
- <50 会话/月或一人团队 → 共享邮箱 + 过滤器够用（或 Cloud Hacker 免费档：2 坐席 / 500 会话/月），别起服务；
- HIPAA / 99.9 SLA / 合规审计 → 托管 SaaS（Intercom Expert $132/坐席/月含 HIPAA 支持，Zendesk Suite Professional/Enterprise 走销售报价）；
- **RAM-before-cores**：先定日会话量（4GB=10k/天、8GB=20k/天），再看渠道数与 CPU，最后才看价格——顺序反了就会买到"能起但 worker 忙起来 OOM"的机器。

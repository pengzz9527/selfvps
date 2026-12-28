---
title: "$2,520-12,600/年 → ~$100/年：VPS 自托管 GoAlert 开源值班呼叫系统，替代 PagerDuty 按人头税 + 事件配额 + 平台年付，2C4G 单机覆盖 10-50 人轮班升级，省 96-99%"
date: 2026-12-28T10:20:00+08:00
lastmod: 2026-12-28T10:20:00+08:00
slug: vps-goalert-selfhosted-pagerduty-alternative
tags:
  - "goalert"
  - "pagerduty-alternative"
  - "opsgenie-alternative"
  - "on-call"
  - "alerting"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-goalert-selfhosted-pagerduty-alternative/featured.png
description: "GoAlert（target/goalert，Apache-2.0，单个 Go 二进制 + Postgres，值班轮班 + 自动升级 + 短信/语音/推送通知）是 Grafana OnCall OSS 2026-03 归档后唯一仍在活跃维护的主流开源呼叫系统，在 2C4G VPS 上 $0 许可替代 PagerDuty/Opsgenie 按人头税：PagerDuty 2026-12 牌价（pagerduty.com/pricing，第三方 2026-12-09 快照；2026-11-03 起页面改过两次，引用先核对日期：Free $0 但 5 人/100 条短信每月封顶，Professional $21/人/月年付（10 人 $2,520/年、50 人 $12,600/年，噪声削减/AI 附加组件无公开价），PD Reliability Platform 只按年预付卖：Starter $2,800/年（5 席限时 10 席、5,000 事件）、Essential $12,000/年（25 席）、Plus $48,000/年（50 席），事件计费 = 每个被接受的 trigger/resolve 都算（含重复重发），超配额按未公开的 credit 计价且年底过期；Opsgenie 2025-06-04 停止销售（legacy Standard $19.95/人/月年付，Atlassian 推 JSM Premium ~$53.30/agent/月）——10 人团队自托管 = Hetzner 2C4G（~$80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $100/年全含，省 96-99%。30 分钟部署：docker compose 两容器（postgres:17 + goalert/goalert:v0.35.0，官方建议 PG 17+ 且需 pgcrypto 扩展，GOALERT_DB_URL / GOALERT_DATA_ENCRYPTION_KEY / GOALERT_PUBLIC_URL 三个环境变量，首个管理员用 goalert add-user --admin 创建，Caddy 自动 TLS；钉版本 v0.35.0（2026-09 发布，新增 multi-ack 多确认升级步骤 / 私有联系方式 / 数据库驱动 job 队列），发布节奏约一年一个大版本）。4 个诚实限制（短信/语音须自备 Twilio 账号、无免费通道、中国手机号短信需实名验证且质量不稳 → 先用邮件 + 移动端推送 + Slack；无原生 SAML/SCIM，企业 IdP 走 OIDC/Dex 桥，无用户目录同步；发布节奏约一年一大版本 + OSS 呼叫生态变薄（OnCall OSS 已归档）→ 钉版本、Apache-2.0 fork 无法律障碍；无内置公开状态页 / 无 AIOps，降噪在 Alertmanager 层做（group_by / inhibit / silence），状态页配 Uptime Kuma）。4 条团队路线（Prometheus Alertmanager webhook 直接指 GoAlert 服务端点、监控栈零改动原地迁移；Opsgenie 难民重排轮班与升级策略（10-50 人约 1-2 小时）；PagerDuty 用户停用 PD 事件通道、监控直连 GoAlert，状态页迁 Kuma；GoAlert + Uptime Kuma + healthchecks 三件套同放一台 2C4G，全含 ~$100/年）。边界：<10 人 / 无 24/7 值班 → PagerDuty Free（5 人 / 100 条短信每月）够用；>50 人 或 SAML SSO + SCIM + 审计合规（SOC2/HIPAA）+ 合同 SLA → PagerDuty Reliability Platform；要 AIOps 降噪 + AI 事故管理 → 留 PagerDuty；零运维不想养 PG/证书 → Grafana Cloud IRM / Better Stack。"
---

# $2,520-12,600/年 → ~$100/年：VPS 自托管 GoAlert 开源值班呼叫系统，替代 PagerDuty 按人头税 + 事件配额 + 平台年付，2C4G 单机覆盖 10-50 人轮班升级，省 96-99%

这个系列拆 SaaS 人头税拆到这里，轮到运维里最痛但最常被忽视的一笔——**值班呼叫（on-call paging）**。[Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 替掉了 Okta，[PostHog](/zh/post/vps-posthog-selfhosted-product-analytics-alternative/) 替掉了 Mixpanel，但 24/7 报警打给谁、打给团队、打给电话的那条链路，大多数团队还在付 PagerDuty：10 人 $2,520/年起，50 人 $12,600/年，而且 2026-10 起 PagerDuty 把按人头档位之上的产品全部改成**只按年预付**的 Reliability Platform 档位（$2,800-$48,000/年），事件还按"每个被接受的 trigger/resolve"计费——重复告警、维护窗口里的事件都算钱。与此同时开源阵营退场了两个：Atlassian Opsgenie 2025-06-04 停止销售，Grafana OnCall OSS 自托管版 2026-03 归档。剩下活跃的主流选择就是 GoAlert（target/goalert，Apache-2.0）——单个 Go 二进制 + Postgres，$0 许可，2C4G VPS 一台全含 ~$100/年。

## 一、算账：PagerDuty / Opsgenie 2026-12 牌价怎么收钱

场景：一个 10-50 人的产品/基础设施团队，有 24/7 on-call 轮班，现在付的是：

- **PagerDuty 2026-12 牌价**（pagerduty.com/pricing，第三方 2026-12-09 快照；**2026-11-03 起定价页改过两次，引用任何 PagerDuty 价格先核对页面日期**）：
  - **Free $0**：5 人封顶、1 个值班表、1 条升级策略、**100 条短信/语音每月**、3 个月历史
  - **Professional $21/人/月（年付）/ $25（月付）**：不限值班表、SSO、1 个外部状态页（250 订阅者）、1 年历史；**但噪声削减（AIOps）与 AI 功能（Advance）是附加组件且无公开价**（2026-10 曾标价 AIOps $699/月起、Advance $415/月起，现已撤价）；10 人 = **$2,520/年**，50 人 = **$12,600/年**
  - **PD Reliability Platform（2026-10 起取代原 Business/Enterprise，只按年预付、无月付）**：
    - Starter **$2,800/年**：5 席（限时赠至 10 席）、5,000 事件/年、1,000 次 AI 动作
    - Essential **$12,000/年**：25 席、25,000 事件/年、5,000 次 AI 动作，Expert Services 起价必配
    - Plus **$48,000/年**：50 席、150,000 事件/年、16,000 次 AI 动作
    - Ultimate 报价制（500 席）
  - **事件计费口径**（产品条款原文）：每个被接受处理的事件都算——包括重复 trigger、已解决告警的 resolve、被去重/抑制/规则丢弃的事件、维护窗口里的事件。一条告警触发 + 恢复 = 至少 2 事件；告警未恢复每重发一次 = 再多 1 事件。超配额按"credit"计价（未公开、按量分档），且**每年未用完的配额作废**
- **Opsgenie 2026-12 现状**：Atlassian 2025-06-04 起**停止销售**（现有客户续费迁移窗口），官方推 Jira Service Management（Premium 起 ~$53.30/agent/月，2026 第三方快照）；legacy 牌价（1-25 人档）Essentials $9.45 / Standard **$19.95** / Enterprise $31.90 每人每月（年付，月付 +$2-2.25）——10 人 Standard = $2,394/年，现在要"迁移"的话，多数团队被推向 JSM 或 PagerDuty，单价直接翻倍

算账（Professional 年付 / Opsgenie legacy 年付 × 人数 × 12 vs 自托管）：

| 团队规模 | PagerDuty Professional | PagerDuty Platform（对应档位） | Opsgenie Standard（legacy） | 自托管 GoAlert（全含） |
|---|---|---|---|---|
| 10 人 | **$2,520/年** | Starter $2,800/年（5 席，限时 10 席） | $2,394/年 | **~$100/年** |
| 20 人 | $5,040/年 | Essential $12,000/年（25 席） | $4,788/年 | **~$100/年** |
| 50 人 | **$12,600/年** | Plus $48,000/年（50 席） | $11,970/年 | **~$100/年** |

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner 2C4G VPS（~$80/年）**：GoAlert 硬依赖只有一个——Postgres。单个 Go 二进制跑引擎 + Web + API，2C4G 上 10-50 人规模的轮班/升级/通知富余（官方 1C2G 起可跑）；Postgres 同机或同 VPS 容器化
- **R2 备份 ~$8/年**：每日 `pg_dump` 加密上传
- **域名 ~$15/年**：oncall.example.com 一条 A 记录
- **可选 Twilio**（短信/语音）：美国境内短信 ~$0.008/条、语音 ~$0.01/分钟（2026 牌价，国际目的地更高；中国手机号走 Twilio 需实名验证、到达率质量不稳）——重度短信/语音的小团队通常 <$200/年；只用邮件 + 移动端推送 + Slack 则 $0

**合计 ≈ $100/年 → 10 人省 96%（$2,520→$100），50 人省 99%（$12,600→$100）**。人数从 10 涨到 50，PagerDuty 账单 ×5，自托管账单不动——值班呼叫是纯粹的"人数线性计价"业务，档位合同 + 事件配额双重叠加在这里最不合理。

## 二、GoAlert 是什么：Apache-2.0 的开源值班呼叫系统

- **target/goalert，Apache-2.0**（原 HashiCorp 项目，现由 Target 工程团队维护；最新版 **v0.35.0，2026-09 发布**：multi-ack 多确认升级步骤、私有联系方式、升级策略告警视图、富化 webhook 载荷、数据库驱动 job 队列；源码构建需 Go 1.26）。Apache-2.0 意味着 fork/商用/闭源集成都没有 copyleft 义务——与 Plane 的 AGPL 不同，这一点对"内部工具"更友好
- **单一 Go 二进制 + Postgres**：官方 Docker Hub 镜像 `goalert/goalert`（含 `goalert/demo` 演示镜像，admin/admin123 开箱测试集成）；硬依赖只有 PG（官方建议 PG 17+，需 `pgcrypto` 扩展）；可选 `--api-only` 多实例（1 引擎 + N API，跨可用区容灾），原生 DB switchover（官方 DR 切换指南）
- **轮班（Rotation）**：自定义周期（时/天/周/任意时长），override 代班、**临时排班（带覆盖空洞检测，v0.35 起排班有空洞会报错并允许显式确认跳过）**，iCal 订阅流（Google/Outlook 日历同步），值班者 App 内一键代班
- **升级策略（Escalation Policy）**：多级链（服务 → 轮班 → 个人/团队），每级可配升级窗口与确认窗口；**v0.35 新增 multi-ack 步骤**——该级被触发的每个人都必须**逐个确认**才停止通知（主备双岗、onboarding 影子跟岗、大故障"全组值班"场景；默认关闭，逐级 opt-in）
- **通知通道**：邮件（SMTP 出站）、短信 + 语音电话（**自备 Twilio 账号**，支持 Messaging Service SID，语音菜单可确认/转接）、**官方移动端 App（iOS/Android）推送**（App 指向自托管实例地址）、Slack 交互消息（告警消息带 确认/升级/关闭 按钮）、webhook
- **告警入口**：每个服务一个 webhook 端点（`/api/v2/integrations/webhook/<ServiceKey>`）、内置 SMTP 收件（`--smtp-listen` 9025 + MX 记录，`alert@example.com` 直接建告警）、Mailgun webhook；**告警打包（message bundling，默认开启）**——同一服务短时间多告警合并成一条消息
- **心跳（Heartbeat）**：dead man's switch——外部监控自身（Prometheus/Grafana 挂了没人报警的场景）定期发心跳，超时触发呼叫
- **SLA**：每服务可配响应/解决目标 SLA + 月度 SLA 报告，on-call 复盘直接用
- **管理面**：REST + GraphQL Admin API（自动化建用户/服务/策略），审计日志，基础认证 + TOTP 双因子，GitHub OAuth / OIDC（Dex 可桥接 SAML/LDAP 等任意 IdP）

**生态位提醒**：2025-06 Opsgenie 停售、2026-03 Grafana OnCall OSS 归档（Grafana IRM 转纯商用），主流开源 pager 阵营基本就剩 GoAlert（另有 OneUptime 等偏事故管理的社区版）。选 GoAlert 不是"最优对比"出来的，是"还活着的主流开源选项"——这本身是 4 个诚实限制之一（下文）。

## 三、30 分钟部署：2C4G 单机 + Postgres

前提：Hetzner 2C4G（或同档），Docker + docker compose，Caddy（或 Nginx），域名 oncall.example.com。

**1. 目录与环境变量**

```bash
mkdir -p /opt/goalert && cd /opt/goalert
cat > .env <<EOF
GOALERT_PG_PASS=<32 位随机串>
GOALERT_ENC_KEY=<32 位随机串>
EOF
```

**2. compose（两容器，钉版本 v0.35.0）**

```yaml
# /opt/goalert/docker-compose.yml
services:
  postgres:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: goalert
      POSTGRES_USER: goalert
      POSTGRES_PASSWORD: ${GOALERT_PG_PASS}
    volumes:
      - pgdata:/var/lib/postgresql/data
  goalert:
    image: goalert/goalert:v0.35.0   # 钉版本，勿用 latest
    restart: unless-stopped
    depends_on: [postgres]
    environment:
      GOALERT_DB_URL: postgres://goalert:***@postgres:5432/goalert
      GOALERT_PUBLIC_URL: https://oncall.example.com
      GOALERT_DATA_ENCRYPTION_KEY: ${GOALERT_ENC_KEY}
    ports:
      - "127.0.0.1:8081:8081"        # 只绑本机，TLS 交给 Caddy
volumes:
  pgdata:
```

> Postgres 首次初始化后需启用 `pgcrypto`（GoAlert 首启会尝试自建该扩展，但需要高权限；用 superuser 初始化的库一般自动成功）：
> `docker compose exec postgres psql -U goalert -d goalert -c "CREATE EXTENSION IF NOT EXISTS pgcrypto;"`

**3. 首个管理员**（必须在容器外/内执行一次，之后走 UI 开 SSO/OIDC 并关基本认证）

```bash
docker compose exec goalert goalert add-user \
  --db-url "postgres://goalert:***@postgres:5432/goalert" \
  --admin --user admin --email admin@example.com
# 交互输入密码
```

**4. TLS（Caddyfile）**

```
oncall.example.com {
    reverse_proxy 127.0.0.1:8081
}
```

`curl https://oncall.example.com/healthz` 看到 200 即部署完成。整台 VPS 内存占用 ~300-500MB。

**5. 每日备份（pg_dump → R2）**

```bash
# /etc/cron.d/goalert-backup
0 3 * * * root cd /opt/goalert && docker compose exec -T postgres \
  pg_dump -Fc goalert | rclone rcat r2:backup/goalert/goalert-$(date +\%F).pgdump
```

**6. 短信/语音（可选，Admin → Twilio 段）**：填入自有 Twilio Account SID/Token（可选 Messaging Service SID），然后在用户资料的 Contact Methods 里加 SMS/Voice 通道。不想碰 Twilio 就只用 邮件 + 移动端推送 + Slack，$0 通道成本。

## 四、接进监控栈：Alertmanager 一条 webhook 的事

**Prometheus Alertmanager**（官方文档即带模板）：

```yaml
# /etc/prometheus/alertmanager.yml
route:
  group_by: [service, alertname]
  group_wait: 60s
  group_interval: 5m
  repeat_interval: 4h
  receiver: goalert
receivers:
  - name: goalert
    webhook_configs:
      - url: https://oncall.example.com/api/v2/integrations/webhook/<ServiceKey>
        send_resolved: true
inhibit_rules:
  - source_matchers: [severity="critical"]
    target_matchers: [severity="warning"]
    equal: [service]
```

- **降噪在 Alertmanager 做，不在 pager 做**：`group_by`（同服务同告名合并）、`inhibit`（critical 压 warning）、`silence`（维护窗口）——这正是 PagerDuty 要收 AIOps 附加费的"噪声削减"，在开源自托管栈里是监控层配置的事，$0
- **邮件入口**：不想改监控的，GoAlert 内置 SMTP 收件——加 `--smtp-listen=0.0.0.0:9025 --email-integration-domain=alerts.example.com` 并配 MX 记录，`oncall@alerts.example.com` 发邮件即建告警；或走 Mailgun webhook（`/api/v2/mailgun/incoming`）
- **心跳兜底**：Prometheus 自己挂了 → Uptime Kuma / healthchecks 从外部打 GoAlert 服务的心跳端点，pager 自身也有 dead man's switch
- **SLA 复盘**：服务页配目标响应/解决 SLA，月度报告直接出"哪个服务违约、哪级升级最长"

## 五、4 个诚实限制

1. **短信/语音没有免费通道**：GoAlert 的 SMS/voice 走**你自备的 Twilio 账号**（$0 的是软件，不是通信费）。美国号短信 ~$0.008/条没问题；**中国手机号经 Twilio 发送需实名验证、到达率与质量不稳定**——国内团队务实路线 = 邮件 + 移动端 App 推送（官方 iOS/Android 应用）+ Slack/钉钉（webhook 转发）为主，短信/语音只留给核心 on-call 的 P0 升级级
2. **无原生 SAML/SCIM，无用户目录同步**：企业 IdP 走 OIDC（官方支持 GitHub OAuth/OIDC，SAML/LDAP 用 Dex 桥接）；用户创建靠管理员 `add-user` 或开"新用户自注册"——没有目录自动同步，人员流动靠手工。这是 10-50 人内部团队可接受的，>50 人 + 强合规就不行（见边界）
3. **发布节奏慢 + OSS pager 生态在变薄**：v0.34.1 → v0.35.0 隔了约一年（2026-09），维护方是 Target 工程团队的小组；Grafana OnCall OSS 已归档、Opsgenie 停售，开源 pager 备选面本来就窄。**对策**：钉版本 v0.35.0 部署、升级前 `pg_dump` + staging 演练（7 个新 migration 自动执行，含数据库触发器变更）、Apache-2.0 意味着任何时候 fork 继续演进都没有法律障碍
4. **无内置公开状态页、无 AIOps**：PagerDuty Professional 自带 1 个状态页（250 订阅者）、Platform 带私有状态页 + AIOps 降噪——GoAlert 都没有。状态页配 [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring-status-page/)（同 VPS 第 3 个容器），降噪配 Alertmanager（上文），功能等价、成本 $0

## 六、4 条团队路线

1. **Prometheus/Alertmanager 生态（最顺）**：监控栈零改动，Alertmanager 的 `webhook_configs` 从 PagerDuty 端点改指 GoAlert 服务 webhook（3 行配置），历史事件不用迁移——pager 只存"当前/近期"状态，历史价值在 Prometheus 侧。轮班与升级策略照 UI 重排（10-50 人规模约 1-2 小时）
2. **Opsgenie 难民（2025-06 停售后）**：Atlassian 官方迁移路径是 JSM（Premium ~$53.30/agent/月，比 legacy Standard 贵 ~2.7 倍）；自托管路线 = 把各监控工具的事件通道从 Opsgenie API key 换成 GoAlert 服务 webhook，轮班/代班/升级策略 1-2 小时重排，历史工单留在 JSM/Confluence 即可
3. **PagerDuty 迁移**：事件侧直接停发 PD（监控改指 GoAlert）；PD 状态页迁 Uptime Kuma；PD 事件 API 的历史数据按需导出存档。注意 PD 的 AIOps 降噪能力**不要假设 GoAlert 原生替代**——用 Alertmanager 规则层等价实现（group_by/inhibit/silence + 维护窗口静默）
4. **全栈合璧（最省钱）**：一台 2C4G 三件套——GoAlert（呼叫）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring-status-page/)（状态页 + 外部心跳）+ [healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/)（cron 死信），加上本系列已有的 [VictoriaMetrics](/zh/post/vps-victoriametrics-selfhosted-metrics-store/)、[SigNoz](/zh/post/vps-signoz-selfhosted-apm-datadog-replacement/)，整条可观测 + 值班链路 $0 许可，账单只剩 VPS + R2 + 域名 ≈ $100/年

## 边界

- **<10 人 / 无 24/7 on-call** → PagerDuty Free（5 人、100 条短信/月）够用，别自托管：维护 Postgres + 证书 + 实例的隐性成本 > 软件费
- **>50 人，或 SAML SSO + SCIM + 审计合规（SOC2/HIPAA）+ 合同 SLA** → PagerDuty Reliability Platform（Essential/Plus），自托管扛不住合规面
- **要 AIOps 噪声削减 + AI 事故管理（自动摘要/行动建议）** → 留 PagerDuty Platform（AI 动作按配额计），GoAlert 是 pager 不是 AIOps
- **零运维诉求（不想养 PG/证书/实例，哪怕 $80/年）** → Grafana Cloud IRM / Better Stack 的免费起步档，或接受 PagerDuty 账单

**一句话**：值班呼叫是"人数线性计价 + 事件重复计费 + 年预付"三重叠加的 SaaS，GoAlert 用 2C4G 一台 VPS 把它打回 ~$100/年——代价是短信通道自备 Twilio、合规面自负；10-50 人内部团队、Prometheus/Alertmanager 栈、没有强合规诉求，就是最划算的组合。

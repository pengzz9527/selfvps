---
title: "$3,240/年 → ~$480/年：VPS 自托管 PostHog 开源产品分析平台，替代 Mixpanel/Amplitude 按事件计费，事件流 + 会话回放 + 特性开关 + A/B 实验全部自有"
date: 2026-12-21T10:20:00+08:00
lastmod: 2026-12-21T10:20:00+08:00
slug: vps-posthog-selfhosted-product-analytics-alternative
tags:
  - "posthog"
  - "product-analytics"
  - "session-replay"
  - "feature-flags"
  - "ab-testing"
  - "selfhosted"
  - "docker"
  - "clickhouse"
draft: false
image: /images/posts/vps-posthog-selfhosted-product-analytics-alternative/featured.png
description: "PostHog（PostHog/posthog，核心 MIT 许可，~35 容器 hobby 栈，2026-12-21 用官方 deploy-hobby 脚本 + latest 镜像部署，无 tag 发布无 CVE）= 开源产品分析套件：事件漏斗/留存/路径/分群（ClickHouse 存事件流、直接跑 SQL）+ 会话回放 + 特性开关 + A/B 实验 + 问卷（Formbricks 系）+ 错误跟踪 + 数据仓库。4C16G VPS ≈ $40/月（$480/年）替代 Mixpanel Growth（3M 事件/月 年付 $270/月 = $3,240/年）、Amplitude Plus（3M 事件/月 ≈ $900/年）、PostHog Cloud 识别事件（≈ $4,224/年），省 47–89%，且成本与事件量完全解耦。官方 hobby 口径 ~10 万事件/月上限，16GB 机器实测空闲 15GB+，百万事件/月以上建议 32GB。5 坑（无版本号无 CVE，升级前必备份 Postgres+ClickHouse；内存是第一硬约束，OOM 先杀 ClickHouse；10 万事件/月官方口径是上限别承诺 SLA；回放让你自己成为数据控制者，敏感输入必须打码；双数据源 Postgres+ClickHouse 只备一个就丢一半）。边界：≤1M 事件/月 → Mixpanel/PostHog Free（Amplitude Free 覆盖 2M）不必开服务；要 DPA/SSO/SLA → SaaS；>20M 事件/月 → Mixpanel Enterprise/Amplitude Growth 报价制。"
---

# $3,240/年 → ~$480/年：VPS 自托管 PostHog 开源产品分析平台，替代 Mixpanel/Amplitude 按事件计费，事件流 + 会话回放 + 特性开关 + A/B 实验全部自有

这个系列此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名、[Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM、[Appsmith](/zh/post/vps-appsmith-selfhosted-retool-alternative/) 的内部工具、[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 的 CRM、[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/) 的数据同步、[Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/) 的错误监控、[Postiz](/zh/post/vps-postiz-selfhosted-social-scheduler-alternative/) 的社媒排期、[Lago](/zh/post/vps-lago-selfhosted-usage-billing-alternative/) 的用量计费、[Fider](/zh/post/vps-fider-selfhosted-feedback-roadmap-alternative/) 的用户反馈与路线投票全部搬到了自有机房。还有一张账单藏在增长团队里，抽税方式最"干净"——**按事件量（events）计量**：每一个页面浏览、点击、注册、支付事件都在计费表上。Mixpanel 免费档 1M 事件/月，超出进 Growth 档（1.5M 档 $100/月 年付起，3M 档 $270/月）；Amplitude 免费档 2M 事件/月，10M 事件/月年付 $576/月；连 PostHog 自己的云版也按事件阶梯收费。下一节先算账，然后让 PostHog 开源版把整套"事件流 + 回放 + 开关 + 实验"能力 $0 许可落地在自己的 4C16G VPS 上。

## 一、算账：5 人团队 + 3M 事件/月在 SaaS 上花多少

场景：产品团队 5 人，一个 SaaS 产品，**3M 事件/月（≈10 万事件/天）、2 万 MAU**。2026-12 牌价：

| 方案 | 牌价 | 年化 |
|------|------|------|
| Mixpanel Growth | 3M 事件/月档 年付 $270/月 | **$3,240** |
| Mixpanel Free | $0（上限 1M 事件/月） | 超 1M 即进 Growth |
| Amplitude Plus | 3M 事件/月 ≈ $900/年（厂商年付 chart） | **$900** |
| PostHog Cloud（识别事件） | 3M ≈ $352/月（1M 免费 + 1M×$198 + 1M×$69.7） | **$4,224**（匿名事件口径 ≈ $1,012/年） |
| PostHog 自托管 | 4C16G VPS ≈ $40/月 + 域名/SSL $0 | **~$480** |

几个关键数字：

- **Mixpanel 按事件阶梯计费**：1M/月免费 → Growth 1.5M $100/月 → 2M $185/月 → 3M $270/月 → 5M $438/月 → 10M $840/月 → 20M $1,635/月（均为年付价，月付约为 1.4 倍；20M 以上 Enterprise 报价制）。事件发得越多，档越贵，没有"买断"。
- **Amplitude 免费档最大气（2M 事件/月）**，但 Plus 档是阶梯报价：10M 事件/月 年付 $576/月（月付 $720/月），超 70M 事件/月或 70 万 MTU → Growth 报价制，中小团队基本看不到价格。
- **PostHog Cloud 也按事件计费（但没有席位费）**：前 1M/月免费；超出后 1–2M $50/M、2–15M $34.3/M（匿名事件价）；开"识别事件"（identified，用户档案关联）另加 $198/M（1–2M 档）、$69.7/M（2–15M 档）——产品分析场景基本都要识别用户，3M 事件/月 ≈ $352/月。
- **PostHog 自托管**：VPS $480/年，许可永久 $0（核心 MIT）。对 Mixpanel 省 **85%**，对 Amplitude Plus 省 **47%**，对 PostHog Cloud（识别事件口径）省 **89%**；且成本与事件量**完全解耦**——3M 事件/月和 5M 事件/月，账单一样。

## 二、PostHog 是什么，能不能替代

PostHog（[PostHog/posthog](https://github.com/PostHog/posthog)，YC S20，2020 年开源，核心 **MIT** 许可，ee/ 企业目录单独许可）是一个"产品分析全家桶"：

- **事件分析**：漏斗 / 留存 / 路径 / 分群 / 仪表盘，事件流存 ClickHouse，可以直接对事件跑 SQL
- **会话回放（session replay）**：web + mobile 录屏回放用户真实操作，Elasticsearch 建索引检索
- **特性开关（feature flags）**：百分比放量、远程配置，自托管无请求量硬上限
- **实验（A/B 测试）**：假设配置 + 自动显著性，与 flags 打通
- **问卷（surveys）**：产品内问卷（Formbricks 系，PostHog 2023 年收购）
- **错误跟踪 + 日志**：异常捕获，与会话回放关联
- **数据仓库**：事件数据上直接 SQL 查询、导出、REST API + webhooks

Mixpanel 的核心能力（事件/漏斗/留存/flags/回放）与 Amplitude 的核心能力（事件/分群/行为分析）PostHog 自托管全覆盖；SaaS 多出来的是厂商 DPA、SSO、SLA、AI agent、数据管道附加件——自托管场景用不到。值得强调的一点：**会话回放是 PostHog 自托管最值钱的部分**——Mixpanel/Amplitude 的回放配额卡得很死（免费档 1 万条/月级别），PostHog 自托管没有回放条数硬上限，事件发多少录多少。

## 三、30 分钟部署：4C16G VPS + 官方 deploy-hobby 脚本

### 3.1 机器准备

- 4 vCPU / 16 GB / 30GB+ 磁盘 VPS（官方文档口径：4C16G；百万事件/月以上建议 32GB），**Ubuntu 24.04/26.04**（installer 只支持 Ubuntu）
- Docker Engine + Compose v2 插件
- 域名 A 记录 `analytics.yourdomain.com` → VPS IP，80/443 放行（栈内置 Caddy 自动 ACME，证书零管理）

### 3.2 安装（钉 commit）

PostHog **不发布 tag**：一切从 `master` 持续发进 `latest` 镜像——没有版本号、没有 CVE 公告、官方免责声明"不提供客户支持与保证"。生产必须钉具体 commit：

```bash
# 1. 官方一行流（交互：输入版本 + 域名）
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/posthog/posthog/HEAD/bin/deploy-hobby)"

# 2. 生产推荐：钉 commit 非交互
curl -fsSL https://raw.githubusercontent.com/posthog/posthog/HEAD/bin/deploy-hobby -o deploy-hobby
git clone https://github.com/PostHog/posthog /tmp/ph && cd /tmp/ph
SHA=$(git rev-parse HEAD)   # 记下这个 SHA，写入部署记录
bash deploy-hobby $SHA analytics.yourdomain.com
# 同时记录镜像 digest：docker image inspect posthog/posthog:latest
```

脚本在 `~/posthog-hobby/` 生成 ~35 个服务的 compose 栈并一键启动：Django web/worker、ClickHouse（事件流）、PostgreSQL（账户/flags/仪表盘定义）、Redis、Redpanda（Kafka 兼容队列）、Elasticsearch（回放检索）、Temporal（任务编排）、MinIO/SeaweedFS（录制存储）、headless Chromium（图表导出）、Caddy（80/443 入口）。实测 16GB 机器空闲即 15GB+ 内存占用，**8GB 只能当 installer 下限看，生产别用**。

### 3.3 回环与验证

hobby 栈自带 Caddy 边缘（80/443 直接对外，ACME 自动），不需要再套一层反代；如果机器上已有统一 Caddy/ACME 入口，可关掉内置 Caddy、把 80/443 让给外层。

验证四步：

1. `curl -I https://analytics.yourdomain.com` → 200
2. 首次访问 → 创建组织与账户（**第一个注册的账户是管理员**）
3. 新建项目 → 复制 snippet 部署到测试页 → `/-/events` 实时看到事件
4. `/flags` 建一个 flag、`/experiments` 跑一个 A/B、`/replay` 打开一条录制

产品端 snippet（自托管用你自己的域名，不是 app.posthog.com）：

```html
<script src="https://analytics.yourdomain.com/static/dist/array.js" defer></script>
<script>
  arrayJs.init('phc_<your-project-api-key>', {
    apiHost: 'https://analytics.yourdomain.com',
    personProfileFromId: true,   // 事件关联到识别用户（identified）
  });
</script>
```

## 四、监控 + 备份三件套（本系列标准）

```bash
# 1. Uptime Kuma 外网拨测：目标 https://analytics.yourdomain.com，期望 200，60s 间隔，连挂 3 次告警
# 2. 容器内健康：web 自带 /healthz（hobby compose 已挂 healthcheck）
# 3. 数据面健康：pg_isready + clickhouse-client ping（ClickHouse 是事件唯一数据源）
```

备份（**两个数据源，大头是 ClickHouse**）：

```bash
# /etc/cron.daily/posthog-backup
# Postgres：账户/flags/仪表盘定义（几十到几百 MB）
pg_dumpall -Fc -U postgres -f /var/backups/posthog/pg-$(date +%F).dump
# ClickHouse：全部事件流（几百 MB 到 TB 级，大头；volume 名以 docker volume ls 为准）
docker run --rm -v posthog_clickhouse-backup:/backups \
  clickhouse-community/clickhouse-backup create daily --clean
# 录制（SeaweedFS/MinIO volume）+ 配置目录一并 rclone
rclone copy /var/backups/posthog/ r2:backups/posthog/
# 本地留 4 周日备 + 12 个月月备；R2 按生命周期规则删
```

恢复演练：新机器同布局 → `clickhouse-backup restore` + `pg_restore` → 核对仪表盘定义 / 事件总量 / flags 状态与生产一致。**季度做一次**，而不是"坏的时候才知道"。

## 五、五个坑

1. **无版本号、无 CVE、无 SLA**。官方定位"自托管是给 hobbyist 用的"；升级 = 拉新镜像 + 自动跑迁移，部分迁移不可逆。升级流程：`pg_dumpall` + ClickHouse 全量备份 → 读 changelog → 测试实例验证 → 生产换 commit。部署时记录 commit SHA + 镜像 digest，出事回退上一 commit，别裸跑 `latest`。
2. **内存是第一硬约束**。35+ 容器共享一台机器，Redpanda 单独预留 ~3GB，Elasticsearch 固定 256–512MB，16GB 机器空闲实测 15GB+；流量一起来 8GB 档必 OOM，**先被杀的是 ClickHouse**（所有事件查询超时 = 分析全停）。16GB 是下限，百万事件/月上 32GB；必要时给单容器 `deploy.resources.limits.memory` 封顶。
3. **官方口径 ~10 万事件/月上限**。hobby 单机"不做大扩展很难撑过几十万事件"；再往上要拆 ClickHouse 集群 / Redpanda 独立节点，是扩容工程。所以自托管 PostHog 的适用面是"百万–3M 事件/月、不想被事件计量抽税、数据要落在自己机器上"，不是"自托管能扛更大流量"。别对客户承诺 SLA——oncall 是你自己。
4. **回放开启那一刻，你自己就是数据控制者**。session replay 录的是 URL + 输入内容；用 SaaS 时这段合规责任在厂商 DPA 下，自托管后 GDPR / 境内数据规则的责任全在你。设回放保留期（别默认无限期）；SDK `maskTextFields` 打码敏感输入、capture 配置里 ignore 敏感选择器；密码 / 支付 / 健康数据页面直接关闭采集。
5. **双数据源，漏一个就丢一半**。Postgres 是应用态（账户/flags/仪表盘），ClickHouse 是事件态（全部分析历史）：只备 Postgres = 应用能重拉但分析历史没了；只备 ClickHouse = 事件在但账户和仪表盘没了。`docker volume ls` 确认 volume 名，Postgres + ClickHouse + 录制三个都进 R2——数据主权的最后一公里是"数据真的在你机器上，且可恢复"。

## 六、版本注

钉 `deploy-hobby` + commit $SHA（2026-12-21 记录）+ `posthog/posthog:latest` 镜像，4C16G Ubuntu 24.04 实测：空闲 ~15GB 内存、~30GB 磁盘。许可：核心 **MIT**（`ee/` 目录单独许可，企业特性在 ee 下）；要 100% FOSS 用 [PostHog/posthog-foss](https://github.com/PostHog/posthog-foss)（剥离了专有代码的镜像）。官方免责声明原话：自托管"为 hobbyist 设计、MIT 许可、无保证、不提供客户支持"——升级永远跟 `latest`，出事先看自己备份。

## 七、边界：什么时候留在 SaaS

- **事件/月 ≤ 1M** → Mixpanel Free / PostHog Cloud Free（都 1M/月上限），**Amplitude Free 直接覆盖 2M/月** → $0，不必开 35 容器的栈。
- **要厂商 DPA / SSO(SAML) / SLA / 审计日志** → Amplitude Plus / Mixpanel Enterprise / PostHog Cloud；自托管版没有 SLA，oncall 是你自己。
- **事件/月 > 3–5M** → hobby 单机上限，要么上 ClickHouse + Redpanda 拆分架构（扩容工程），要么回 SaaS：Mixpanel Growth 年付 / Amplitude Plus 阶梯价，或 PostHog Cloud（识别事件 10M/月 ≈ $12,960/年，仍比自托管运维成本可控的话按需选）。
- **要 AI agent / 数据管道 / 多触点归因等附加件** → SaaS 的 add-on；自托管版能力到事件 / 回放 / flags / 实验 / 问卷 / SQL 为止。

下一篇：本系列继续把"按事件抽税"的 SaaS 往自有机房搬。

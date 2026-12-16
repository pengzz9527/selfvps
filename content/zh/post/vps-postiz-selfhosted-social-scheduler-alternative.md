---
title: "$2,160/年 → ~$70/年：VPS 自托管 Postiz 开源社媒排期平台，替代 Buffer/Hootsuite/Later 按渠道按席位计费，审批流不另收费，排期静默丢发直接不存在"
date: 2026-12-16T10:20:00+08:00
lastmod: 2026-12-16T10:20:00+08:00
slug: vps-postiz-selfhosted-social-scheduler-alternative
tags:
  - "postiz"
  - "social-media"
  - "scheduler"
  - "selfhosted"
  - "docker"
  - "temporal"
draft: false
image: /images/posts/vps-postiz-selfhosted-social-scheduler-alternative/featured.png
description: Postiz（Gitroom 开源 AGPL-3.0 社媒排期平台，自托管版与云版功能无差异，官方文档原话）在 2C4G VPS 上 $0 许可替代 Buffer/Hootsuite/Later：一个 1 品牌运营 + 2 协作者、18 个社媒账号（3 品牌 × 6 平台）、月发 200 条的团队，按 2026-11 牌价 = Buffer Team 18 渠道 × $10/渠道/月 = $2,160/年；Hootsuite Standard 3 席位 × $99 = $3,564/年（第 19 个账号还得升 Professional $199/席位）；Later 年度计费 $52.50/月 = $630/年。自托管 2C4G VPS ≈ $70/年，省 93–98%。30 分钟部署：钉 gitroomhq/postiz-docker-compose + postiz-app v2.25.3（Temporal 1.28.1 + ES 7.17.27 + 双 Postgres，端口 4007 回环 + Caddy ACME 边缘）。5 坑（官方 compose 出厂公网 4007 + 注册敞开 = 免费多租户 SaaS；Temporal 是排期心跳，第二个 Postgres 漏备份 = 待发队列失忆；RUN_CRON 在容器内，停容器 = 排期暂停；:latest 与 Temporal/UI/ES 版本耦合；本地存储媒体无限增长堵死 20GB 盘）。版本注：钉 postiz-app v2.25.3（2026-10-24）。边界：≤3 渠道 + 10 条待发 → Buffer Free；要 SSO/SLA/审计 → Hootsuite Advanced/企业版；>50 品牌代理场景 → 商业托管。
---

# $2,160/年 → ~$70/年：VPS 自托管 Postiz 开源社媒排期平台，替代 Buffer/Hootsuite/Later 按渠道按席位计费，审批流不另收费，排期静默丢发直接不存在

这个系列此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名、[Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM、[Appsmith](/zh/post/vps-appsmith-selfhosted-retool-alternative/) 的内部工具、[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 的 CRM、[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/) 的数据同步、[Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/) 的错误监控全部搬到了自有机房。还有一张账单藏在市场/增长团队里，它平时「最不起眼」、被砍时「最肉疼」——**社媒排期与多平台分发（social media scheduler）**。而这类工具的计价方式比按席位更会抽税。

这张账单有三个隐性抽税点：

1. **按渠道 / 按 set / 按席位计费，加一个平台账单就涨**：Buffer 按 channel（$5–10/渠道/月，年付价），Later 按 social set（8 个平台一组的 bundle，$18.75–82.50/月），Hootsuite 按 user 席位（$99–399/席位/月，年付价）。18 个账号在 Buffer Team 上是 18 × $10 = $180/月；多一个 TikTok 账号就是多 $10/月，永久；
2. **审批流和权限是付费墙后的付费墙**：Buffer 的审批工作流要 Team 档（$10/渠道起），Hootsuite 的 post approvals 要到 Advanced（$399/席位/月），Later 的 approval 从 Growth 起。团队第 3 个人进来要加钱，内容发布要审批也要加钱——**功能没变，账单先变**；
3. **你的全平台 OAuth token 和受众数据都存在供应商机房**：X/LinkedIn/Facebook/Instagram 的长效 token、 follower 列表、互动数据、链接点击全部过境供应商云。排期工具看着轻，实际是全公司社交资产的集中保管人，数据主权边界在别人的机房，不在你的。

今天把社媒排期也搬上 VPS：**Postiz——Gitroom 出品的开源社媒排期 + 多平台分发平台（AGPL-3.0，自托管版与云版功能无差异是官方文档原话），2C4G 机器、$0 许可、按渠道/按席位的概念直接消失，排期发没发只取决于你自己的 Temporal 队列。**

## 一、算账：18 个账号 × 3 人团队在 SaaS 上花多少

先讲 2026 年的牌价（各家定价页 2026-11-25 读取，美元，年付价）：

| 工具 | 计费单位 | 价格 | 18 账号 + 3 人的年账 |
| --- | --- | --- | --- |
| Buffer Essentials | 按渠道 | $5/渠道/月 | 18 × $5 = $90/月 = **$1,080/年**（无审批流） |
| Buffer Team | 按渠道 | $10/渠道/月 | 18 × $10 = $180/月 = **$2,160/年**（无限用户 + 审批流） |
| Later Growth | 按 set（8 平台） | $37.50 + 加 set $11.25 + 加人 $3.75 | 3 set + 3 人 = **$630/年**（年付；30/180 条/平台限额） |
| Hootsuite Standard | 按席位 | $99/人/月 | 3 × $99 = $356/月 = **$3,564/年**（每席位 10 账号；审批流要 Advanced $399/席位 = **$4,788/年**） |

注意 Hootsuite 的「11 个账号悬崖」：Standard 每席位只含 10 个账号，单人管 11 个账号就从 $99 跳到 $299/月（Professional）。团队账号分散在 3 个席位上刚好塞下，但每加一个品牌、多一个账号，要么拆席位要么整体升 Professional。

自托管账本（同规格 2C4G）：Hetzner CX22（~$5/月）≈ **$60/年** + R2 备份 ~$10/年 ≈ **$70/年**；挂在现有 4C8G 机器上则是 **$0 边际成本**。对比上表：对 Buffer Team 省 **93%**，对 Hootsuite Standard 省 **97%**，对 Later 省 **89%**——而且账号数、发布量、审批节点全部不设上限。

## 二、Postiz 是什么，能不能替代

Postiz 是 Gitroom 的开源社媒排期平台，核心是 **Next.js 前端 + NestJS 后端 + Temporal 工作流引擎**：内容日历、定时发布、跨平台分发全部跑在你自己的机器上。官方自托管文档明说「自托管版没有功能限制」——云版的按渠道/按席位门槛在自托管版里不存在。

能覆盖的平台（compose 环境变量清单）：X、LinkedIn、Facebook/Instagram、YouTube、TikTok、Pinterest、Reddit、GitHub、Discord、Slack、Mastodon、Threads、Beehiiv、Dribbble——**14+ 家原生集成，外加 REST API + webhooks + Zapier** 接私域渠道。

团队侧能力：品牌/分组多账号管理、角色与审批流（经理审批 → 发布，SaaS 里最贵的功能在这里免费）、视觉日历（周/月视图一条线看全平台排期）、可选 AI 文案（自带 OpenAI key 槽位，不接也可以）、媒体素材库。

**不能替代的**：广告投放（Meta/TikTok Ads Manager 的预算竞价任何排期工具都不含，SaaS 自托管同样不做）；深度归因报表（Hootsuite Advanced 级跨渠道 ROI 报表、受众画像洞察，Postiz 只有基础互动统计）；平台审核类能力（TikTok API 申请、Meta App 审核各平台自理）。定位一句话：**排期、分发、团队协作自托管，广告投放留在平台原生控制台。**

## 三、30 分钟部署：2C4G VPS + postiz-docker-compose（钉 v2.25.3）

### 3.1 机器准备

- **2C4G、20GB 盘起步**（官方最低 2C4G/20GB；多用户 + 定时工作流多建议 4GB 以上，本系列口径：RAM 优先于核数）；
- Docker + Compose v2；官方 compose 已在 2GB/2vCPU Ubuntu VM 测通（单用户偶尔发），生产 4C8G 更稳。

### 3.2 安装（钉版本 v2.25.3）

```bash
# 官方仓库（别抄网上快照——服务清单随版本变）
git clone https://github.com/gitroomhq/postiz-docker-compose && cd postiz-docker-compose

# 1) 钉应用镜像：latest → v2.25.3
sed -i 's|ghcr.io/gitroomhq/postiz-app:latest|ghcr.io/gitroomhq/postiz-app:v2.25.3|' docker-compose.yaml

# 2) 改环境（docker-compose.yaml 的 postiz 服务 environment）：
#    MAIN_URL/FRONTEND_URL = https://postiz.yourdomain.com
#    NEXT_PUBLIC_BACKEND_URL = https://postiz.yourdomain.com/api
#    JWT_SECRET = $(openssl rand -hex 32)   # 等同私钥，别用示例里的 "random string"
#    RUN_CRON 保持 "true"（发布定时任务就在容器内跑）
# 3) 端口收敛：ports "4007:5000" → "127.0.0.1:4007:5000"
# 4) DISABLE_REGISTRATION 先保持 "false"，首用户建好后翻 "true"（坑 1）

docker compose up -d
# 浏览器 http://127.0.0.1:4007 → 注册首用户 → Settings 里接 X/LinkedIn/Facebook 的 OAuth
```

启动顺序是 Compose 健康检查把关的：postiz-postgres / postiz-redis / temporal 全部 healthy 后 postiz 才起，第一次 `up` 等 2–3 分钟（Temporal 初始化）。

### 3.3 回环反代（Caddy 边缘，本系列标准）

```
postiz.yourdomain.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:4007
}
```

ACME 证书自动申请。公网只暴露 Caddy；temporal-ui（127.0.0.1:8080）和 Temporal 本体（127.0.0.1:7233）官方 compose 已绑回环，**保持原样，别手贱加公网映射**。

### 3.4 2C4G 调优（要做的两件）

1. **Elasticsearch 堆已钉 256MB**（compose 里 `ES_JAVA_OPTS=-Xms256m -Xmx256m`，Temporal 用 ES 做历史检索）——别为了「显得大」往上加，4G 内存里 256MB 是留给 PG + Redis + Next.js 的；
2. **`RUN_CRON: "true"` + `restart: always` 是排期系统的心跳**：定时发布不是数据库里的闹钟，是容器内 cron 触发 Temporal 工作流。容器没了排期就静默停摆（见坑 3），这两个配置一个都不能少。

## 四、监控 + 备份三件套

1. **Kuma 双探针**：`https://postiz.yourdomain.com/`（HTTP 200）+ 主机内 `http://127.0.0.1:8080/healthz`（temporal-ui 健康，等于排期引擎的体检表）；
2. **磁盘**：`/opt/postiz` 下 5 个 volume（postgres、redis、temporal-postgres、temporal-elasticsearch、uploads）合计 >80% 告警——uploads 里的视频素材是主力增长项（坑 5）；
3. **Healthchecks dead-man 26h**：备份 cron 每次完成后 ping `https://hc-ping.com/check/<uuid>`。

夜间备份（restic → R2，$0 出口流量）：

```bash
# 两个 Postgres（元数据 + Temporal 工作流历史，缺一不可——坑 2）
docker compose exec postiz-postgres  pg_dumpall -Fc -U postiz-user > /opt/backup/postiz-all.dump
docker compose exec temporal-postgresql pg_dumpall -Fc -U temporal > /opt/backup/temporal-all.dump
# 媒体 + 配置（uploads 是命名卷，从容器内打包）
docker compose exec postiz tar czf - -C /uploads . > /opt/backup/uploads.tgz
docker save ghcr.io/gitroomhq/postiz-app:v2.25.3 -o /opt/backup/postiz-app.tar
# restic 全量推到 R2；每月 5433 干净恢复演练：pg_restore + temporal pg_restore + 起容器 + 核对一条待发任务在日历里可见
```

## 五、五个坑

1. **官方 compose 出厂即公网 + 注册敞开**：`4007` 默认对世界开放，`DISABLE_REGISTRATION: "false"` 默认允许陌生人注册。不收敛不翻开关，你的排期系统第二天就是免费多租户 SaaS + 垃圾账号农场（本系列第 N 个同款坑，但 Postiz 里它连着 14 个平台的 OAuth 授权——被注册的人顺手连个 X 账号，你的 token 池就泄了）。收敛：回环 + Caddy + 首用户建好即 `DISABLE_REGISTRATION: "true"`。
2. **Temporal 是排期心跳，漏备份第二个 Postgres = 待发队列失忆**：定时发布跑在 Temporal 工作流里，历史与 pending 队列存在 **temporal-postgres（独立于业务库的第二套 PG）**。只备 `postiz-postgres` 的人，恢复后日历空白、几百条待发任务凭空消失，而 Kuma 的 web 探针还是绿的。两套 PG 的 `pg_dumpall` 都要进夜间 restic。
3. **`RUN_CRON` 在容器里，停容器 = 排期静默暂停**：容器 OOM/重启窗口内没有任何东西在发帖子，且**各平台 OAuth 长效 token 有刷新周期（Meta/LinkedIn 60 天量级）**——应用长期停机跨过刷新窗口，token 直接作废，全员重新扫码授权。生产机 `restart: always` 必须，dead-man 26h 必须，「周末关 VPS 省钱」在这里不适用。
4. **`:latest` + Temporal/UI/ES 版本耦合**：应用、Temporal（1.28.1）、temporal-ui（2.34.0）、ES（7.17.27）是强耦合一整套，任何一个单独 `:latest` 拉新都可能改变工作流回放语义——老任务「还在排期但永远不触发」。全套钉 tag（§3.2），前版本镜像留 7 天，升级前读 release notes（网络提供方的 API 在漂，provider 集成有 breaking 变更）。
5. **本地存储的媒体无限增长**：`/uploads` 里的视频帖子（100MB+ 单条很常见）会把 20GB 盘吃穿，随后 ES 写盘失败、Temporal 检索降级、整个排期系统变慢直至起不来。对策：单账号媒体上限写进团队规范，或者 `STORAGE_PROVIDER: cloudflare` 把素材直接进 R2（$0.015/GB/月存储、$0 出口，官方 compose 有现成 env 槽）。

## 六、版本注

- **钉 `ghcr.io/gitroomhq/postiz-app:v2.25.3`（2026-10-24 发布，amd64 + arm64）**，配套 `temporalio/auto-setup:1.28.1` / `temporalio/ui:2.34.0` / `elasticsearch:7.17.27` / `postgres:17-alpine`（业务）/ `postgres:16`（Temporal）；
- 前版本镜像留 7 天；升级前读 release notes——Postiz 的网络 provider 集成随平台 API 漂移（TikTok/Threads 的授权 scope 换过不止一次），changelog 里看 provider 相关变更再动。

## 七、边界：什么时候留在 SaaS

1. **≤3 渠道 + 每渠道 ≤10 条待发 → Buffer Free（$0）** 够用，且 30 天 insights 已含；只有 2–3 个平台、月发 <20 条 → 平台原生排期（Meta Business Suite / X / LinkedIn 自带）$0，连 VPS 都不用开；
2. **要 SSO/SAML + 99.9 SLA + 合规审计 → Hootsuite Advanced/Enterprise 或 Buffer 企业版**：自托管的 SLA 是你自己的磁盘，审计是 restic 日志；
3. **重归因报表（跨渠道 ROI、受众画像、广告花费合并）→ Sprout Social / Rite Report**：Postiz 的 analytics 是基础互动统计，别拿它出董事会级报表；
4. **>50 品牌 / 代理多租户 → 商业版 Postiz 或托管排期**：自托管单租户边界外的多品牌隔离、SCIM 同步留给厂商；
5. **广告投放本身**（Meta/TikTok/Google Ads 的预算与竞价）任何排期工具都不含，永远在平台原生控制台操作——自托管省的是「排期 + 分发 + 审批」的席位税，不是广告费。

**一句话总结**：18 个账号、3 个人、月发 200 条的社媒运营，SaaS 牌价 $630–3,564/年（带审批流），自托管 Postiz 全量功能 **~$70/年（或 $0 边际）**——省 89–97%，审批节点不另收费，排期发没发只取决于你自己的 Temporal 队列。

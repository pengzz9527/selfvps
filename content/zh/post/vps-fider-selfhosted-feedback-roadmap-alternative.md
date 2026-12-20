---
title: "$3,348/年 → ~$70/年：VPS 自托管 Fider 开源用户反馈与路线投票平台，替代 Canny/UserVoice/Productboard 按跟踪用户/席位计费，公共路线图 + 邮箱收件箱 + API 全部自有"
date: 2026-12-20T10:20:00+08:00
lastmod: 2026-12-20T10:20:00+08:00
slug: vps-fider-selfhosted-feedback-roadmap-alternative
tags:
  - "fider"
  - "feedback"
  - "roadmap"
  - "selfhosted"
  - "docker"
  - "postgres"
  - "caddy"
  - "product-management"
draft: false
image: /images/posts/vps-fider-selfhosted-feedback-roadmap-alternative/featured.png
description: "Fider（getfider/fider，AGPL-3.0，Go 单容器，4,690★，钉 v0.42.0，2026-12-04 发布）= 开源反馈收集 + 路线投票平台：公共路线图 + 用户投票 + 邮件/Slack/Discord 收件箱 + Jira/Linear/Trello/ClickUp 集成 + REST API + 内置分析。2C4G VPS $0 许可替代 Canny Pro（500 tracked users $279/月年付 = $3,348/年）、UserVoice Launch（$1,000/月 = $12,000/年）、Productboard（5 maker × $19 = $1,140/年），省 94–99%。20 分钟部署：getfider/fider:stable + postgres:17-alpine，3000 回环 + Caddy ACME 边缘，首访 /admin 建管理员。5 坑（:stable 浮动标签 + 50 个 release 迁移史升级前必备份；feedback@ 无 SPF/DKIM 进垃圾邮件；Postgres 是唯二数据源漏备份 = 丢路线图历史；JWT_SECRET 弱值可伪造登录；公共板匿名投票易被刷票机器人灌水）。边界：≤25 tracked users → Canny Free；要 SSO/SLA/审计 → Canny Business/UserVoice；要 HubSpot/Salesforce 深度集成 → Productboard Enterprise。"
---

# $3,348/年 → ~$70/年：VPS 自托管 Fider 开源用户反馈与路线投票平台，替代 Canny/UserVoice/Productboard 按跟踪用户/席位计费，公共路线图 + 邮箱收件箱 + API 全部自有

这个系列此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名、[Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM、[Appsmith](/zh/post/vps-appsmith-selfhosted-retool-alternative/) 的内部工具、[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 的 CRM、[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/) 的数据同步、[Sentry](/zh/post/vps-sentry-selfhosted-error-tracking-alternative/) 的错误监控、[Postiz](/zh/post/vps-postiz-selfhosted-social-scheduler-alternative/) 的社媒排期、[Lago](/zh/post/vps-lago-selfhosted-usage-billing-alternative/) 的用量计费全部搬到了自有机房。还有一张账单藏在产品/增长团队里，平时喊"最不起眼"、砍起来"最肉疼"——**用户反馈与路线投票（feedback & roadmap voting）**。这类工具的抽税方式有两种：Canny 按"跟踪用户"（投票/评论过的客户数）计费，用户越活跃越贵；UserVoice 干脆不公开报价，入门档 $1,000/月。下一节先算账，然后让 Fider 把整套能力 $0 落地在自己的 2C4G VPS 上。

## 一、算账：5 人团队 + 500 跟踪用户在 SaaS 上花多少

场景：产品团队 5 人，维护一个公共路线图，500 个"跟踪用户"（tracked users，即投票、评论、提交过 idea 的注册用户）。2026-12 牌价：

| 方案 | 牌价 | 年化 |
|------|------|------|
| Canny Pro | $279/月（年付，500 跟踪用户档） | **$3,348** |
| Canny Free | $0（上限 25 跟踪用户） | 超 25 人即强制 Pro |
| UserVoice Launch | $1,000/月（年付） | **$12,000** |
| Productboard Plus | 5 maker × $19/月（年付） | **$1,140**（不按客户数计量，按内部 PM 席位） |
| Fider 自托管 | 2C4G VPS ≈ $70/年 + 域名/SSL $0 | **~$70** |

几个关键数字：

- **Canny 按跟踪用户阶梯计费**：$79/月 @100 → $279/月 @500 → $529/月 @1,000 → $1,079/月 @5,000（均为年付价）。你的用户群越活跃，账单越高；Fider 完全没有这层计费。
- **UserVoice 不公开价格，"联系销售"**：入门 Launch 年付 $12,000/年（月付 $12,000 的 1.2 倍），Business 档 $22,000/年，面向大型客户群，小团队直接出局。
- **Productboard 按"maker"（内部运营席位）计费**：5 名 PM = $1,140/年，客户数不计费——如果你的团队 PM 多、活跃客户少，Productboard 反而比 Canny 便宜，但这是席位税，每加一个 PM 就多一份账单。
- **Fider 自托管**：VPS $70/年，许可永久 $0。对 Canny 省 **97.9%**，对 UserVoice 省 **99.4%**，对 Productboard 省 **93.9%**；且成本与用户活跃度**完全解耦**——1,000 个跟踪用户和 50,000 个跟踪用户，账单一样。

## 二、Fider 是什么，能不能替代

Fider（[getfider/fider](https://github.com/getfider/fider)，2017 年创建，Go 单容器，AGPL-3.0，4,690★ / 885 forks，最近推送 2026-12-14）是一个"反馈收集 + 优先级投票"平台：

- **公共路线图看板**：公开页面，用户提交 idea、投票、评论；看板即产品公开路线图
- **邮箱收件箱**：把一个专用邮箱（如 feedback@yourdomain.com）转发给 Fider，来信自动变成路线图条目
- **Slack/Discord 收件箱**：转发团队频道，讨论自动聚合为 idea
- **集成生态**：Jira / Linear / Trello / ClickUp / Notion 双向同步，Zapier/Make，REST API + Webhook
- **内置分析**：用户参与、投票、评论漏斗
- **零席位税**：用户、idea、投票数量全部不限，这是与 Canny（按跟踪用户）和 Productboard（按席位）的本质区别

Canny 的核心能力（看板/投票/集成/API）Fider 全覆盖；Canny 多出来的部分是 SSO、SaaS SLA、商务支持——自托管场景用不到。UserVoice 的"客户账户关联/收入数据打通"是企业版特性，小团队不在射程内。

## 三、20 分钟部署：2C4G VPS + getfider/fider:stable（钉 v0.42.0）

### 3.1 机器准备

- 2C4G / 20GB 磁盘 VPS（Fider 单容器仅 ~50MB 内存，1C2G 也跑得动，留空间给 Postgres + Caddy）
- Docker Engine 28 + Compose v2 插件
- 域名 A 记录 `feedback.yourdomain.com` → VPS IP，80/443 放行（Caddy 自动证书）

### 3.2 安装（钉版本 v0.42.0）

`/var/fider/docker-compose.yml`：

```yaml
services:
  db:
    restart: always
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: fider
      POSTGRES_PASSWORD: <强密码>
    volumes:
      - /var/fider/pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U fider"]
      interval: 10s
      timeout: 5s
      retries: 5
  app:
    restart: always
    image: getfider/fider:stable    # 2026-12-04 起 = v0.42.0；生产建议钉具体 tag
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:3000:3000"       # 只回环，Caddy 边缘兜底
    environment:
      BASE_URL: https://feedback.yourdomain.com
      DATABASE_URL: postgres://fider:<强密码>@db:5432/fider?sslmode=disable
      JWT_SECRET: <openssl rand -hex 32 生成的 64 位 hex>
      # 邮件通知 + 收件箱（Fider 用它发信，feedback@ 转发也依赖它）
      EMAIL_NOREPLY: no-reply@yourdomain.com
      EMAIL_SMTP_HOST: smtp.yourdomain.com
      EMAIL_SMTP_PORT: "587"
      EMAIL_SMTP_USERNAME: no-reply@yourdomain.com
      EMAIL_SMTP_PASSWORD: <SMTP 密码>
      EMAIL_SMTP_ENABLE_STARTTLS: "true"
```

```bash
cd /var/fider && docker compose pull && docker compose up -d
```

首次访问 `https://feedback.yourdomain.com`：**第一个注册的账户自动成为站点所有者**，`/admin` 进入管理端（建 board、开集成、限投票、绑邮箱收件箱）。

### 3.3 回环反代（Caddy 边缘，本系列标准）

`/etc/caddy/Caddyfile`：

```
feedback.yourdomain.com {
    reverse_proxy 127.0.0.1:3000
}
```

Caddy 自动 ACME，证书零管理；3000 只在回环口开，对外攻击面 = 0。

### 3.4 验证

1. `curl -I https://feedback.yourdomain.com` → 200
2. /admin 建一个 board，提 1 个 idea + 2 票 → 公共页可见
3. 往 Fider 邮箱收件箱转一封邮件 → 自动成路线图条目（带"via email"来源标记）

## 四、监控 + 备份三件套（本系列标准）

```bash
# 1. Uptime Kuma 外网拨测（系列标准）：
#    目标 https://feedback.yourdomain.com，期望 200，60s 间隔，连挂 3 次告警
# 2. 容器内健康检查（compose 已内置）：wget -qO- http://localhost:3000/（30s）
# 3. Postgres 健康检查：pg_isready -U fider（10s）
```

备份（数据全在 Postgres，量级几十 MB，每日全量足够）：

```bash
# /etc/cron.daily/fider-backup（系列标准 tar 管道，送 R2）
pg_dump -Fc -U fider fider -f /var/backups/fider/$(date +%F).dump
rclone copy /var/backups/fider/ r2:backups/fider/
# 本地留 4 周日备 + 12 个月月备，超期删本地；R2 按生命周期规则删
```

恢复演练：新实例 `pg_restore` 挂回 DATABASE_URL，核对 board / 投票数 / idea 数与生产一致。**季度做一次**，而不是"坏的时候才知道"。

## 五、五个坑

1. **`:stable` 是浮动标签 + 50 个 release 的迁移史**。Fider 启动时自动跑 DB 迁移，部分迁移不可逆。升级流程：`pg_dump` 全量 → 读 changelog → 测试实例验证 → 生产换 tag。生产 compose 里建议显式钉 tag（如 `:v0.42.0`），别裸用 `:stable`。
2. **feedback@ 邮件收件箱没配 SPF/DKIM = 进垃圾邮件**。Fider 的邮箱收件箱是"专用邮箱转发"机制，你域名的 SPF 记录（`v=spf1 ...`）不配好，Fider 发出的验证邮件、管理提醒会被收件方当垃圾邮件拦掉，用户永远收不到。部署后用第三方 inbox-tester 验证一次。
3. **Postgres 是唯一数据源**。Fider 容器无状态，投票/评论/用户/board 全在 Postgres；备份三件套漏了 pg_dump = 应用能重拉、路线图历史没了。好消息：数据极小，日备成本≈0。
4. **`JWT_SECRET` 弱值 = 任何人都能伪造登录**。Fider 会话是 JWT，secret 用 "123456" / "secret" / 留空，猜中就能伪造管理 token。`openssl rand -hex 32` 生成一次、存进 secret 文件；泄露后轮换并让用户重新登录。
5. **公共板 + 匿名投票 = 刷票机器人开口**。公共路线图会被 SEO 爬虫扫，匿名投票开着就会出现刷票脚本。/admin 里关掉"允许匿名投票"或设每人投票上限；公共页接流量后再挂一层 Cloudflare 限流（Fider 容器默认不提供 IP 限流，按需加）。

## 六、版本注

钉 `getfider/fider:stable`（= v0.42.0，2026-12-04 发布）+ `postgres:17-alpine`，2026-12-20 验证。仓库 2026-12-14 最近推送，star 4,690。许可 AGPL-3.0：**内部使用、不改源码对外提供服务都没问题；改了源码再做成 SaaS 出售才触发开源义务**。升级前看 release changelog（50 个 release，迁移频繁），永远先备份。

## 七、边界：什么时候留在 SaaS

- **跟踪用户 ≤25** → Canny Free（$0，25 跟踪用户 + 不限 idea）够用，不必开服务。
- **要 SSO/SAML/SLA/合规审计** → Canny Business（5,000+ 用户起，$1,079/月）或 UserVoice；自托管版没有 SLA，oncall 是你自己。
- **要 HubSpot/Salesforce 深度集成（收入归因）** → Productboard Enterprise；Fider 的集成生态到 Jira/Linear/Trello/ClickUp/Zapier 为止。
- **只想记录反馈、不需要公共投票页** → Notion/Airtable 模板足够，连服务都不用开。
- **要托管服务、不想自己运维** → Fider Cloud（有免费档）：计费不按跟踪用户，比 Canny Free 宽松，适合过渡。

下一篇：本系列继续把"按席位抽税"的 SaaS 往自有机房搬。

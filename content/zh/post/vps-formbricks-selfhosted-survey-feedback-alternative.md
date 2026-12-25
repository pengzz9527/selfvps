---
title: "$468-1,092/年 → ~$100/年：VPS 自托管 Formbricks 开源问卷/反馈工具，替代 Typeform/Jotform 按条数 + 按人头双计费，4C8G 一台机无限响应无限座位，省 78%-91%"
date: 2026-12-25T10:20:00+08:00
lastmod: 2026-12-25T10:20:00+08:00
slug: vps-formbricks-selfhosted-survey-feedback-alternative
tags:
  - "formbricks"
  - "survey"
  - "nps"
  - "feedback"
  - "typeform-alternative"
  - "jotform"
  - "selfhosted"
  - "docker"
  - "caddy"
draft: false
image: /images/posts/vps-formbricks-selfhosted-survey-feedback-alternative/featured.png
description: "Formbricks（formbricks/formbricks，AGPLv3，Next.js Web + PostgreSQL + Redis + Worker，2026-12 钉 6.3.2）在 4C8G VPS 上 $0 许可替代 Typeform Business（$91/月年付 = $1,092/年：10,000 响应/月 + 5 座位）与 Jotform Silver（$39/月年付 = $468/年：2,500 提交/月但只有 1 用户）按条数 + 按人头双计费，也替代 Formbricks 自家 SaaS Pro（$74/月年付 = $888/年：2,000 响应/月），省 78%-91%；自托管 = Hetzner CX32（~$80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $103/年，响应与座位全无限。30 分钟部署：docker compose 钉 6.3.2 双镜像（web + worker）+ Caddy 回环反代 3000 + R2 存上传文件 + SMTP 发事务邮件。5 坑（不跑 worker = 邮件与自动化静默死亡；上传走本地盘 = 重新部署即失忆；NPS 公开链接不开 CAPTCHA = 48 小时机器人灌水拉偏分数；自托管把 GDPR/DPA 责任搬到你自己身上；AGPLv3 边界 = 内部自托管商用免费，对外转售触发义务）。版本注：钉 6.3.2（2026-12-23，6.3.1 修未认证请求崩溃 web 的高危可用性缺陷 + Node 26.15.1 修 CVE-2026-143945，6.3.2 加 Sentry token 脱敏 + SSO 邀请修复）；6.2.x 跑 Node 24 不受 JSON.parse 缺陷影响。边界：≤250 响应/月 → Formbricks Cloud Hobby 免费别养 VPS；2000+/月 + 数据不出境（GDPR/医疗/客户研究）→ 自托管；HIPAA/SLA/审计 → Formbricks Enterprise 或 Jotform Gold HIPAA 档。"
---

# $468-1,092/年 → ~$100/年：VPS 自托管 Formbricks 开源问卷/反馈工具，替代 Typeform/Jotform 按条数 + 按人头双计费，4C8G 一台机无限响应无限座位，省 78%-91%

这个系列把 SaaS 账单搬空了不少：[Listmonk](/zh/post/vps-listmonk-selfhosted-email-marketing/) 替掉了邮件营销，[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 替掉了客服台，[Lago](/zh/post/vps-lago-selfhosted-usage-billing-alternative/) 管住了计量计费。但有一条账单一直没动——**问卷 / 反馈 / NPS**。团队每月做 NPS 回访、收集 in-app 反馈、跑客户研究，账单挂在 Typeform / Jotform / SurveyMonkey 上：这类工具同时收两种税，**按条数税**（responses/submissions 月上限，超了要么加档要么表单变私有）**+ 按人头税**（座位数，Jotform 自购档全部锁 1 用户）。而 Formbricks（formbricks/formbricks，AGPLv3，16k+ stars）是同一类能力的开源实现——NPS/CSAT 模板、条件逻辑、in-app 弹层、API + Webhook + MCP 全齐——Next.js Web 容器 + PostgreSQL + Redis + Worker 四个角色，一台 4C8G 全装下，两种税直接归零。

## 一、算账：Typeform / Jotform / Formbricks Cloud 2026-12 牌价怎么收钱

场景设定：一家 5 人 SaaS 团队，每月 2,000 条响应（in-app NPS + 反馈 + 客户研究），需要 5 个座位协作。2026-12 牌价（各官网 pricing 页，第三方 2026-11/12 快照交叉核对）：

- **Typeform**（typeform.com/pricing，年付视图）：**Basic $28/月**（100 响应/月·1 用户，带 Typeform 品牌）、**Plus $56/月**（1,000 响应/月·3 用户）、**Business $91/月**（10,000 响应/月·5 用户）、Growth Flow $266/月。2,000 响应/月够不着 Plus（1,000 封顶），落到 **Business $91/月 = $1,092/年**；达到响应上限表单自动变私有
- **Jotform**（jotform.com/pricing）：**Bronze $34/月年付**（1,000 提交/月·25 表单·**1 用户**）、**Silver $39/月年付**（2,500 提交/月·1 用户）、**Gold $99/月年付**（10,000 提交/月·100 表单·HIPAA）。2,500 提交够 2,000/月的量，但 **自购档全锁 1 用户**——5 人协作要上 Enterprise（5 用户起签、年付预付费、报价制）。单用户口径 **Silver $39/月 = $468/年**
- **Formbricks 自家 SaaS**（formbricks.com/pricing，2026-12-08 牌价）：Hobby 免费（250 响应/月·1 workspace）、**Pro $74/月年付**（$89 月付；2,000 响应/月·3 workspace·无限座位）= $888/年、Scale $325/月（5,000 响应/月）
- Google Forms 免费但没有进阶条件逻辑、没有 in-app 场景、数据在 Google 侧，做不了 NPS 体系

自托管 = **Hetzner CX32（4C/8G，~€6.50/月 ≈ $80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $103/年**。对照 2,000 响应/月的场景：Typeform Business $1,092/年、Jotform Silver $468/年（且只有 1 座位）、Formbricks Cloud Pro $888/年——**自托管省 78%-91%**，且响应、座位、workspace 全部无上限：客户量翻倍账单不涨。

## 二、为什么自托管：数据 + 双税 + 一条许可证边界

- **响应数据是用户原声**：NPS verbatim、客户研究回答里常含产品细节与 PII。放第三方 SaaS = DPA 签给厂商、留存期厂商定、导出受订阅制约；自托管 = 数据不出这台 VPS，留存与加密策略自己定
- **按条数税随流量涨**：Typeform/Jotform 的 responses/submissions 上限是**用量型账单**——产品越好、用户越多，账单越涨；自托管后这条曲线直接抹平
- **按人头税**：Jotform 自购档 1 用户，加同事要 Enterprise 最低合同；Formbricks 自托管无座位概念，管理员/编辑随便开
- **AGPLv3 边界**：内部自托管商用免费（社区版含全部问卷功能）；把 Formbricks 包装成 SaaS 对外卖才触发 AGPL 源码分发义务（见第五节第 5 条）
- **量小就不必自托管**：≤250 响应/月直接用 Formbricks Cloud Hobby 免费档，别为它养一台 VPS

## 三、架构：一台 4C8G 五个容器

```
浏览器 / in-app SDK
   │
   ▼
Caddy (80/443, Let's Encrypt 自动续期)
   │ loopback 反代
   ▼
formbricks web (Next.js, :3000)  ←→  PostgreSQL 17   ← 全部数据：项目/表单/响应/联系人
   │  BullMQ 任务入队                ←→  Redis 7     ← 队列 + session
   ▼
formbricks worker（BullMQ 消费：事务邮件 SMTP / workflow 触发 / 导出任务）
   ├→ S3（R2 或 MinIO）← 文件上传，web 与 worker 共桶
   └→ SMTP / SES
```

资源实测：web + worker + PG + Redis 四容器常驻 **~1.2-1.8G 内存**（worker 空闲时最低），2,000 响应/月的负载下 CPU 峰值 <15%。4C8G 留足余量，同机可以再加 [MinIO](/zh/post/vps-minio-object-storage-cost-saving/) 做上传桶（不想多挂一个容器就直接用 R2，~$0.015/GB 月存储）。

## 四、30 分钟部署（docker compose + Caddy）

```yaml
# formbricks/docker-compose.yml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: formbricks
      POSTGRES_USER: formbricks
      POSTGRES_PASSWORD: ${PG_PASS}
    volumes: [ "db-data:/var/lib/postgresql/data" ]
  redis:
    image: redis:7
  web:
    image: ghcr.io/formbricks/formbricks:6.3.2      # 钉 6.3.2（2026-12-23）
    environment:
      FORMBRICKS_SECRET_KEY: ${FB_SECRET}
      FORMBRICKS_DATABASE_URL: postgresql://formbricks:${PG_PASS}@db:5432/formbricks
      FORMBRICKS_REDIS_URL: redis://redis:6379
      # 文件上传走 R2（web 与 worker 共桶）：
      FORMBRICKS_S3_ENDPOINT: https://<account>.r2.cloudflarestorage.com
      FORMBRICKS_S3_ACCESS_KEY_ID: ${R2_KEY}
      FORMBRICKS_S3_SECRET_ACCESS_KEY: ${R2_SECRET}
      FORMBRICKS_S3_BUCKET_NAME: formbricks-uploads
    ports: [ "127.0.0.1:3000:3000" ]
    depends_on: [ db, redis ]
  worker:
    image: ghcr.io/formbricks/formbricks-worker:6.3.2   # 与 web 钉同一 tag
    environment:
      FORMBRICKS_DATABASE_URL: postgresql://formbricks:${PG_PASS}@db:5432/formbricks
      FORMBRICKS_REDIS_URL: redis://redis:6379
      FORMBRICKS_S3_ENDPOINT: https://<account>.r2.cloudflarestorage.com
      FORMBRICKS_S3_ACCESS_KEY_ID: ${R2_KEY}
      FORMBRICKS_S3_SECRET_ACCESS_KEY: ${R2_SECRET}
      FORMBRICKS_S3_BUCKET_NAME: formbricks-uploads
      # 事务邮件（邀请、提交确认、自动化）：
      FORMBRICKS_SMTP_HOST: smtp.eu.mailgun.org
      FORMBRICKS_SMTP_USER: postmaster@formbricks.example.com
      FORMBRICKS_SMTP_PASSWORD: ${SMTP_PASS}
volumes:
  db-data:
```

Caddy 反代（自动 HTTPS，90 天续期不用管）：

```
# /etc/caddy/Caddyfile
forms.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd formbricks && docker compose up -d && caddy reload
# 验证三连：
curl -fsS https://forms.example.com/api/health        # 200 = web 起
docker compose logs worker | grep -m1 "listening"     # worker 在消费 BullMQ
# 浏览器开 /admin 建 workspace → 新建 NPS 表单 → 复制公开链接投一条 → 看响应计数 +1
```

## 五、三种用法：公开链接 / in-app 弹层 / API + MCP

1. **公开链接**：NPS、客户研究直接发 URL，支持 reCAPTCHA/hCaptcha、单次使用链接（一人一码防刷）、条件逻辑与分支、多语言
2. **in-app 弹层**（Typeform 最值钱的那块能力）：产品页嵌一段 `<script src="https://forms.example.com/js/bricks.umd.min.js">`，按 **页面 / 视图 / 停留时长** 触发，对目标用户去重（同一访客 N 天内只弹一次），带 A/B 分流；React 项目用官方 SDK 包（包名以 docs 为准）。in-app 场景下响应数据天然带上 app 上下文（URL、停留时长），这是 Google Forms 类工具做不到的
3. **API / Webhook / MCP**：REST API（Bearer token）拉响应、推联系人、导 CSV/Postgres；webhook 把响应实时推到 Slack/数据库；6.3.0 起 MCP scoped access 给 AI agent 按最小权限读问卷结果——接进 [AI ops 体系](/zh/post/ai-vps-operations/)做"用户抱怨 → 自动建 issue"很顺

## 六、五个坑

1. **不跑 worker = 邮件与自动化静默死亡**：表单收集本身正常，但邀请邮件、提交确认、workflow 触发、导出任务全由 worker 消费，少了它**没有任何报错弹窗**，只会在"收不到邮件"时才被发现。web 与 worker 必须钉**同一 tag**（本例 6.3.2），跨 minor 混跑会出队列协议不兼容
2. **文件上传走本地盘 = 重新部署即失忆**：默认 upload 目录是容器可写层，`docker compose up -d --force-recreate` 或换镜像 tag 后上传文件全丢。必须接 S3（R2 最便宜，~$0.015/GB/月），且 **web 与 worker 共用同一个桶 + 同一套凭证**，只配一边会出现"能传不能取"
3. **NPS 公开链接不开 CAPTCHA = 48 小时被机器人灌满**：链接一挂到公开渠道，bot 提交潮就来了，且 bot 打分集中在 0-1 分，**直接把 NPS 分数拉偏**——比没有数据更糟。表单设置里开 reCAPTCHA 或 hCaptcha，再配单次使用链接
4. **自托管把 GDPR/DPA 责任搬到你身上**：响应文本里可能有 PII，厂商 SaaS 时代你签 DPA 把责任外包了，现在留存策略、备份加密、删除权执行全归你：R2 桶开 SSE 加密 + 定期删档策略，SMTP 凭证走 `.env` 不入库，别把事务邮件发到个人邮箱（泄露面 + 垃圾邮件信誉）
5. **AGPLv3 边界想清楚再商用**：内部自托管（给团队 / 给自家产品用户收反馈）**免费**，社区版含全部问卷功能；但如果你把 Formbricks **包装成问卷 SaaS 对外卖**，AGPL 的源码分发义务触发（需按 AGPL 开源你提供的服务侧代码）。企业级功能（SSO/审计日志/自定义品牌）走 enterprise license key，社区版没有 SSO——5 人团队用邮箱邀请管理即可

## 七、版本注：钉 6.3.2（2026-12-23）

- **6.3.1（2026-12-18）修了一个高危可用性缺陷**：未认证请求可让 web 服务崩溃（#10749）；镜像升级 Node.js 26.15.1 修掉 `JSON.parse()` 内存破坏（CVE-2026-143945，Node 26.15.0 引入）——**6.2.x 跑 Node 24 不受影响**，6.3 线必须 ≥ 6.3.1
- **6.3.2（2026-12-23）是安全补丁 + 修复**：Sentry 事件里的 link token / 请求凭证脱敏、Session Replay 不再录含凭证的页面、SSO 邀请状态修复（要求 PG 13+，本例 17 没问题）；升级前按 release 说明清理"已移除成员仍开着"的邀请
- 升级渠道：跟 minor 走（6.3.x），别钉死；每次升级前先看 release 的 "Upgrade impact" 段

## 八、边界条件

- **≤250 响应/月、内部用量** → Formbricks Cloud Hobby 免费（Frankfurt 托管、全 API 含 MCP），别为它养 VPS
- **2,000+/月、3 座以上、数据不出境**（GDPR 客户研究 / 医疗 / 金融 NPS）→ 本文自托管方案
- **HIPAA / 厂商 SLA / 客户-facing 审计要求** → Formbricks Scale/Enterprise（$325/月起）或 Jotform Gold HIPAA 档（$99/月年付）
- **大量线下纸质表单 + 签名 + 离线** → Jotform Gold/Platinum 的支付/签名/离线生态仍更实用

## 九、参考

- Formbricks 官方仓库（AGPLv3）：https://github.com/formbricks/formbricks
- 6.3.2 release notes（升级影响）：https://github.com/formbricks/formbricks/releases
- 自托管文档与 compose：https://formbricks.com/docs/platform/self-hosting
- Formbricks Cloud 牌价（2026-12-08）：https://formbricks.com/pricing
- Typeform 牌价（2026-11 年付视图）：https://www.typeform.com/pricing
- Jotform 牌价（2026-12）：https://www.jotform.com/pricing/
- 本站相关：[Listmonk 邮件营销](/zh/post/vps-listmonk-selfhosted-email-marketing/) · [Chatwoot 客服台](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) · [MinIO 对象存储](/zh/post/vps-minio-object-storage-cost-saving/) · [Caddy 反代](/zh/post/caddy-docker-reverse-proxy/)

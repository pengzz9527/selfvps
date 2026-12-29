---
title: "$456-4,080/年 → ~$100-180/年：VPS 自托管 Invoice Ninja 开源开票/轻记账系统，替代 QuickBooks Online 按月订阅 + 按人头档位 + 功能附加费（2026-08 涨价后 Simple Start $38 / Plus $140 / Advanced $340），2C4G 单机全功能（开票 + 收款 + 定期账单 + 费用 + 报表），省 78-96%"
date: 2026-12-29T10:20:00+08:00
lastmod: 2026-12-29T10:20:00+08:00
slug: vps-invoiceninja-selfhosted-quickbooks-alternative
tags:
  - "invoiceninja"
  - "quickbooks-alternative"
  - "xero-alternative"
  - "invoicing"
  - "bookkeeping"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-invoiceninja-selfhosted-quickbooks-alternative/featured.png
description: "Invoice Ninja（invoiceninja/invoiceninja，Elastic License v2 源码可用，v5.14.1 2026-11-27，9,660+ stars，2008 年起维护，PHP/Laravel 单体 + MySQL + Redis，官方 debian 镜像内置 Chrome PDF 生成与 Saxon XSLT e-invoice 校验，1GB RAM 即可跑、2C4G 富余）是 QuickBooks Online / Xero / FreshBooks 的自托管替代：QBO 2026-08 官方牌价（quickbooks.intuit.com，2026-12-29 核对）= Free $0（2 客户）、Simple Start $38/月（1 用户 + 2 会计，2023-08 为 $30，三年连涨至 $38）、Essentials $85/月（3 用户）、Plus $140/月（5 用户，2023-08 为 $90）、Advanced $340/月（25 用户，2023-08 为 $200），新功能做成附加费（Bill Pay Elite $45/月、Enhanced Inventory $40/月，仅 Advanced 免 Bill Pay），新用户前 3 个月半价（$19/$42.50/$70/$170）——1 人 $456/年、3 人 $1,020/年、5 人 $1,680/年、25 人 $4,080/年，且 Intuit 每 1-2 年一次提价（2023→2026 全档 +8-19%）；Xero / FreshBooks 同档 ~$27-97/月（2026 第三方快照）。自托管 = Hetzner 2C4G（~$80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $100/年全含（4C8G 全栈 ~$180/年），省 78-96%，且 QBO 按人头分档、超额要升档，IN 单实例不限客户数。30 分钟部署：官方 dockerfiles 仓库 debian 分支 4 容器（invoiceninja/invoiceninja-debian:5.14 镜像 2026-12-23 推送 + mysql:8 + redis:alpine + nginx:alpine，.env 六个关键变量 APP_URL/APP_KEY/DB_HOST=mysql/DB_DATABASE/DB_USERNAME/DB_PASSWORD，IN_USER_EMAIL/IN_PASSWORD 完成首次管理员创建，Caddy 边缘 TLS，钉版本 5.14；mysqldump + storage 卷每日 R2 备份；Laravel 调度器兜底 cron）。4 个诚实限制（Elastic License v2 非 OSI 开源——自托管商用免费但不允许转售为 SaaS 托管服务，与 GoAlert 的 Apache-2.0 / Plane 的 AGPL 不同，fork 再分发有法律边界；无 QBO 级银行流水直连（bank feed 是 Essentials+ 核心卖点），走 CSV/OFX 导入 + 手工对账；收款网关 Stripe/PayPal 等自备商户 key，交易费 ~2.9%+30¢ 照付（SaaS 版同样抽成，IN 只是不额外加钱）；非审计级财务记账——利润表/资产负债表/应收应付是轻记账口径，正式财报与报税仍要会计。v4 不可原地升 v5，须重装 + 导入）。4 条路线（QBO 迁移：Settings→Advanced→Export CSV + 官方 invoiceninja-import 工具，会计核对期初应收 + 2-4 周并行跑满一个出账周期后停 QBO；Xero 难民：CSV 只出近 12 个月、历史走 Xero API；独立开发者零迁移：建客户列表 + Stripe 收款链接即可，$0 许可 + ~$100/年基础设施；4C8G 全栈后厨：IN（开票记账）+ Twenty（CRM）+ Docmost（文档）+ Uptime Kuma（状态页）~$180/年）。边界：25 人 + Intuit 会计网络 + 银行直连 + 工作流自动化 + 24/7 支持 → QBO Advanced；审计级记账 / 财报合规 → CPA + 正式核算系统；零运维 → IN 官方云版（免费档限客户数，2026-12 牌价）。"
---

# $456-4,080/年 → ~$100-180/年：VPS 自托管 Invoice Ninja 开源开票/轻记账系统，替代 QuickBooks Online 按月订阅 + 按人头档位 + 功能附加费（2026-08 涨价后 Simple Start $38 / Plus $140 / Advanced $340），2C4G 单机全功能（开票 + 收款 + 定期账单 + 费用 + 报表），省 78-96%

这个系列拆 SaaS 人头税拆到现在，轮到小企业软件账单里最顽固的一行——**开票与轻记账（invoicing / bookkeeping）**。[Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 替掉了 Okta，[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 替掉了 HubSpot，但"给客户开发票、收钱、记支出、看利润"这条链路，绝大多数团队还在付 Intuit 的 QuickBooks Online：2026-08 刚完成一轮全档涨价（Simple Start $30→$38、Plus $90→$140、Advanced $200→$340，2023 年牌价对照），5 人团队 Plus 档 $140/月 = **$1,680/年**，而且 Intuit 的套路是**按人头分档 + 功能做成附加费**（Bill Pay Elite $45/月、增强库存 $40/月），Intuit 每 1-2 年提价一次，账单只涨不跌。自托管的替代是 [Invoice Ninja](https://github.com/invoiceninja/invoiceninja)（invoiceninja/invoiceninja，9,660+ stars，2008 年起维护的 PHP/Laravel 单体）——$0 许可，2C4G VPS 一台全含 ~$100/年，单实例不限客户数。

## 一、算账：QuickBooks Online 2026 牌价怎么收钱

场景：一个 1-25 人的小企业 / 工作室 / 自由职业者，现在付的是 QBO（或同档的 Xero / FreshBooks）：

- **QBO 2026-08 官方牌价**（quickbooks.intuit.com/pricing，2026-12-29 核对）：
  - **Free $0**：2 个客户、发票 + 基础报表，够个人试水
  - **Simple Start $38/月**：1 用户 + 2 会计，开票 / 收款 / 银行流水 / 基础报表（2023-08 牌价 $30，Intuit 连涨三年到 $38）
  - **Essentials $85/月**：3 用户，加多币种、预约排期、工时进发票
  - **Plus $140/月**：5 用户，加项目盈利分析、预算、**库存跟踪**（2023-08 牌价 $90，涨 55% 才加到这个量）
  - **Advanced $340/25 用户**：25 用户 + 3 会计，工作流自动化、Excel 同步、建筑财务（2023-08 牌价 $200，涨 70%）
  - **新用户前 3 个月半价**：$19 / $42.50 / $70 / $170 每档——第二年直接跳回全价
  - **功能附加费**：Bill Pay Elite $45/月（仅 Advanced 免）、增强库存 $40/月（Simple Start/Essentials 加购）——QBO 把"账单应付"这类基础功能做成付费插件，这是 SaaS 的标志性手法
- **Xero / FreshBooks 同档**：~$27-97/月（2026 第三方快照），Xero 也按用户数分档，超人数要买"额外用户"

算账（月价 × 12 vs 自托管，QBO 第一年平均含 3 个月促销价）：

| 团队规模 | QBO 档位（2026-08 牌价） | 年成本 | QBO 第一年（含促销） | 自托管 IN（全含） | 省 |
|---|---|---|---|---|---|
| 1 人（+2 会计） | Simple Start $38/月 | **$456/年** | ~$399/年 | **~$100/年** | 78% |
| 3 人 | Essentials $85/月 | $1,020/年 | ~$914/年 | **~$100/年** | 90% |
| 5 人（有库存） | Plus $140/月 | **$1,680/年** | ~$1,470/年 | **~$180/年** | 89% |
| 25 人 | Advanced $340/月 | **$4,080/年** | ~$3,570/年 | **~$180/年** | 96% |

注意两点：其一，**QBO 的"省"是幻觉**——促销期一过全价恢复，且 Intuit 的涨价是单向的（2023→2026 全档 +8-19%），自托管账单则固定 ~$100-180/年；其二，QBO 按人头分档，第 6 个人出现就要从 Plus 跳档（QBO 每档只含 N 个用户，超额加购用户另收费），IN 单实例**不限客户数与内部用户数**（内部账号走同一实例，QBO 的"额外用户费"在 IN 里没有对应项）。

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner 2C4G VPS（~$80/年）**：官方最低要求 1GB RAM / 1 vCPU（2GB 推荐），PHP + MySQL + Redis 三件套在 2C4G 上富余，1-25 人规模同档无差别；4C8G（~$170/年）留给要同时跑 CRM / 文档的"全栈后厨"
- **R2 备份 ~$8/年**：每日 `mysqldump` + 附件卷加密上传
- **域名 ~$15/年**：in.example.com 一条 A 记录
- **$0 许可**：Elastic License v2 自托管商用免费（代价见"诚实限制"第 1 条）

**合计 ≈ $100/年（2C4G）→ 1 人省 78%、5 人省 89%、25 人省 96%**。团队从 1 涨到 25 人，QBO 账单从 $456 涨到 $4,080，自托管账单只涨 80%（换 4C8G）。

## 二、Invoice Ninja 是什么：9 年老兵 + Elastic License v2 的开源记账栈

- **invoiceninja/invoiceninja，Elastic License v2**（源码可用，非 OSI 开源，见限制 1；官网 invoiceninja.org 自我表述"Free to self-host · Elastic License v2"）。最新版 **v5.14.1（2026-11-27，GitHub v5-stable 分支）**，官网下载页当时还挂着 v5.13.19——引用版本以 GitHub releases 为准；发布节奏 = 小版本按月、修 Stripe 币种精度这类细节（2026-11-29 的提交就是 "Fixes for stripe currency precision"）
- **单体 PHP/Laravel + MySQL + Redis**：无微服务、无消息队列，官方 debian Docker 镜像内置 Chrome（PDF 生成）+ Saxon XSLT 引擎（e-invoice schema 校验），一个 4 容器 compose 全搞定；资源占用 1-2GB RAM，是这类 SaaS 替代里最轻的
- **开票全链路**：无限量报价单 / 发票 / 收款单 / 信用单，**定期发票（recurring）**，多币种 + Open Exchange 汇率自动更新（免费档够用），VAT/GST/销售税设置，电子发票（e-invoicing，Saxon 校验，欧洲 B2B 场景），**收款链接（payment links）+ 网关**：Stripe / PayPal / Authorize.net / 2Checkout / GoCardless 等，客户端在门户里直接付
- **轻记账**：费用（expenses）+ 供应商（vendors）+ 账单应付（bill pay）+ 项目 / 工时跟踪（项目计费直接进发票）+ 报表（利润表 / 资产负债表 / 应收应付 / 现金流 / 应收账龄）——覆盖"轻记账"口径，不是双式记账的正式核算系统（见限制 4）
- **客户门户 + 移动端**：客户端 Web 门户（查发票 / 付款 / 下载）+ 官方 iOS/Android App，**离线模式**（无网也能开票，联网后同步）——这点 QBO 移动端做不到
- **生态钩子**：REST API + webhooks + **MCP 支持（v5-stable 2026-11 新增）**——AI 编码 / 运维 agent 可以直接通过 MCP 协议查发票、建报价；邮件送达 / 退回 / 垃圾邮件状态回传（Mailgun webhook + SES SNS）；数据导入（QBO / Xero CSV）
- **运维面**：`docker compose pull && up -d` 升级、官方 INmanage CLI（更新 / 备份 / 监控一条龙）、社区论坛 + Slack 活跃

**生态位提醒**：这个赛道 2026-12 的格局——TabbyML 的 Tabby（自托管 Copilot 替代品）2026-12-09 被 owner 归档停更（最后版本 v0.32.0），SaaS 侧 Intuit 继续全档提价，自托管侧 IN 是**唯一 9 年以上维护史 + 官方 Docker + 9,600+ stars** 的记账主力。选它不是"最优对比"出来的，是"还活着、最顺手的"——与 GoAlert 一文的判断同构。

## 三、30 分钟部署：2C4G 单机 + 官方 debian 镜像

前提：Hetzner 2C4G（或同档），Docker + docker compose，Caddy（系统服务），域名 in.example.com。

**1. 拿官方 compose（debian 分支，现役维护线）**

```bash
cd /opt
git clone -b debian https://github.com/invoiceninja/dockerfiles.git invoiceninja
cd invoiceninja/debian
```

官方 compose 四容器：`app`（invoiceninja-debian）+ `nginx`（nginx:alpine 前端）+ `mysql:8` + `redis:alpine`，DB host 服务名 = `mysql`。

**2. .env（只填这些，其余走仓库模板默认值）**

```bash
cat > .env <<EOF
APP_NAME=InvoiceNinja
APP_ENV=production
APP_DEBUG=false
APP_URL=https://in.example.com
APP_KEY=$(docker run --rm invoiceninja/invoiceninja-debian:5.14 php artisan key:generate --show)
DB_CONNECTION=mysql
DB_HOST=mysql
DB_DATABASE=invoiceninja
DB_USERNAME=invoiceninja
DB_PASSWORD=<32 位随机串>
DB_ROOT_PASSWORD=<另一个 32 位随机串>
IN_USER_EMAIL=admin@example.com
IN_PASSWORD=<首次登录后立即改>
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=you@example.com
MAIL_PASSWORD=<SMTP 密码>
EOF
```

> `IN_USER_EMAIL` / `IN_PASSWORD` 是官方首次启动引导：容器首启自动建好管理员账号，之后删掉这两行（不设的话默认 admin@example.com / changeme!，务必改掉）。

**3. 钉版本 + 端口本地化（改 compose 两处）**

```yaml
services:
  app:
    image: invoiceninja/invoiceninja-debian:5.14   # 钉 5.14（2026-12-23 推送），勿用 latest
    # 其余按官方模板（env_file、volumes、depends_on）
  nginx:
    ports:
      - "127.0.0.1:8080:80"      # 只绑本机，80 口交给 Caddy
```

**4. TLS（Caddyfile，边缘终结）**

```
in.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

`docker compose up -d`，浏览器访问 https://in.example.com 完成初始化。TLS 在 Caddy 边缘强制（HTTP 自动 301），IN 内部保持 http，`REQUIRE_HTTPS` 留默认——**不要开**，否则 Caddy→nginx 的 http 跳会被 IN 误判成非 https 造成重定向环。

**5. 每日备份（mysqldump + 附件卷 → R2）**

```bash
# /etc/cron.d/invoiceninja-backup
0 3 * * * root cd /opt/invoiceninja/debian && \
  docker compose exec -T mysql mysqldump -u${DB_USERNAME} -p${DB_PASSWORD} invoiceninja \
  | gzip | rclone rcat r2:backup/invoiceninja/in-$(date +\%F).sql.gz
30 3 * * * root docker run --rm -v invoiceninja_app_storage:/s -v invoiceninja_app_public:/p \
  alpine tar -czf - /s /p | rclone rcat r2:backup/invoiceninja/media-$(date +\%F).tar.gz
```

**6. 调度器兜底**：定期发票 / 收款提醒 / 自动归档依赖 Laravel 调度器。官方镜像 entrypoint 带后台 worker；若观察到"定期发票没按时发"，crontab 加一行 `* * * * * cd /opt/invoiceninja/debian && docker compose exec -T app php artisan schedule:run >> /dev/null 2>&1`（幂等，重复跑无害）。

整台 VPS 内存占用 ~1-1.5GB，`curl https://in.example.com` 200 即完成。

## 四、从 QBO / Xero 迁移：一条 CSV 管道

**QBO 路线（最标准）**：

1. QBO：Settings → Advanced → Export Data，逐项导出 CSV：Customers、Invoices、Products & Services、Purchases & Expenses、Chart of Accounts
2. 官方导入工具 [`invoiceninja/invoiceninja-import`](https://github.com/invoiceninja/invoiceninja-import)（读 QBO/Xero CSV，生成映射配置）或 v5 内置 Data → Import（字段映射 UI）
3. **会计动作（别省）**：导入后核对**期初应收 / 应付余额**（QBO 的 outstanding invoices 必须一条不少进 IN），费用科目映射到 IN 的 expense + vendor
4. **并行 2-4 周**：QBO 只读保留，IN 跑满一个完整出账周期（含一次定期发票 + 一次收款），对平后停 QBO 订阅（Intuit 月付档按月取消，退款政策以取消当时条款为准）

**Xero / FreshBooks 难民**：同一条 CSV 管道；注意 **Xero 的 CSV 导出只有近 12 个月**，更早历史走 Xero API（免费额度够拉全量）或付费导出工具；FreshBooks 无此限制。银行流水三家都要手工 / OFX 导入（IN 无 QBO 级 bank feed，见限制 2）——迁移后把"银行 → IN 手工对账"设为每周固定 30 分钟动作，比 QBO 的"自动对账黑盒"其实更可控（你看得见每一笔匹配）。

**独立开发者 / 自由职业者**：无迁移成本，建客户列表 + Stripe 收款链接 + 定期发票模板，10 分钟上线，$0 许可 + ~$100/年基础设施，替代 QBO Free（2 客户封顶）+ Simple Start 的组合。

## 五、4 个诚实限制

1. **Elastic License v2 ≠ 开源（非 OSI）**：自托管、商用、内部使用全部免费，但两条红线——**不允许把 IN 本身做成托管 SaaS 转售给他人**（Extended Use 条款）、不允许删 license/版权标记。对照本系列：GoAlert 是 Apache-2.0（fork/闭源集成无 copyleft 义务）、Plane 是 AGPL（内部用无碍，SaaS 化须开源）——IN 在中间：**自用放心，转售不行**。9 年维护史 + 官方 Docker + 活跃论坛是这个选择换来的安全感
2. **无 QBO 级 bank feed**：QBO Essentials+ 的银行直连（Intuit 银行伙伴网络，流水自动拉取 + 自动归类）是核心卖点；IN 走 CSV / OFX 导入 + 手工匹配。如果你的现金流高度依赖"流水自动对账"，这是 QBO 最有说服力的保留理由——多数小企业的务实做法：每周一次批量导入，15 分钟搞定
3. **收款网关自备商户 key + 交易费照付**：Stripe（~2.9%+30¢/笔）、PayPal 等都要自己的商户账号；多币种汇率走 Open Exchange（免费档有调用次数限制，日常够用）。注意这笔费 QBO 同样收（QBO 自己的 payment processing 还更贵，~2.9%+30¢ 且锁死在 Intuit 渠道）——IN 只是"不加钱"，不是"免费收款"
4. **轻记账口径，非审计级财务核算**：IN 的报表 = 利润表 / 资产负债表 / 应收应付 / 现金流，覆盖 95% 小企业的管理账需求；但**没有完整双式审计轨迹**，正式财报、报税、外部审计仍要 CPA。另外 **v4 → v5 不是原地升级**（官方文档明确 warning），v4 老部署要重装 + 导入，升级前 `mysqldump`

## 六、4 条团队路线

1. **QBO 现役团队（最主流）**：按上文第四节一条 CSV 管道迁完，2-4 周并行；迁完账单从 $456-4,080/年 → ~$100-180/年，且 QBO 的"额外用户费""功能附加费"两个口子同时关掉
2. **Xero / FreshBooks 难民**：CSV 管道 + Xero API 补历史；迁移后每周 30 分钟银行流水手工对账，换取 90% 账单削减
3. **独立开发者全免费路线**：IN（$0）+ Stripe 收款（按笔付费，比 QBO 支付通道更便宜）+ [healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 监控 IN 实例存活（同 2C4G 第 3 个容器）——全套 ~$100/年，出账零平台费
4. **4C8G 全栈后厨（最省总账单）**：一台 4C8G 四件套——IN（开票 / 记账）+ [Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/)（CRM，替 HubSpot）+ [Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/)（文档，替 Confluence/Notion）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring-status-page/)（状态页），全 $0 许可，账单只剩 VPS + R2 + 域名 ≈ $180-200/年——一家小公司的"业务后台全家桶"

## 边界

- **25 人以上团队 + Intuit 会计网络（找会计 / 报税生态）+ bank feed + 工作流自动化 + 24/7 官方支持** → QBO Advanced，自托管的运维成本 + 能力缺口 > 节省的钱
- **审计级记账 / 财报合规（外部审计、上市公司口径、复杂多实体合并）** → CPA + 正式核算系统（IN 报表可作管理账输入）；纯个人财务用 [Firefly III](/zh/post/firefly-iii-self-hosted-vps/) 更对口
- **零运维诉求（不想养 MySQL/证书/实例，哪怕 ~$80/年）** → IN 官方云版 invoiceninja.com（免费档限客户数、付费档订阅制，2026-12 牌价），或直接接受 QBO 账单
- **<3 个客户且只要个发票工具** → QBO Free / 在线模板都行，不必为它开一台 VPS

**一句话**：开票记账是"按月订阅 + 人头分档 + 功能附加费 + 周期性涨价"四重叠加的 SaaS，Invoice Ninja 用一台 2C4G 把它打回 ~$100/年——代价是 bank feed 靠手工、记账口径停在轻记账、许可是 Elastic 不是 OSI；1-25 人小企业、自由职业者、没有强合规诉求的，就是 78-96% 账单削减的干净解法。

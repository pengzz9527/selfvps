---
title: "$1,620-4,200/年 → ~$155-180/年：VPS 自托管 Mautic 开源营销自动化，替代 Mailchimp 按联系人分档计费 + Premium $350/月起（2027-01 核对：10k 联系人 Standard $135/月 = $1,620/年、Premium $350/月 = $4,200/年；50k 联系人 Standard $450/月；100k 联系人 $800/月 = $9,600/年；发送上限 10x/12x/15x，退订联系人也计费），2C4G/4C8G 单机全含，省 89-96%"
date: 2027-01-01T10:20:00+08:00
lastmod: 2027-01-01T10:20:00+08:00
slug: vps-mautic-selfhosted-mailchimp-alternative
tags:
  - "mautic"
  - "marketing-automation"
  - "email-marketing"
  - "mailchimp-alternative"
  - "selfhosted"
draft: false
image: /images/posts/vps-mautic-selfhosted-mailchimp-alternative/featured.png
description: "Mautic（mautic/mautic，GPLv3，2014 年起 13 年维护，~11,000 stars（2026-11 多源快照 10,951-11,015），7.2.4 为当前稳定版（7.x 系列 2026-01 首发、7.2 为 LTS 线，要求 PHP 8.2-8.5 + MySQL 8.4/MariaDB 10.11+；7.2.2 安全版 2026-10-26 修复 campaign 导入 RCE + Twig 沙箱逃逸 + 联系人查找 SQL 注入 CVE-2026-115190/191））是 Mailchimp / Klaviyo 一档营销自动化 SaaS 的自托管替代。营销账单是唯一随你列表规模线性变贵的 SaaS 行：Mailchimp 2027-01 核对牌价（mailchimp.com/pricing/marketing 2026-11/12 四次公开读取交叉验证，USD、月付）——Free 0-250 联系人（500 封/月、250/天）、Essentials $13/月（0-500）→ $110/月（5,001-10,000）→ $385/月（封顶 50k）、Standard $20/月（0-500）→ $135/月（10k）→ $450/月（50k）→ $800/月（封顶 100k）、Premium $350/月起（0-10k 起售）→ 25k 标准价 $620/月（前 12 个月 15% off = $527）→ 200k+ 只走销售；发送上限 = 10x/12x/15x 联系人档；退订和非订阅联系人都计入计费；SMS 是付费附加；15% 前 12 个月优惠（10k+）。自托管全含 = Hetzner 2C4G（~$80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $103/年（4C8G 全栈 ~$180/年），发送另计（Amazon SES us-east-1 $0.10/千封：10k 联系人 × 每周 1 次 newsletter ≈ 52 万封/年 ≈ $52/年），合计 ~$155/年（2C4G）→ 10k 联系人省 Standard 90%、省 Premium 96%；50k 联系人省 93%；100k 联系人（$9,600/年）省 93%。30 分钟部署：官方 Docker 镜像 + MariaDB 双容器 compose + 配 SMTP（SES）+ 4 条 cron；联系人从 Mailchimp API/CSV 直接导入。4 个诚实限制（7.x 首发不到一年、Marketplace 插件装完不校验版本兼容、官方文档要求先在 staging 测；PHP+MySQL 栈比 Go 单二进制重；无内置高送达率发信设施：SPF/DKIM/DMARC + 域名预热自己扛；GPLv3 无厂商 SLA、官方托管（Dropsolid）~€247.50/月起、ELTS $2,000/年起）。4 条路线（Mailchimp 90 天内续费者：自建 + SES 并行 2 周验证送达后在续期日前取消；<1k 联系人纯 newsletter：用 Listmonk 单 Go 二进制（1C1G 直接跑）；电商购买归因：Klaviyo 数据模型仍最强；多通道 SMS：Mautic SMS 通道 + Twilio 而非 Mailchimp 付费附加）。边界：>200k 联系人想走 Mailchimp 销售价 + 专属发信 IP、要 24/7 厂商支持/SSO/合规报告 → 留 SaaS；<1k 联系人 → 省得有限，Listmonk 更合适。"
---

# $1,620-4,200/年 → ~$155-180/年：VPS 自托管 Mautic 开源营销自动化，替代 Mailchimp 按联系人分档计费 + Premium $350/月起（2027-01 核对：10k 联系人 Standard $135/月 = $1,620/年、Premium $350/月 = $4,200/年；50k 联系人 Standard $450/月；100k 联系人 $800/月 = $9,600/年；发送上限 10x/12x/15x，退订联系人也计费），2C4G/4C8G 单机全含，省 89-96%

这个系列拆 SaaS 账单拆到现在，轮到营销——**营销自动化**。几乎所有做 newsletter / 电商 / 获流的团队都在 Mailchimp 上有一行"按联系人"的账单：列表越大档越贵，**退订的联系人也算钱**，想上自动化流程要么 Essentials 的 4 步封顶、要么直接跳到 Premium 的 $350/月起步。自托管替代是 [Mautic](https://github.com/mautic/mautic)（GPLv3，2014 年起 13 年维护、~11,000 stars、7.2.4 当前稳定版）——$0 许可，一台 2C4G VPS 基础设施全含 ~$103/年，**账单不随列表规模增长**，只随实际发送量（SES $0.10/千封）：[Listmonk](/zh/post/vps-listmonk-selfhosted-email-marketing/) 解决了"纯 newsletter 发信"，Mautic 解决的是上面那一层——campaign 编排、欢迎流、弃单流、线索评分、分群、多渠道，即 Mailchimp Standard/Premium 真正在卖的东西。

## 一、算账：Mailchimp 2026/2027 牌价怎么收钱

2027-01 核对（mailchimp.com/pricing/marketing 牌价，USD、月付，经 2026-11-20 / 11-24 / 12-06 / 12-16 四个公开读取交叉验证）：

- **Free：$0**，0-250 联系人、500 封/月（250/天）、1 个 audience、1 个 seat——超限直接暂停发送，不是按量
- **Essentials**（3 seats，10x 发送上限）：0-500 = **$13/月**；1,501-2,500 = $45/月；5,001-10,000 = **$110/月**；封顶 50k = $385/月
- **Standard**（5 seats，12x 发送上限）：0-500 = **$20/月**；2,501-5,000 = $100/月；5,001-10,000 = **$135/月**；10,001-15,000 = $230/月；50k = $450/月；封顶 100k = **$800/月**
- **Premium**（不限 seats，15x 发送上限，含 SSO）：**$350/月起**（0-10k 档就这个价）；25k 联系人标准价 $620/月（前 12 个月 15% off = $527/月）；200k+ 只走销售
- **计费规则三刀**：① 按**存储联系人**计，退订/非订阅联系人照算（"清干净"才有用）；② 发送上限 = 10x/12x/15x 联系人档，旺季超了按 add-on 联系人块加钱（不暂停）；③ SMS/MMS 是付费附加（MMS 仅美/加），Transactional email 也是 Standard/Premium 上另计的附加
- **优惠**：10k+ 联系人前 12 个月 15% off（Essentials/Standard/Premium），第 13 个月起回标准价；年付只走销售（Standard/Premium 10k+）

**场景账单**（月付 × 12，标准价）：

- 5,000 联系人，Standard = $100/月 = **$1,200/年**
- 10,000 联系人，Standard = $135/月 = **$1,620/年**；Premium = $350/月 = **$4,200/年**
- 50,000 联系人，Standard = $450/月 = **$5,400/年**
- 100,000 联系人，Standard = $800/月 = **$9,600/年**（再往上没有 Standard 了，只有 Premium 销售价）

注意一个反直觉点：Premium 的 $350/月**起售价**（0-10k 联系人）就比 Standard 10k 联系人（$135/月）贵 2.6 倍——买 Premium 不为发送量，为的是 SSO / 不限 seats / 客户成功。这就是自托管最大的省点。

## 二、Mautic 是什么：13 年开源营销自动化

[Mautic](https://github.com/mautic/mautic)（mautic/mautic，**GPLv3**，2014 年首发，~11,000 stars（2026-11 快照 10,951-11,015），由 Open Source Collective 治理）是 Drupal 8 时代起步、现基于 Symfony 的全功能营销自动化：

- **Campaign 画布**：拖拽式编排——来源（segment / 表单 / API）→ 决策（是否打开、点击、属性条件）→ 动作（发 email、打 tag、加分、webhook）；**无步骤数上限**（Mailchimp Essentials 的 4 步封顶在这里不存在）
- **分段/受众**：动态 segment（属性 + 行为 + 时间窗），lead scoring / points 内置
- **表单 + 落地页**：自托管表单自带（Mailchimp 的嵌入表单走它的 JS）
- **多渠道**：email 核心（模板 + A/B 测试）；SMS/push/notifications 走渠道配置或插件
- **集成**：REST API 全量开放、webhooks 出方向、CRM 同步插件（Salesforce/HubSpot 一档）
- **多用户角色** + 审计；官方 managed 托管（Dropsolid）~€247.50/月起——注意：**托管不是免费替代，自托管才是 $0 许可那条路**

**版本线（2027-01）**：

| 版本 | 状态 | 要求 |
| --- | --- | --- |
| 5.2 (LTS) | 安全支持到 2026-06-30，ELTS 付费延到 2027 起 | PHP 8.1-8.3 |
| 6.0 (LTS) | 安全支持到 2026-09-30 | PHP 8.3 |
| **7.2.4（当前稳定）** | 7.x 系列 2026-01 首发，7.2 = LTS 线 | PHP 8.2-8.5 + MySQL 8.4 / MariaDB 10.11+ |
| 8.0.0-alpha | 开发中（"Antila Edition"），首发目标 2026-08 已错过、现滚动产出 | PHP 8.4+ |

7.2.2（2026-10-26）是安全版：campaign 导入 RCE、主题模板 Twig 沙箱逃逸、联系人查找 SQL 注入（CVE-2026-115190/191），7.2.4 已覆盖——**上 7.x 就盯住安全版**，这是下面限制的 #1。

## 三、部署：30 分钟，双容器 + 4 条 cron

规格：**2C4G Hetzner（~$80/年）** 跑 1-5k 联系人足够（Mautic 空闲 ~500MB、campaign 触发高峰 1-2GB）；**4C8G（~$180/年全栈口径，含 R2 ~$8/年 + 域名 ~$15/年）** 给 10k+ 联系人或多通道。官方 Docker 镜像（mautic/mautic，7.x 线）+ MariaDB 10.11 双容器 compose（Caddy 反代 HTTPS）：

```yaml
# docker-compose.yml（sketch，完整版见官方文档）
services:
  db:
    image: mariadb:10.11
    environment:
      MARIADB_ROOT_PASSWORD: <root>
      MARIADB_DATABASE: mautic
      MARIADB_USER: mautic
      MARIADB_PASSWORD: <dbpass>
    volumes: [dbdata:/var/lib/mysql]
  mautic:
    image: mautic:7.2
    depends_on: [db]
    environment:
      MAUTIC_DB_SERVER: db
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_NAME: mautic
      MAUTIC_DB_USER: mautic
      MAUTIC_DB_PASSWORD: <dbpass>
      MAUTIC_TRUSTED_PROXIES: 172.16.0.0/12
      PHP_TIMEZONE: "America/New_York"
    ports: ["127.0.0.1:8080:80"]
volumes:
  dbdata:
```

- **cron（4 条，裸机 composer 安装必须手写；官方镜像 entrypoint 已内置）**：`mautic:segments:update`、`mautic:campaigns:update`、`mautic:campaigns:trigger`、`mautic:messages:send`（每分钟/分钟级）
- **SMTP / 送达**：admin → configure → email → SMTP 填 Amazon SES（`email-smtp.us-east-1.amazonaws.com:587`）；**你自己的域名配 SPF/DKIM/DMARC**，新域预热 2-4 周再放量——送达是你自己的责任，见限制 #3
- **迁移**：Mailchimp 端走 API（`/contacts/all` + tag）或 UI 导出 CSV → Mautic 导入（contacts 全量 + 列表映射为 Mautic lists，tags → Mautic tags）；先导 10% 灰度发 1 封验证链接追踪 + 退订页
- **发送账单**（SES us-east-1 $0.10/千封，2026-12 牌价）：10k 联系人 × 每周 1 newsletter ≈ 52 万封/年 ≈ **$52/年**；月更 ≈ $13/年；25k 联系人周更 ≈ $130/年。**列表翻倍，发送账单翻倍（还是几美元到几十美元），而 Mailchimp 的账单是换档跳价**

## 四、4 个诚实限制

1. **7.x 首发不到一年，生态在追**：Marketplace 插件走 Composer 安装且**官方文档明说"尚未校验版本兼容性，每个插件先在 staging 测"**；7.2.2/7.2.4 连着两个安全版（RCE / Twig 沙箱 / SQLi）说明攻击面是真实的——你要么跟住 patch 节奏，要么停在旧版吃洞。
2. **PHP+MySQL 栈比二进制工具重**：4 条 cron + queue worker + composer/npm 资产构建，4C8G 才算富余；对比 [Listmonk](/zh/post/vps-listmonk-selfhosted-email-marketing/)（Go 单二进制，1C1G 直接跑）——Mautic 是"重装备"，1k 以下列表用它属于杀鸡用牛刀。
3. **无内置高送达率发信设施**：Mautic 是编排器不是邮箱。Mailchimp 的发信 IP/域名信誉是它基础设施养出来的，自托管你要自己扛 SPF/DKIM/DMARC + 预热纪律 + 退订/投诉率监控；SPF 配错就是进垃圾箱，第一周发信量压着走。
4. **GPLv3 + 无厂商 SLA**：社区版 $0 但无 SLA；要厂商服务就是 Dropsolid 托管 ~€247.50/月起（比 Mailchimp 贵了，别走这条）或 ELTS 扩展安全支持 $2,000/年起（非成员价）——自托管的价值前提是"运维是你自己"。

## 五、4 条路线（按你的场景选）

1. **Mailchimp 10k+、90 天内续费**：上 2C4G/4C8G 自建 Mautic + SES → 并行 2 周（同一批联系人两边都发，比送达率 + 退订率）→ 续期日前取消（年付/15% 优惠期第 13 个月回价是主要成本，拖不起）
2. **<1k 联系人、纯 newsletter**：别上 Mautic，[Listmonk](/zh/post/vps-listmonk-selfhosted-email-marketing/)（单 Go 二进制 + Postgres，1C1G，$0-5/月）覆盖 campaign/订阅者/自动化，年省 $180-600 已经到顶了
3. **电商（Shopify/WooCommerce）购买归因**：Klaviyo 的数据模型（purchase/refund 归因、cohort）仍是电商最强；Mautic + WooCommerce 插件能跑流程但丢了归因与预置电商模板——电商重度场景留 Klaviyo，营销运营场景上 Mautic
4. **email + SMS 多通道**：别买 Mailchimp 的 SMS 付费附加（不透明计价），Mautic SMS 通道接 Twilio（美区出站 ~$0.0079/条，10k 条/月 ≈ $79/月）——通道费透明且按量

## 边界：什么时候留 SaaS

>200k 联系人要 Mailchimp 销售价 + 专属发信 IP；要 24/7 厂商支持 / SSO / 合规报告（Premium 卖点）；或者电商归因依赖 Klaviyo 生态——这些场景 SaaS 的溢价买的是责任转移。其余：列表越大、越"理所当然"，越该把这一行账单搬进 $155-180/年 的自托管盒子。

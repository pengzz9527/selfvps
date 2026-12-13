---
title: "$12,300/年 → $80/年：VPS 自托管 Twenty 自建开源 CRM，替代 HubSpot/Salesforce，AGPL-3.0 无席位上限"
date: 2026-12-13T10:20:00+08:00
lastmod: 2026-12-13T10:20:00+08:00
slug: vps-twenty-selfhosted-crm-alternative
tags:
  - "twenty"
  - "crm"
  - "hubspot"
  - "salesforce"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-twenty-selfhosted-crm-alternative/featured.png
description: Twenty（AGPL-3.0 核心 + 应用例外，GitHub 62k+ stars）在 2C4G VPS 上 $0 边际成本替代 HubSpot Sales Hub Professional（10 席 $90/席/月 + $1,500 onboarding = 首年 $12,300）、Salesforce Pro Suite（$12,000/年，API 另加 $25/席）与 Pipedrive Growth（$4,680/年）；比同代码 SaaS 的 Twenty Cloud Pro（$1,080/年）省 92%。30 分钟部署：docker compose 四容器（server 3000 回环 + worker + pg16 + redis noeviction，钉 twentycrm/twenty:v2.70.0，安装脚本只收完整 tag 不收 latest），Caddy ACME 边缘；.env 三件套（ENCRYPTION_KEY 为私钥级、PG 密码禁特殊字符、SERVER_URL 必须非空）；3 告警（Kuma /healthz、卷 >80%、Healthchecks 死信 26h）+ 夜间 pg_dump -Fc + 附件卷与 .env restic→R2 零出口 + 月度 5433 恢复演练 + FALLBACK_ENCRYPTION_KEY 零停服轮换；5 坑（3000 裸奔 = 公共多租户 CRM、丢 key = OAuth/TOTP 密钥全废、:latest + 破坏性变更、空字符串 = 已配置、worker 缺失 = 任务静默堆积）；版本注：钉 v2.70.0（2026-12-07）；边界：SSO-SCIM/审计/SLA → Organization 许可 $19/席（自托管）或 Cloud $39/席，<3 人 → HubSpot Free / Pipedrive Lite。RAM-before-cores；dark gradient covers zh/en。
---

# $12,300/年 → $80/年：VPS 自托管 Twenty 自建开源 CRM，替代 HubSpot/Salesforce，AGPL-3.0 无席位上限

这个系列此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[AnythingLLM](/zh/post/vps-anythingllm-selfhosted-glean-alternative/) 的企业检索、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名、[Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM、[Appsmith](/zh/post/vps-appsmith-selfhosted-retool-alternative/) 的内部工具全部搬到了自有机房。还有一张 SaaS 账单是团队里最贵的之一——**CRM**。

CRM 这张账单有三个隐性抽税点：

1. **按席位计费且功能分档**：HubSpot 的 sequences/forecasting 锁在 $90/席/月的 Professional 档，还强制收一次性 onboarding 费；Salesforce 连 API 都要 $25/席/月另买；
2. **客户数据放第三方的服务器**：公司最核心的资产——客户联系方式、商机、成交金额、沟通记录——全部存在别人的机房里，换供应商 = 导出、清洗、再导入；
3. **升级即涨价**：SaaS 的定价页每半年重排一次，席位、功能、add-on 三管齐下，账单只涨不跌。

今天把 CRM 也搬上 VPS：**Twenty——开源的 Salesforce 替代（AGPL-3.0，GitHub 62k+ stars），2C4G 机器、四容器、$0 license、无席位上限。**

## 一、算账：一个 10 人销售团队在 CRM 上花多少

2026 年公开价目（年付口径）：

| 产品 | 档位 | 单价 | 10 席 × 1 年 | 附加成本 |
| --- | --- | --- | --- | --- |
| HubSpot | Sales Hub Professional | $90/席/月 | $10,800 | **强制**一次性 onboarding $1,500 → 首年 $12,300 |
| Salesforce | Pro Suite | $100/席/月 | $12,000 | Web Services API 另 $25/席/月 → $15,000 |
| Pipedrive | Growth | $39/席/月 | $4,680 | 自动化/邮件序列从此档起 |
| Zoho CRM | Standard | $14/席/月 | $1,680 | — |
| **Twenty Cloud** | Pro | $9/席/月 | $1,080 | 同一套代码的 SaaS 托管 |

注意两个细节：HubSpot 把"混合档位"的规则做得很狠——账号里混用档位时全部席位按最高档重定价，第一次账单才被发现；Salesforce 的 API 是付费 add-on，意味着任何自动化集成都要在 $12,000 之上再加 $3,000/年。

自托管口径：

```
2C4G VPS（Hetzner CAX21 档 ≈ $6-7/月）≈ $80/年
+ 域名 $10/年 + R2 备份（几十 GB 内）≈ $5/年
= 一年 $95 上下
+ license $0（AGPL-3.0），无席位上限——10 席还是 100 席，账单不变
```

**HubSpot Professional 首年 $12,300 → ~$95，省 99%；Salesforce Pro Suite $12,000 → ~$95，省 99%；甚至只和「同一套代码的 SaaS」Twenty Cloud Pro（$1,080/年）比，也省 92%。** 而且边际成本逻辑成立：如果 VPS 上已经跑着 [n8n](/zh/post/n8n-ai-automation-workflows/)、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/)、[VictoriaMetrics](/zh/post/vps-victoriametrics-selfhosted-metrics-store/)，Twenty 是 $0 增量——CRM 里的 AI 功能（摘要、下一步建议、自动跟进草稿）直接指向自己的推理服务，$0.17-0.35/M 输出 token，而不是 HubSpot Credits 的计量收费。

## 二、Twenty 是什么，能不能替代

[Twenty](https://twenty.com) 定位就是"open alternative to Salesforce, designed for AI"：

- **数据模型可塑**：公司/联系人/商机之外，自定义对象、字段、视图全部代码化（TypeScript），CRM 可以长业务自己的样子；
- **工作流 + AI agents**：自动化流程（触发器 → 动作）内置，AI 任务（邮件摘要、商机评分、跟进草稿）可挂本地 LLM；
- **邮件/日历双向同步**：Google Workspace 与 Microsoft 365 收件箱/日历直接嵌在 CRM 界面里，客户沟通记录自动挂到对应记录上；
- **API 全开**：REST + GraphQL + Webhook，CLI/SDK 都是 MIT，可以像开发自己的后端一样开发 Twenty 上的应用；
- **导入器**：CSV、HubSpot、Salesforce 导出文件直接迁入，换供应商的迁移成本被压到一次导入。

**许可证是本篇重点，商业用户必看**：Twenty 核心是 AGPL-3.0，但带了一个"应用例外"（Twenty Application Exception）——**你通过公开 REST/GraphQL API/Webhook 构建的应用，不继承 AGPL，可以用任意许可证（包括闭源）发布**。CLI、SDK、UI 组件库都是 MIT。只有文件头标了 `/* @license Enterprise */` 的代码走商业许可。也就是说：**用 Twenty 做内部 CRM、甚至给外部系统提供 API，AGPL 传染性问题基本不存在；把 Twenty 本体改代码后对外提供网络服务才触发 AGPL 义务。**

技术栈与资源口径：官方部署是 **4 容器**——Twenty server（Node，3000 端口，/healthz 健康检查）+ worker（`yarn worker:prod`，跑 flows/AI 任务/通知，禁迁移与 cron）+ PostgreSQL 16 + Redis 8（`noeviction`）。官方下限 **2GB RAM**，本系列 2C4G 档位（Hetzner CAX21 档）宽裕，idle 合计约 1.2-1.5GB。

版本/价格档位对照（2026，Twenty 官方定价页 + 自托管许可）：

| 档位 | 价格 | SSO | 关键限制 |
| --- | --- | --- | --- |
| **自托管 Free（AGPL）** | $0 | 无 | 角色只有 Admin/Member；**SSO/审计日志/行级权限 2026-08 起归入付费许可** |
| 自托管 Organization 许可 | $19/席/月（年付） | SAML/OIDC + 审计日志 + 行/字段级权限 | 仍是自己部署，key 过期功能停、数据留 |
| Twenty Cloud Pro | $9/席/月（年付 $12 月付） | 无 | 共享云、API 限频 50/min |
| Twenty Cloud Organization | $39/席/月 | SAML/OIDC + 审计日志 | 共享云 |
| Enterprise | $50k/年起 | SSO + SCIM + IP 白名单 + SLA + 单租户隔离 | 销售谈判 |

判断一句话：**标准销售 CRM 场景（客户/商机管道、自动化、邮件同步、自定义对象、REST API）自托管 Free 版全够且无席位上限；InfoSec 要 SSO/审计/行级权限，买 $19/席/月的 Organization 自托管许可（数据仍在自己机器上），或上 Cloud——而不是回 HubSpot/Salesforce。**

## 三、30 分钟部署：2C4G VPS + Docker

### 3.1 机器准备

Hetzner CAX21（2C4G，~$6/月）或本系列任何一台 2C4G 机器，目录 `/opt/twenty`。磁盘 10GB 起步（附件卷会涨，后面切 R2）。

### 3.2 安装脚本（钉版本）

官方一行脚本，**只收完整 release tag（如 `v2.70.0`），`latest`/`v2` 这类别名直接拒绝**：

```bash
VERSION=v2.70.0 bash <(curl -sL https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/scripts/install.sh)
```

它会从 `twenty/v2.70.0` git tag 拉取配套的 `docker-compose.yml` + `.env.example` 到当前目录（v2.9.0 之前的老版本没有配套 tag，脚本不支持，需要手动下载）。

### 3.3 编辑 `.env`（三个坑都在这一页）

```bash
cd /opt/twenty
# 1) ENCRYPTION_KEY：openssl rand -base64 32
#    私钥级——丢了 = 数据库里所有 OAuth token / TOTP / app 变量全部解不开
# 2) PG_DATABASE_PASSWORD：openssl rand -hex 32
#    禁 @ / # % 等字符：密码原样拼进 DSN，特殊字符直接断连接串
# 3) SERVER_URL=https://crm.example.com（必须非空，见坑 4）
# 4) TAG=v2.70.0
```

另外注意：compose 里 **没有 `:-` 默认值的变量（SERVER_URL、STORAGE_S3_* 系列）会以空字符串下发**，而 server 把空字符串当"已配置"处理——用 `STORAGE_TYPE=s3` 时 `STORAGE_S3_NAME` 留空 = 所有上传全挂；用 `local` 就只留 `STORAGE_TYPE=local` 一行即可。

### 3.4 启动 + 回环反代

```bash
docker compose up -d
```

四个容器起来后：server（3000）→ Kuma 探 `/healthz`；**compose 里把端口绑到回环**：

```yaml
ports:
  - "127.0.0.1:3000:3000"
```

Caddy 边缘（ACME 自动证书，本系列标准）：

```
crm.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

首次访问 → 创建 workspace + 管理员账号。然后进管理面板**关闭公开注册**——Twenty 的 workspace 是"被邀请加入"模型，开放注册的实例等于公共多租户 CRM（坑 1）。

邮件/日历同步（可选）：`.env.example` 里 `AUTH_GOOGLE_*`、`MESSAGING_PROVIDER_GMAIL_ENABLED`、`CALENDAR_PROVIDER_GOOGLE_ENABLED`、`EMAIL_*`（SMTP）默认全部注释。启用邮箱双向同步要**自己注册 GCP OAuth 应用（或 Azure 应用注册）**拿 client id/secret 回填——不配是静默不工作，配错也是静默失败，不会报错。

### 3.5 资源足迹（2C4G 实测口径）

idle：server ~0.4-0.6G + worker ~0.3-0.5G + pg16 ~0.1-0.2G + redis ~0.05G ≈ **1.2-1.5G p95**，4G 内存对升级时的迁移窗口（server 启动跑 db migrations，worker 已禁迁移避免双跑）留足余量。附件多了把 `STORAGE_TYPE` 切 R2/MinIO（`STORAGE_S3_*` 全字段必填），本地卷只留热数据。

## 四、监控 + 备份三件套

**三告警**：

| 告警 | 规则 |
| --- | --- |
| Kuma HTTP | `https://crm.example.com/healthz` == 200，连续 2 次失败报警 |
| 磁盘 | `/opt/twenty` + `db-data` / `server-local-data` 卷 >80% critical |
| Healthchecks 死信 | 备份 job 26h 未 ping 报警（备份 job 失败 ≠ 应用挂了，必须独立死信） |

worker 没有对外健康端点，Kuma 补一条容器存活探测（`docker inspect` state = running）盖住"worker 死了但 /healthz 还绿"的场景（坑 5）。

**夜间备份**（restic → R2，$0 出口）：

```bash
docker exec twenty-postgres pg_dump -Fc -U postgres twenty > /opt/twenty-backup/twenty_$(date +%Y%m%d).dump   # 写进 crontab 时 % 需转义为 \%
# 附件卷（STORAGE_TYPE=local 时）
docker run --rm -v twenty_server-local-data:/data -v /opt/twenty-backup:/out alpine tar czf /out/attachments.tgz -C /data .
# 密钥页随备份走
restic backup /opt/twenty-backup /opt/twenty/.env
```

**月度恢复演练**（5433 干净机）：`pg_restore` 恢复 + 还原 `server-local-data` + `.env`（ENCRYPTION_KEY 必须匹配原实例），登录 → 打开任意记录 → 确认附件不 404、OAuth 同步 token 能正常回调。

**密钥轮换（零停服）**：官方支持双 key 过渡——旧 key 放 `FALLBACK_ENCRYPTION_KEY`、新 key 写 `ENCRYPTION_KEY`，worker 后台逐条重加密，跑完再撤旧 key。ENCRYPTION_KEY 是本实例最像"私钥"的东西，年度轮换写进 runbook。

## 五、五个坑

1. **3000 裸奔 = 免费公共多租户 CRM**：不绑回环 + 不关注册，任何人都能创建/加入 workspace，你的客户名单、商机金额、沟通记录对全互联网可见——和 Chatwoot 裸 3000 同一类事故，但丢的是 CRM 里最值钱的数据。
2. **丢 ENCRYPTION_KEY = 数据库里的密钥全废**：OAuth token、TOTP、app 变量靠它加密，key 丢了数据行还在但全部解不开，等于实例报废——Cal.com `SECRET_KEY_BASE`、Chatwoot `SECRET_KEY_BASE` 是同一事故类。`.env` 必须随 restic 备份 + 纸质/密码管理器双份。
3. **:latest + 无备份升级**：安装脚本明确拒绝 `latest`；v2.x 滚动升级有破坏性变更（例如 2026-08 起 SSO 从免费自托管版移入付费许可，升级后发现"功能没了"其实是边界变了）。标准动作：升级前 `pg_dump -Fc` + 上一版镜像 tag 留 7 天。
4. **空字符串 = 已配置**：`SERVER_URL`/`STORAGE_S3_*` 这类无默认值变量留空时，server 按"配了个空值"处理——SERVER_URL 为空会让 OAuth 回调 URL、通知链接全错；S3 模式下 `STORAGE_S3_NAME` 为空 = 所有上传 404。PG 密码带 `@`/`#`/`%` 则 DSN 直接断。
5. **worker 缺失 = 任务静默堆积**：flows、AI 任务、通知全部走 worker 容器；worker 挂掉（OOM/镜像拉取失败）时 server 的 `/healthz` 照样 200，Kuma 全绿但自动化全停——OpenProject sidekiq 缺失的同类事故。靠"容器存活 + 死信"双保险盖住。

## 六、版本注

钉 **v2.70.0**（2026-12-07 发布的最新稳定版）；安装脚本按 `twenty/v2.70.0` tag 拉配套 compose，升级时换 `VERSION=` 重跑脚本 + 先 `pg_dump`；上一版镜像保留 7 天。

## 七、边界：什么时候留在 SaaS

- **>50 席位 / InfoSec 要 SSO-SCIM / 审计日志 / 99.9 SLA / HIPAA** → Twenty Organization 自托管许可（$19/席/月年付，数据仍在自己机器上）或 Cloud Organization（$39/席）；单租户隔离 + SCIM + IP 白名单 + 定制 SLA 才到 Enterprise（$50k/年起）；
- **<3 人、只想画管道** → HubSpot Free（2 席免费）或 Pipedrive Lite（$14/席/月年付）比养一台 VPS 便宜；
- **重度营销自动化 / 依赖 HubSpot Marketplace 与 Salesforce AppExchange 生态** → 留在供应商生态，Twenty 是"CRM + 轻量工作流"，不是全合一套件；
- **CRM 要和 [Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/)（合同）、[Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/)（会议）、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/)（支持）联动** → 自托管 Twenty 的 REST API 接 n8n 全内部闭环，零许可费。

CRM 是"客户关系 + 营收"这两样数据放第三方服务器放得最久的一类——搬回自己机器的收益，也是这个系列里最直接的。

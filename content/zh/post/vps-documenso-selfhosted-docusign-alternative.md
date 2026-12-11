---
title: "$4,500/年 → $360/年：VPS 自托管 Documenso 做团队电子签名，替代 DocuSign"
date: 2026-12-11T09:00:00+08:00
lastmod: 2026-12-11T09:00:00+08:00
slug: vps-documenso-selfhosted-docusign-alternative
tags:
  - "documenso"
  - "docusign"
  - "esignature"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-documenso-selfhosted-docusign-alternative/featured.png
description: 15 人团队用 DocuSign：Standard 预付费 $25/人/月，年账单 $4,500；Personal 版虽然 $10/人/月但每月只有 5 个信封额度，团队一共享就击穿。Documenso 是开源（AGPLv3）电子签名工具，Docker Compose 起 app + worker + Postgres + Redis，签名流程 100% 留在自有机房：SMTP 发信、PKCS#12 数字签名证书、REST API + Webhooks、模板与签署顺序，能覆盖 DocuSign Standard 95% 的功能。本文完整流程：2C4G VPS 上固定 v2.22.0，Caddy ACME 反代 3000 只绑 loopback，openssl 生成 cert.p12 挂载（chown 1001 + chmod 400），BACKGROUND_JOBS_PROVIDER=local 切断对 Inngest SaaS 的隐性依赖；监控三件套（Kuma HTTP、磁盘 >80%、Healthchecks 26h dead-man）+ restic 每日备份（pg_dump 优先）推 R2 按 GB 计费、0 出口流量。3000 端口暴露的代价是全网免费多租户签名服务，忘配签名口令的代价是生成 PDF 不带数字签名。VPS 月成本约 $30，一年 $360，比 DocuSign 省 92%。含 DocuSign 定价拆解、升级/回滚策略、5 个坑与边界。
---

我们此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-confluence-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-jira-alternative-selfhosted/) 的项目管理、[vLLM](/zh/post/vps-vllm-open-webui-selfhosted-llm/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-mautic-alternative/) 的客户支持和 [AnythingLLM](/zh/post/vps-anythingllm-selfhosted-glean-alternative/) 的企业检索全部搬到了自有机房。但还有一个 SaaS 账单每个月都在悄悄抽走真金白银——**电子签名**。

合同、NDA、入职文件、供应商报价，一年几十个签署信封。今天把最后一块拼图补上：**用 Documenso 自托管替代 DocuSign**。

## 一、算账：一个 15 人团队在 DocuSign 上花多少

先拆解 DocuSign 现行定价（公开价目，2026）：

| 方案 | 价格 | 关键限制 |
| --- | --- | --- |
| Personal | 约 $10/人/月（年付） | **每月仅 5 个信封**，基本只能签 |
| Standard 预付费 | 约 $25/人/月（年付） | 100 个基础信封/月/人 |
| Standard 月付 | 约 $45/人/月 | 同上，月付溢价 |
| Business Pro 预付费 | 约 $40/人/月起 | 附加字段、批量、API 额度 |
| Enhanced / 合规版 | 更高 | 审计追踪、eIDAS 等级 |

关键限制不是价格，是 **信封额度**（envelope）：Personal 版每月 5 个信封，团队一共享、一人发 3 份文件就直接击穿，只能升级；Standard 版 100 个/月/人，但模板高级字段、API 调用、批量发送又分档收费。15 人团队走 Standard 年付：

```
15 人 × $25/人/月 × 12 个月 = $4,500/年
```

如果走到 Business Pro 年付，就是 15 × $40 × 12 = **$7,200/年**。而这还只是账号费——DocuSign 的附加字段、API 包、审计日志导出，超了都要另算。

自托管方案：

```
2C4G VPS（$20~30/月，本系列惯用档位）≈ $300/年
+ 域名 $10/年 + R2 备份（几 GB 数据，月 $0.01 档）≈ $15/年
= 一年 $360 上下
```

**$4,500 → $360，省 92%；对 Business Pro 省 95%。** 而且签署文件、模板、账号数据全部留在自己的 VPS，合规敏感的团队反而更舒服。

## 二、Documenso 是什么，能不能替代

[Documenso](https://github.com/documenso/documenso) 是开源（AGPLv3）的电子签名平台，定位就是自托管的 DocuSign。核心能力对一下：

| 需求 | DocuSign Standard | Documenso |
| --- | --- | --- |
| 发签署信封（邮件链接） | ✅ | ✅ |
| 指定签署顺序/多方签署 | ✅ | ✅ |
| 拖拽放置签名框、日期框、文本框 | ✅ | ✅ |
| 模板与批量发送 | 部分分档 | ✅ |
| 数字签名证书（PDF 签名） | ✅ | ✅（PKCS#12 自签） |
| 品牌化（logo/主题色） | 分档 | ✅ 免费 |
| REST API + Webhooks | 分档收费 | ✅ 免费 |
| 2FA / SSO（OIDC/SAML） | 分档 | 2FA ✅ / SSO 社区版有限 |
| 多地域合规（eIDAS/ESIGN） | 卖点 | 取决于你的部署 |

技术栈是 Next.js + TypeScript，官方给了三个 Docker 镜像：`app`（Web + API）、`worker`（后台任务）、`database`（Postgres 15），可选 Redis 做队列、MinIO/S3 做文件存储。资源要求不高——官方最低 1 vCPU + 2 GB，推荐 2 vCPU + 4 GB，正好是本系列惯用的 2C4G 档位。

判断一句话：**标准的企业内部用（发文件、收签名、存归档、API 集成）Documenso 全够；强监管合规（金融/医疗的审计等级）或日发信量上千，留在 DocuSign Enhanced。**

## 三、30 分钟部署：2C4G VPS + Docker Compose

### 3.1 机器准备

延续本系列：Hetzner CX22 / 同档（2C4G 起），Ubuntu 24.04，Docker 已装。

```bash
sudo apt install -y caddy openssl
sudo useradd -r -m caddy
sudo systemctl enable --now caddy
```

### 3.2 项目结构

```
/opt/documenso/
├── compose.yaml
├── .env
├── cert.p12          # 数字签名证书（openssl 生成）
└── data/             # 本地文件存储（不用 MinIO 时）
```

### 3.3 Docker Compose（固定版本）

**先说版本策略**：截至 2026-12-11，最新稳定版是 **v2.22.0（2026-11-13 发布，已 4 周稳定）**；v2.23.0 今天刚发，按本系列惯例**不追当天版**，等 2 周看社区 issue 再跟进补丁。compose 里直接钉死 tag，不用 `:latest`：

```yaml
services:
  app:
    image: documenso/app:v2.22.0
    pull: always
    restart: unless-stopped
    depends_on:
      - worker
      - database
      - redis
    volumes:
      - /opt/documenso:/opt/documenso   # 数据 + 签名证书 + 文件存储
    environment:
      NEXT_PUBLIC_WEBAPP_URL: https://esign.example.com
      NEXT_PUBLIC_API_URL: https://esign.example.com
      NEXT_PRIVATE_INTERNAL_WEBAPP_URL: http://localhost:3000
      NEXT_PRIVATE_INTERNAL_API_URL: http://localhost:3000
      NEXTAUTH_URL: https://esign.example.com
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      NEXT_PRIVATE_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_DIRECT_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_ENCRYPTION_KEY_SECONDARY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_REDIS_URL: redis://redis:6379
      NEXT_PRIVATE_SIGNING_LOCAL_FILE_PATH: /opt/documenso/cert.p12
      NEXT_PRIVATE_SIGNING_PASSPHRASE: ${SIGNING_PASSPHRASE}
      SMTP_CONNECTION_URL: ${SMTP_URL}
      NEXT_PUBLIC_DEFAULT_LOCALE: zh-CN
    ports:
      - "127.0.0.1:3000:3000"            # 关键：只绑 loopback，Caddy 反代进去
    healthcheck:
      test: curl -f http://localhost:3000/healthcheck || exit 1
      start_period: 10m
      timeout: 10s
      interval: 30s
      retries: 10

  worker:
    image: documenso/worker:v2.22.0
    pull: always
    restart: unless-stopped
    depends_on:
      - database
      - redis
    volumes:
      - /opt/documenso:/opt/documenso
    environment:
      NEXT_PRIVATE_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_DIRECT_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_ENCRYPTION_KEY_SECONDARY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_REDIS_URL: redis://redis:6379
      NEXT_PRIVATE_SIGNING_LOCAL_FILE_PATH: /opt/documenso/cert.p12
      NEXT_PRIVATE_SIGNING_PASSPHRASE: ${SIGNING_PASSPHRASE}
      BACKGROUND_JOBS_PROVIDER: local     # 关键：本地队列，不回落 Inngest SaaS

  database:
    image: postgres:15
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: ${PG_PASSWORD}
    volumes:
      - /opt/documenso/data/db:/var/lib/postgresql/data
    healthcheck:
      test: pg_isready -U postgres || exit 1
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7
    restart: unless-stopped
    volumes:
      - /opt/documenso/data/redis:/data
```

`.env`（生成 32 字符密钥）：

```bash
cat > /opt/documenso/.env <<'EOF'
PG_PASSWORD=改一个强口令
NEXTAUTH_SECRET=$(openssl rand -hex 16)
ENCRYPTION_KEY=$(openssl rand -hex 16)
SIGNING_PASSPHRASE=改一个强口令
SMTP_URL=smtp://签名邮@smtp.example.com:465
EOF
chmod 600 /opt/documenso/.env
```

> 文件存储默认落在 `/opt/documenso` 挂载卷里（签署后的 PDF 归档），单机足够；要多节点或上量，把 `NEXT_PRIVATE_S3_*` 指到 R2/MinIO 即可，compose 不用大改。

### 3.4 生成 PKCS#12 签名证书（最容易漏的一步）

Documenso 给 PDF 盖数字签名靠一个 P12 证书，官方镜像默认读 `/opt/documenso/cert.p12`：

```bash
cd /opt/documenso
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout signing.key -out signing.crt \
  -subj "/C=CN/ST=BJ/CN=Your Company Inc."
openssl pkcs12 -export -out cert.p12 -inkey signing.key -in signing.crt \
  -passout pass:'SIGNING_PASSPHRASE的值'
rm -f signing.key signing.crt
chown 1001:1001 cert.p12     # 官方镜像内 app 用户 uid=1001
chmod 400 cert.p12
```

**两个坑**：证书忘了生成或路径不对，服务能起但生成的签署 PDF 不带数字签名，对外交出去等于没签；口令写错，worker 报签名失败，信封发出去到「签 PDF」那步才炸。

### 3.5 Caddy ACME + 反代

`/etc/caddy/Caddyfile`：

```
esign.example.com {
    encode zstd gzip
    header Cache-Control "no-store"
    reverse_proxy 127.0.0.1:3000
}
```

```bash
sudo systemctl reload caddy
docker compose up -d
curl -sI https://esign.example.com/healthcheck | head -1   # 期望 200
```

首次启动 10 分钟内完成数据库初始化，注册第一个账号即 admin。SMTP 配好后，发一个测试信封给自己，确认邮件里的签名链接能打开、拖拽签名、PDF 落盘、webhook 触发。

## 四、监控与备份

### 4.1 监控：三件套

| 探针 | 目标 | 频率 | 失败动作 |
| --- | --- | --- | --- |
| Kuma HTTP（本系列自建） | `https://esign.example.com/healthcheck` | 1/分钟 | Telegram 告警 |
| 磁盘 >80% | 签名 PDF 归档持续落盘，这是主要增长源 | 5 分钟 | Telegram 告警 |
| Healthchecks dead-man | 每日 03:00 跑 restic 成功后 ping；**26h 没 ping = 备份挂了** | 每日 | Telegram 告警 |

### 4.2 备份：restic → R2（0 出口流量）

电子签名的数据分三块，恢复优先级不同：**数据库（账号/信封/模板）> 文件卷（签署 PDF 归档）> 证书（可从密钥重生成，但建议一起备）**。

```bash
#!/usr/bin/env bash
# /root/bin/documenso-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) 先 pg_dump 逻辑备份（跨 PG 大版本升级 / 还原到干净机更友好）
docker compose -f /opt/documenso/compose.yaml exec -T database \
  pg_dump -U postgres postgres \
  | gzip > /opt/documenso/data/backup/documenso-$(date +%F).sql.gz

# 2) restic 全量备卷
docker compose -f /opt/documenso/compose.yaml exec -T -u root database \
  sh -c 'apk add --no-cache restic >/dev/null 2>&1 || true'
restic -r r2:bucket backup /opt/documenso/data /opt/documenso/cert.p12 \
  --tag "documenso-$(date +%F)"
restic forget --tag "documenso-*" --keep-daily 7 --keep-weekly 4 --prune
curl -s "https://hc.example.com/ping/documenso-backup"
```

```bash
mkdir -p /opt/documenso/data/backup
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/documenso-backup.sh >> /var/log/documenso-backup.log 2>&1" ) | crontab -
```

恢复演练：每月挑一台干净 2C4G，`restic restore` + `gunzip | psql` 导入，验证账号能登录、旧信封能打开。

### 4.3 成本

```
备份 2~5 GB/月（签名 PDF 归档）→ R2 标准存储 $0.015/GB·月 ≈ $0.08/月，出口流量 $0
```

## 五、5 个坑与边界

### 坑 1：3000 端口直接暴露 = 给全网免费送多租户签名服务

compose 里 `127.0.0.1:3000:3000` 的绑定**不能省**：一旦改成 `0.0.0.0`，签名链接（带有时效 token）被扫描器批量抓取后，你的服务就是公网上的匿名多租户签名 SaaS，邮箱里全是陌生人发的信封。

### 坑 2：默认后台任务走 Inngest SaaS，「自托管」没自干净

Documenso 默认 `BACKGROUND_JOBS_PROVIDER=inngest`——队列任务发到 Inngest 云执行，等于核心流程还有半截在别人机房。worker 容器里必须显式写 `local`（3.3 已写），同时 `NEXT_PRIVATE_REDIS_URL` 指向本地 Redis，才算 100% 自包含。

### 坑 3：升级前不保留旧镜像 = 出事回不去

`:v2.22.0` 钉死后，升级 `:v2.23.0` 前执行 `docker pull documenso/worker:v2.22.0` 确认本地有旧 tag，compose 改一行重启，10 分钟内可回滚。数据库迁移是单向的——**升级前先把 4.2 的 pg_dump 再跑一遍**，迁移失败时逻辑备份是你的退路。

### 坑 4：SMTP 用默认 25 端口被运营商封，签名邮件永远发不出

很多 VPS 的 25 端口被上游封禁。用 465/587 + SSL，或者把发信指到你的 SMTP 中继；信封发不出去，整个签名流程对用户就是「链接没收到」。

### 坑 5：AGPL 的内部使用边界

Documenso 是 AGPLv3：内部自用（哪怕全公司用）不触发开源义务；**但如果你把签名服务作为对外 SaaS 卖/开放给外部用户，AGPL 的网络交互条款会被触发**，需要评估源码开放义务。Webhook 集成第三方时，验签 + 幂等处理自己做好。

### 边界：什么时候还是用 DocuSign

- 强监管行业（金融/医疗）要求供应商级审计与合规背书 → DocuSign Enhanced；
- 日发信量 > 500 信封、需要多活/SLA → 商用服务更省心；
- 纯个人用（一年签个把文件）→ Personal 版 $10/月比开一台 VPS 便宜，不用折腾。

## 六、版本与升级路径

- **当前固定 v2.22.0**（2026-11-13 发布，至本文发布已 4 周，社区反馈稳定）；
- v2.23.0（2026-12-11 发布）：跟进前先看 release notes 与社区 issue，本系列惯例**不追当天版**；
- 每 2 周 `docker pull` 检查新 tag；升级窗口选周日 02:00，升级前重跑 pg_dump，保留旧 tag 7 天。

## 收尾

自托管清单再添一格：**Documenso 替代 DocuSign，$4,500/年 → $360/年**。会议（Cal.com）、Wiki（Docmost）、项目管理（OpenProject）、LLM（vLLM）、客服（Chatwoot）、检索（AnythingLLM）、电子签名（Documenso）——七块 SaaS 全部搬进了同一台或同一组 2C4G VPS，年账单从六位数回落到三位数。

下一篇候选：把这套「监控三件套 + restic/R2 备份」抽成独立仓库，做成可复用的 VPS 运维基线。

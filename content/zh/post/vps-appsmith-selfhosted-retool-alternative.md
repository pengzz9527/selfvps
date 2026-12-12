---
title: "$5,700/年 → $600/年：VPS 自托管 Appsmith 做内部工具平台，替代 Retool，Apache-2.0 免费无席位上限"
date: 2026-12-12T10:20:00+08:00
lastmod: 2026-12-12T10:20:00+08:00
slug: vps-appsmith-selfhosted-retool-alternative
tags:
  - "appsmith"
  - "retool"
  - "internal-tools"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-appsmith-selfhosted-retool-alternative/featured.png
description: 20 人团队（5 个内部工具 builder + 15 个纯使用者）用 Retool 走 Team 档年付 5×$10+15×$5=$125/月=$1,500/年；走 Business 档 5×$50+15×$15=$475/月=$5,700/年，而 SSO/SCIM/审计日志只给 Enterprise 报价档。Appsmith 是 Apache-2.0 授权的开源内部工具平台（GitHub 41k+ stars），拖拽页面构建器 + 200+ 数据源连接器（Postgres/MySQL/MongoDB/REST/GraphQL），自托管免费、无用户上限、无需 license key。本文完整流程：4C8G VPS 上 all-in-one 容器（内嵌 MongoDB+Redis）固定 appsmith/appsmith-ce:v2.7.3，容器内 80 端口映射到 127.0.0.1:3000，Caddy ACME 反代，/appsmith-stacks 卷内是内嵌 Mongo 数据 + docker.env（加密密码+盐，私钥级，必须一起备份）+ git-storage；后台关闭新用户注册。监控三件套（Kuma /api/v1/ping、磁盘 >80%、Healthchecks 26h dead-man）+ restic 每日停容器做一致 Mongo 快照后推 R2 按 GB 计费、0 出口流量。VPS 月成本约 $50，一年 $600 上下，比 Retool Team 省 60%、比 Business 省 89%，license $0 且无席位上限。含 Retool 2026 定价拆解（builder/内部用户双轨）、版本波浪（v2.7.3 稳定钉死 + v2.8.x 原生 SAML 默认与 Mongo SSRF 过滤破坏性变更）、5 个坑与何时该留在 Retool。
---

我们此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[AnythingLLM](/zh/post/vps-anythingllm-selfhosted-glean-alternative/) 的企业检索、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名，以及 [Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM 全部搬到了自有机房。还有一笔 SaaS 账单每个月都在悄悄抽走真金白银——**内部工具平台**。运维面板、数据看板、审批流、客服后台、内部报表——每个团队都在用 Retool 或同类 SaaS 粘着数据库和 API 拼内部小工具。

而且这笔钱最隐蔽的地方在于：**Retool 是「builder / 内部用户」双轨计费的**。建工具的人按 builder 计费（贵），只用工具的人按 internal user 计费（便宜但人头一多照样是钱）；想加 SSO、审计日志、Git 源控？直接推到 Enterprise 报价档。今天把这块补上：**用 Appsmith 自托管替代 Retool，Apache-2.0 授权、无席位上限、license $0。**

## 一、算账：一个 20 人团队在 Retool 上花多少

先拆解 Retool 现行定价（公开价目，2026）：

| 方案 | Builder（建工具的人） | 内部用户（只用工具的人） | 关键限制 / 卖点 |
| --- | --- | --- | --- |
| Free | $0 | $0 | 最多 5 人、250 条 AI 额度/月，够试用不够生产 |
| Team | 年付 $10/月，月付 $12 | 年付 $5/月，月付 $7 | 不限用户数、1,000 条 AI 额度/月；**无审计日志/权限细分** |
| Business | 年付 $50/月，月付 $65 | 年付 $15/月，月付 $18 | 不限用户、3,000 条 AI 额度/月、审计日志、富权限、外部用户+嵌入应用 |
| Enterprise | 报价 | 报价 | **SSO/SCIM、Git 源控、自托管部署**、10,000 条 AI 额度 |

注意最后一行：Retool 把**自托管**和 SSO 都锁在 Enterprise 报价档里——也就是说，Retool 官方并不提供「便宜地自己部署」这条路。

一个典型的 20 人团队：5 个会建内部工具的 builder（开发/运维/数据分析），15 个只用现成工具的内部用户（客服、销售、运营）。走 Team 档年付：

```
5 × $10 + 15 × $5 = $125/月 = $1,500/年
```

要审计日志和富权限（大多数正规团队迟早要）就得升 Business 档年付：

```
5 × $50 + 15 × $15 = $475/月 = $5,700/年
```

而 SSO 对接公司 IdP？Team/Business 都不含，只能走 Enterprise 报价——价格不公开，按销售谈判。

自托管方案：

```
4C8G VPS（$40~50/月，本系列 4C8G 档位，如 Hetzner AX41）≈ $540/年
+ 域名 $10/年 + R2 备份（几 GB 数据）≈ $15/年
= 一年 $600 上下
+ license $0（Apache-2.0），无席位上限——20 人还是 200 人，账单不变
```

**Retool Business $5,700 → $600，省 89%；Retool Team $1,500 → $600，省 60%。** 更关键的是两件事：其一，工具定义、查询、数据源配置全部留在自己的 VPS，**数据库连接串和 API key 不用暴露给第三方 SaaS**（内部工具平台恰恰是要接你最敏感的那几个库）；其二，AI 部分——Retool 的 3,000 条 pooled AI 额度是计量收费、超了加钱——而 Appsmith 里你可以直接拿 [vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/)/Ollama 那台推理机包一个 REST 数据源，把 AI 功能做进内部工具，**边际成本 $0**。

## 二、Appsmith 是什么，能不能替代

[Appsmith](https://appsmith.com) 是一个开源的内部工具 / 低代码平台（核心 Apache-2.0 授权，GitHub 41k+ stars），定位就是自托管的 Retool：拖拽页面构建器 + 200+ 数据源连接器（Postgres、MySQL、MongoDB、REST、GraphQL、Redis、S3 等），组件输出直接绑进按钮/表格/图表，JS 自定义逻辑写在前台或后台，发布成内网页面给团队用。

先看两边的版本 / 价格档位对照（2026）：

| 档位 | 价格 | 授权 / 交付 | 关键限制 |
| --- | --- | --- | --- |
| **Appsmith CE（自托管）** | 免费，无用户上限 | Apache-2.0 | **无 SSO（SAML/OIDC/SCIM）、无审计日志、无自定义角色**——这两样是付费档 |
| Appsmith Business（可自托管，需 license key） | $15/人/月（≤99 人） | 商用 | 自定义角色、审计日志、workflows、可复用包、去品牌 |
| Appsmith Enterprise | $2,500/月（100 人） | 商用 | SAML/OIDC SSO、SCIM、CI/CD、私有嵌入、气隔版、SLA |
| Retool Free | $0 | 云 | ≤5 人，250 条 AI 额度 |
| Retool Team / Business | 见上表 | 云 | 自托管与 SSO 只给 Enterprise（报价） |

判断一句话：**标准内部工具场景（给团队拼数据库/API 操作面板、审批流、数据看板、后台管理页）Appsmith CE 全够，且无席位上限；要 SSO/SCIM/审计/CI-CD，要么买 Appsmith 的 Business/Enterprise license（仍是「自己部署」），要么留在 Retool Enterprise。**

技术栈与资源口径：官方部署是 **all-in-one 容器**——Appsmith 本体（Node）+ 内嵌 MongoDB（主数据，存所有应用/工作区/用户/数据源定义）+ Redis（会话/缓存）+ PostgreSQL（Keycloak/Temporal 用，v2.8 起 SAML 走原生实现不再需要，v2.5 起工作流走原生引擎不再需要）。官方给的起点是 **2 vCPU + 8 GB**（AWS AMI 最低档 t3.large 也是 2C8G）——注意 **8GB 是硬下限**，这是本系列里少数必须用 4C8G 档位的工具（不是 2C4G）。

## 三、30 分钟部署：4C8G VPS + Docker

### 3.1 机器准备

延续本系列：Hetzner AX41 / 同档（4C8G），Ubuntu 24.04，Docker 已装。

```bash
sudo apt install -y caddy
sudo systemctl enable --now caddy
```

> 这台 4C8G 上**不要再塞 Ollama/vLLM**：all-in-one 容器的内嵌 MongoDB 和 Node 服务一起吃 8GB，再跑推理就 OOM。模型放那台专用推理机（[vLLM 那篇](/zh/post/vps-vllm-selfhosted-llm-inference-api/)），Appsmith 通过 `host.docker.internal` 调它即可（见 3.5）。

### 3.2 项目结构

```
/opt/appsmith/
├── compose.yaml
├── stacks/            # -> /appsmith-stacks：内嵌 Mongo 数据 + configuration/docker.env + git-storage
└── logs/              # -> /appsmith-logs
```

### 3.3 Docker Compose（固定版本）

**先说版本策略**：截至 2026-12-12，release 线是 **v2.7.3（2026-12-02 发布，已 10 天稳定）**；**v2.8.0（12-10）/ v2.8.1（12-11）是刚落地两天的新波浪**（原生 SAML 默认化、Keycloak 26.8.2、Mongo 数据源 SSRF 过滤器——破坏性变更，见坑 4）。按本系列惯例**不追当天版**：生产钉死 `v2.7.3`，新装机或想试原生 SAML 的可以直接上 `v2.8.1`。

镜像选 **`appsmith-ce`**（Apache-2.0，免费无席位上限、无需 license key）；`appsmith-ee` 是商用版（免费档可试用、可升级，但走的是商用许可）：

```yaml
services:
  appsmith:
    image: appsmith/appsmith-ce:v2.7.3     # 固定版本，不追 :latest
    container_name: appsmith
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:3000:80"                # 关键：容器内监听 80，只绑 loopback，Caddy 反代进去
    volumes:
      - /opt/appsmith/stacks:/appsmith-stacks   # 全部状态在这一个卷里（见 3.2）
      - /opt/appsmith/logs:/appsmith-logs
    extra_hosts:
      - "host.docker.internal:host-gateway"  # 关键：容器里能访问宿主机上的 Ollama/vLLM
    environment:
      TZ: Asia/Shanghai
    mem_limit: 6g                          # 4C8G：all-in-one（app+mongo+redis+keycloak-pg）给 6G
    cpus: 3.5
    healthcheck:
      test: curl -fsS http://localhost:80/api/v1/ping || exit 1
      start_period: 5m                    # 首启要初始化内嵌数据库，慢是正常的
      interval: 30s
      timeout: 10s
      retries: 10
```

```bash
mkdir -p /opt/appsmith/{stacks,logs}
docker compose -f /opt/appsmith/compose.yaml up -d
```

### 3.4 Caddy ACME + 反代

`/etc/caddy/Caddyfile`：

```
tools.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
sudo systemctl reload caddy
curl -s http://127.0.0.1:3000/api/v1/ping          # 首启最多等 5 分钟，之后期望 200
```

### 3.5 首次启动与安全收紧

1. 浏览器打开 `https://tools.example.com`，创建管理员账号（首启管理员）；
2. 建一个 workspace，连一个真实数据源（Postgres/MySQL/REST 任选），拖个表格 + 筛选按钮，点「Publish」，用第二个账号登录验证只读权限；
3. **管理员设置里关闭「Sign up for new user」**——CE 首启默认开放注册，不关就是给全网开了个自助注册入口；
4. 需要 AI 能力的内部工具：加一个 REST 数据源指向你推理机上的 Ollama/vLLM（`http://host.docker.internal:11434/v1`，注意 3.3 的 `host-gateway`——容器里的 `localhost` 是容器自己，不是宿主机），把 chat completions 包进一个 JS 动作，挂到页面上——**团队内部工具的 AI 功能，边际成本 $0**。

## 四、监控与备份

### 4.1 监控：三件套

| 探针 | 目标 | 频率 | 失败动作 |
| --- | --- | --- | --- |
| Kuma HTTP（本系列自建） | `https://tools.example.com/api/v1/ping`（期望 200） | 1/分钟 | Telegram 告警 |
| 磁盘 >80% | `/opt/appsmith/stacks`（内嵌 Mongo 数据 + git 仓库克隆，是主要增长源） | 5 分钟 | Telegram 告警 |
| Healthchecks dead-man | 每日 03:10 restic 成功后 ping；**26h 没 ping = 备份挂了** | 每日 | Telegram 告警 |

### 4.2 备份：restic → R2（0 出口流量）

Appsmith 的全部状态就一个卷 `/opt/appsmith/stacks`，其中三样东西的恢复优先级不同：**内嵌 MongoDB（所有应用/数据源/用户定义）> `configuration/docker.env`（加密密码+盐，私钥级）> git-storage（接了 Git 的应用克隆）**。

因为内嵌 MongoDB 跑在容器里，逻辑备份工具不在宿主机上，最稳的做法是**每天停容器做一致性快照**（停机几秒，放在 03:10 维护窗口）：

```bash
#!/usr/bin/env bash
# /root/bin/appsmith-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) 停容器，拿到一致的 MongoDB 数据目录快照（停机几秒）
docker compose -f /opt/appsmith/compose.yaml stop appsmith

# 2) restic 整卷备份（内嵌 Mongo + docker.env 加密密钥 + git-storage）
restic -r r2:bucket backup /opt/appsmith/stacks --tag "appsmith-$(date +%F)"
restic forget --tag "appsmith-*" --keep-daily 7 --keep-weekly 4 --prune

# 3) 恢复服务
docker compose -f /opt/appsmith/compose.yaml start appsmith

curl -s "https://hc.example.com/ping/appsmith-backup"
```

```bash
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/appsmith-backup.sh >> /var/log/appsmith-backup.log 2>&1" ) | crontab -
```

恢复演练：每月挑一台干净 4C8G，`restic restore` 整个 stacks 卷，起容器，验证：旧应用能打开、数据源连接还在、**老账号密码能登录**（这一步专门验 docker.env 里的加密密钥跟 Mongo 数据是配套的——缺任何一半，密码/数据源凭据全解不开）。

### 4.3 成本

```
备份 1~5 GB/月（Mongo 增长 + git 克隆）→ R2 标准存储 $0.015/GB·月 ≈ $0.1/月，出口流量 $0
```

## 五、5 个坑与边界

### 坑 1：3000 端口直接暴露 = 给全网免费送多租户内部工具 SaaS

compose 里 `127.0.0.1:3000:80` 的绑定**不能省**：一旦改成 `0.0.0.0`，加上 CE 首启默认开放注册，你的实例就是公网上的自助注册内部工具平台——任何陌生人可以建 workspace、连**他自己能摸到的**数据源、把内部 API 挂成网页。内部工具平台比 IM 更危险，因为它默认要接数据库连接串和 API key。

### 坑 2：`docker.env` 里的加密密码 + 盐 = 私钥级，丢了全库变密文

`/opt/appsmith/stacks/configuration/docker.env` 里存着 Appsmith 生成的一组加密密码 + 盐，**用户密码、数据源连接凭据全部用它加密**。它和 Mongo 数据是配对的：只备 Mongo 不备 docker.env（或反过来），恢复出来就是一个「数据在但读不出」的实例——老账号登不进去、数据源连不上。所以备份脚本里整卷一起备，恢复演练里专门验「老密码能登录」。把它当 SSH 私钥管：权限 600、进 restic、异地一份。

### 坑 3：8GB 是硬下限，同机混跑重进程 = 内嵌 Mongo OOM

官方起点就是 2 vCPU + 8GB（AWS AMI 最低档 t3.large 也是 8GB），因为 all-in-one 容器里 Appsmith（Node）+ 内嵌 MongoDB + Redis 一起抢内存。4C8G 上再塞 Ollama/vLLM 或别的重型服务，swap 起来后内嵌 Mongo 缓存全丢，页面打开明显变慢。反过来说，**只有 4C4G 的机器就不要 all-in-one 了**——把 MongoDB/Redis 外置成独立容器（`mongo` 官方镜像 + `redis:alpine`），Appsmith 本体走 `APPSMITH_DB_URL`/`APPSMITH_REDIS_URL` 指过去，本体 2G 内存就够。外置时还有一个 2025-08 的坑：Bitnami 版镜像仓库整体迁到 `bitnamilegacy`，照着 2025 年前旧教程写 `bitnami/mongodb` 的 compose 会拉不动，要么用 `bitnamilegacy/*` 要么直接换官方 `mongo` 镜像。

### 坑 4：v2.8.x 的破坏性变更，升级前必看 release notes

这是本文最「踩在点上」的一条。v2.8.1（2026-12-11）的 release notes 写着：**MongoDB 数据源现在会拦截连到 Appsmith 平台自身 MongoDB 的查询**（新加的 SSRF 过滤器）——凡是「查 Appsmith 平台库」类的应用（官方文档里的 Monitor App Usage 一类）升级后直接失效，要恢复得设 `APPSMITH_DISABLE_MONGODB_SSRF_FILTER=true` 并重启（等于关掉这道安全过滤，自己权衡）。同一版本 EE 把内嵌 Keycloak 升到 26.8.2（修 CVE-2026-111497），官方明确说**升级前必须备份 Keycloak 库**，否则回滚时 SAML 登录直接挂。所以：升级窗口 = 先停容器跑 4.2 的备份 → 改 compose 一行 tag → 起来后先验 3.5 的清单再放流量。

### 坑 5：`:latest` + 升级不保留旧镜像 = 没有回滚，Mongo schema 单向

MongoDB 的 schema 迁移是单向的，`:v2.7.3` 升到 `:v2.8.x` 后再想退回 2.7，数据文件可能起不来。按本系列惯例：升级前 `docker pull appsmith/appsmith-ce:v2.7.3` 确认旧 tag 还在本地，旧镜像留 7 天，4.2 的整卷快照就是退路；不追当天版，发版当天先看 release notes 与社区 issue（坑 4 就是例子），稳了再跟。

### 边界：什么时候还是用 Retool

- 强合规、要 SSO（SAML/OIDC）/SCIM/审计日志/CI-CD → 买 Appsmith 的 Business（$15/人/月）/Enterprise（$2,500/月起）license 自己部署，或留在 Retool Enterprise；
- 团队 <5 人、偶尔拼个小工具 → Retool Free（≤5 人）就够，不用开 VPS；
- 只想要图表看板、不需要 CRUD 操作面板 → [Metabase](/zh/post/metabase-ai-nl2sql-selfhosted-bi/) 更轻；要工作流自动化 → [n8n](/zh/post/n8n-ai-automation-workflows/)。

## 六、版本与升级路径

- **当前固定 v2.7.3**（2026-12-02 发布，10 天社区验证稳定）；
- **v2.8.x 波浪**（12-10/12-11）：原生 SAML 默认化（不再依赖内嵌 Keycloak/PostgreSQL，SAML 场景反而更轻）、原生工作流引擎、Mongo SSRF 过滤器（破坏性）；新装机可直接上 `v2.8.1`，生产实例等一周社区反馈再跟；
- 每 2 周 `docker pull` 检查新 tag；升级窗口选周日 03:00 维护窗（与备份脚本同窗，先备份后升级），升级前整卷 restic，保留旧 tag 7 天；
- 不追当天版——发版当天先看 release notes（重点扫 breaking change）与社区 issue，稳了再跟进。

## 收尾

自托管清单再添一格：**Appsmith 替代 Retool，$5,700/年 → $600/年，license $0、无席位上限**。会议（Cal.com）、Wiki（Docmost）、项目管理（OpenProject）、LLM（vLLM）、客服（Chatwoot）、检索（AnythingLLM）、电子签名（Documenso）、团队 IM（Mattermost）、内部工具平台（Appsmith）——九块 SaaS 全部搬进了同一组 VPS，年账单从六位数回落到三位数。而内部工具平台这一格特别值钱：它接的是你最敏感的那几个数据库，连接串、API key、工具定义，全部留在自己的机房里。

下一篇候选：把九块 SaaS 的「统一运维面板」本身也做成一个 Appsmith 应用——监控三件套、restic 备份状态、R2 用量、各 VPS 账单一张看板，把本系列的运维闭环也搬进自己家。

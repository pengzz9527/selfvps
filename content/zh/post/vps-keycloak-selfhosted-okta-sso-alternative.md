---
title: "$1,500-84,000/年 → ~$135/年：VPS 自托管 Keycloak 开源 SSO/IdP，替代 Okta Workforce 按用户人头税 + $1,500/年最低合同，SCIM 身份同步 26.8 起社区版免费"
date: 2026-12-23T10:20:00+08:00
lastmod: 2026-12-23T10:20:00+08:00
slug: vps-keycloak-selfhosted-okta-sso-alternative
tags:
  - "keycloak"
  - "sso"
  - "identity"
  - "oidc"
  - "saml"
  - "scim"
  - "selfhosted"
  - "docker"
  - "caddy"
draft: false
image: /images/posts/vps-keycloak-selfhosted-okta-sso-alternative/featured.png
description: "Keycloak（keycloak/keycloak，Apache-2.0，单个 Quarkus 容器 + PostgreSQL）在 2C8G VPS 上 $0 许可替代 Okta Workforce（$6-17/用户/月年付 + $1,500/年最低合同：10 人付 $1,500 底、100 人 Starter $7,200/年、500 人 Core Essentials $84,000/年、首年含实施与支持 $105-160K）与 Auth0 B2B Essentials（$150-3,800/月按 MAU 档：10K MAU = $25,200/年），省 91%-99.8%；自托管 = Hetzner CX32（~$110/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $135/年。30 分钟部署：docker compose 钉 quay.io/keycloak/keycloak:26.8.4 + Caddy 回环反代 8080。5 坑（裸 8080 公网 = 花名册 + SSO 钥匙暴露；start-dev = 内存 H2 重启即失忆；PG 丢 = 身份丢、SAML 证书/SCIM 令牌全部重发；无 mem_limit = Java 吃光内存峰值 OOM；SCIM 服务账号令牌泄露 = 用户 CRUD 超权限通道）。版本注：钉 26.8.4（2026-12-21，修复 jackson/netty CVE + SAML OneTimeUse 重放防护 + Quarkus 3.40 LTS）；26.8.0 起 SCIM 供给社区版默认开启，另加 OID4VCI/OID4VP 数字钱包与 stateless 多集群。边界：<20 人 / 需厂商 SLA + ITP → Okta $1,500 底；消费端 ≤25K MAU → Auth0 Free；10-500 人内部 SSO → 自托管；1000+ / 99.99 SLA → 双节点 stateless 集群（~$1,500-3,000/年）或 Enterprise。"
---

# $1,500-84,000/年 → ~$135/年：VPS 自托管 Keycloak 开源 SSO/IdP，替代 Okta Workforce 按用户人头税 + $1,500/年最低合同，SCIM 身份同步 26.8 起社区版免费

这个系列已经搬掉了大量 SaaS 账单：[Authentik](/zh/post/vps-authentik-selfhosted-sso-gateway/) 做了自托管应用侧的 SSO 网关，[GoTrue](/zh/post/gotrue-selfhosted-auth-guide/) 做了 Supabase 系的 Auth，[Vault](/zh/post/vps-vault-selfhosted-secrets-management/) 管住了密钥。但公司目录那一层的账单没动——**Okta / Auth0 / OneLogin 这类企业 IdP（身份提供方）**。这是 SSO 里最贵的两层税叠加：**按用户人头税**（Okta $6-17/用户/月）+ **$1,500/年最低合同**（不到 21 个人的小团队也照付），消费端还有 Auth0 的 **按 MAU 人头税**。而 Keycloak（keycloak/keycloak，Apache-2.0）是同一类能力的开源实现——OIDC + SAML 2.0 + OAuth2 + SCIM + MFA/passkey 全齐——单个 Quarkus 容器 + 一个 PostgreSQL 就能跑，人头税直接归零。

## 一、算账：Okta / Auth0 2026-11 牌价怎么收钱

场景设定：一家 10 人 / 100 人 / 500 人的公司，员工 SSO 走 Okta Workforce；另一家 B2B SaaS 的 10K MAU 终端用户认证走 Auth0。Okta 2026-11 牌价（okta.com/pricing，第三方 2026-11/12 交叉核对）：

- 三档公开牌价（全部年付）：**Starter $6/用户/月**（SSO + MFA + Universal Directory + 基础供给 + 5 个 Workflows）、**Core Essentials $14/用户/月**（+ 自适应 MFA、特权访问、生命周期管理、访问治理）、**Essentials $17/用户/月**（50 个 Workflows）；Professional / Enterprise 报价制
- **所有档位 $1,500/年最低合同**：Starter 牌价下 21 人以内全付 $1,500 底（10 人 = $720 牌价，照付 $1,500）
- 首年还要叠加实施服务（$20-60K）与 Premier 支持（$14-17K，500 人档）

Auth0 2026-12 牌价（auth0.com/pricing，2026-11-29 核对）：

- **Free：$0，25,000 MAU**（B2C/B2B 同价），含 5 个 Organization、1 条企业连接、SCIM + 自助 SSO、密码less——小团队直接免费，先别急着自托管（§七 边界）
- B2C Essentials：$35/月（500 MAU）→ $700/月（10K）→ $3,500/月（50K）；Professional：$240/月（500）→ $1,600/月（10K）
- B2B Essentials：$150/月（500）→ $300/月（1K）→ **$2,100/月（10K）** → $3,800/月（20K）；Professional：$800/月（500）→ $2,400/月（10K）
- 年付 = 月价 × 11

| 场景 | 2026-11/12 牌价 | 年化 |
|---|---|---|
| 10 人创业公司（Okta Starter，触最低合同） | $1,500/年最低（牌价仅 $720/年） | **$1,500** |
| 100 人公司（Okta Starter） | 100 × $72/年 | **$7,200** |
| 100 人公司（Okta Core Essentials） | 100 × $168/年 | **$16,800** |
| 500 人公司（Okta Core Essentials） | 500 × $168/年，首年 + 实施/支持 ≈ $105-160K | **$84,000 起** |
| B2B SaaS（Auth0 B2B Essentials，10K MAU） | $2,100/月 | **$25,200** |
| B2B SaaS（Auth0 B2B Essentials，20K MAU） | $3,800/月 | **$45,600** |
| Keycloak 自托管 | 2C8G VPS ≈ $110/年 + R2 备份 ~$8/年 + 域名 ~$15/年 | **~$135** |

关键结构：

- **最低合同 = 对小团队的人头税**：10 人付 $1,500 底 ≈ 按牌价白付 21 人。Okta 2025-26 年重构掉了旧 a la carte（$2 SSO + $3 MFA + $4 Lifecycle）拼法，三档打包 + $1,500 底是现在的牌价结构。
- **人头税与规模线性挂钩**：500 人 Core Essentials = $84,000/年 ≈ 每人每年 $168，其中 Core 里的 Adaptive MFA / 生命周期 / 治理是 Okta 的付费特性——**这些在 Keycloak 26.8 社区版全免费**（SCIM 供给 26.8.0 起默认开启）。
- **省 91%-99.8%**：$1,500→$135 省 91%；$7,200→$135 省 98.1%；$84,000→$135 省 99.8%。注意自托管的 oncall 成本（1 个 Java 容器 + 1 个 PG）折下来每月 ~$15，**<20 人时 Okta 的 $1,500 底其实比自托管 + 你的 oncall 时间便宜**——§七 写明了什么时候留在 Okta。

自托管成本（2026-12 Hetzner 牌价）：

| 项目 | 年付 |
|---|---|
| Hetzner CX32（2vCPU/8GB NVMe，€8.70/月） | ≈ $110 |
| Cloudflare R2（pg_dump 逻辑备 + .env 备份，~5GB） | ~$8 |
| 域名（sso 子域，Caddy ACME $0） | ~$15 |
| **合计** | **~$135** |

## 二、自托管 Keycloak = 一个容器 + 一个数据库

Keycloak 26.8 的部署形态比老版本干净很多——**Quarkus 发行版是默认**（24.0 起取代 WildFly 线），单容器启动、秒级冷启、内存占小得多：

| 组件 | 形态 | 职责 |
|---|---|---|
| keycloak（quay.io/keycloak/keycloak） | 单 Java 容器（JDK 21） | 认证/授权：OIDC + SAML 2.0 + OAuth2 + 登录页 + Admin 控制台 |
| PostgreSQL | 单实例（PG 16/17/18） | 唯一持久层：用户、realm、client、证书、SCIM 数据 |

你拿到的能力 = Okta 公开牌价那三档减去托管运营：**OIDC/SAML 双协议 SSO（15+ 主流应用直连：GitHub、Jira、Atlassian 全家、Salesforce、飞书类 SAML 应用）、MFA（TOTP/短信/邮件 OTP）、WebAuthn passkey、身份 brokering（把现有 Google Workspace / Microsoft Entra / LDAP 当 IdP，只换 SSO 前门不迁账号）、SCIM 用户供给（26.8 起社区版默认，替代 Okta 的付费 provisioning 工作流）、M2M 客户端凭证（服务对服务认证）、细粒度授权（FGAP）、OID4VCI/OID4VP 数字钱包凭证（26.8 新）**。**没有的**：Okta 的 ITP（身份威胁防护）、设备姿态、Access Gateway（on-prem 隧道）、厂商 SLA + 审计支持——等价能力要么自建要么留在 Okta（§七 边界）。

官方 sizing 规则（keycloak.org 性能基准文档 + 26.4 基准测试）：

- **1 vCPU ≈ 15 次/秒 密码登录**（峰值），refresh token 每 +120 次/秒再 +1 vCPU；留 150% CPU 余量
- 基础内存 **~1.25GB 起步**（堆 70% + 非堆 ~300MB），随并发用户数上升

| 用户规模 | 推荐配置 |
|---|---|
| 10-100 人（≤10K 用户记录，峰值登录 <15/s） | 2C4G 起步，**2C8G 留余量**（可与本系列监控/备份栈同箱） |
| 100-1,000 人 | 4C8G |
| 1,000+ 或高并发 | 双节点 **stateless 集群**（26.8 支持无需外部缓存）+ PG 一主一读 |

## 三、30 分钟部署：2C8G VPS + docker compose + Caddy 回环

### 3.1 机器准备

- 2C8G / 40GB+ SSD VPS（Hetzner CX32 起步；100 人内 2C4G 也够，4C8G 覆盖到 1000 人）
- Docker Engine 28 + Compose v2
- 域名 A 记录：`sso.yourdomain.com` → VPS IP，80/443 放行（80 给 ACME）

### 3.2 compose（钉版本）

```yaml
# /opt/keycloak/docker-compose.yml
services:
  db:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_DB: keycloak
      POSTGRES_USER: keycloak
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - kc-db:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5432:5432"
  keycloak:
    image: quay.io/keycloak/keycloak:26.8.4   # 钉版本，版本注见 §六
    restart: unless-stopped
    command: start                              # 生产模式（Quarkus）；start-dev 是开发模式，禁用
    depends_on: [db]
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://db:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${DB_PASSWORD}
      KC_PROXY_HEADERS: xforwarded               # Caddy 之后才能正确识别外部 URL/HTTPS
    ports:
      - "127.0.0.1:8080:8080"
    mem_limit: 2g                                # JVM cgroup-aware，不设限 = 吃光整箱 RAM（§五 坑 4）
volumes:
  kc-db:
```

```bash
# /opt/keycloak/.env（永远不进 git，第一条进 .gitignore）
DB_PASSWORD=***        # openssl rand -base64 24 生成
ADMIN_PASSWORD=***     # bootstrap admin，首次登录改强密码
```

部署要点：

- 镜像源 26.4 起走 **quay.io/keycloak/keycloak**（Docker Hub 仓库已弃用），`start` = 生产模式、`start-dev` = 开发模式（默认内存 H2，**生产用 = 重启即失忆**，§五 坑 2）
- Keycloak 无文件系统状态（全在 PG），不需要给 keycloak 挂数据卷；启动时自动跑 schema 迁移——**升级永远先备份，别手删 db 卷**
- 首次 `docker compose up -d` 后 bootstrap admin 建好 master realm，之后一切在 Admin 控制台里做

### 3.3 回环反代（Caddy 边缘，本系列标准）

```
# /etc/caddy/Caddyfile
sso.yourdomain.com {
    reverse_proxy 127.0.0.1:8080
}
```

8080 绑 127.0.0.1，对外攻击面 = Caddy 一个 443 端点。但 Admin 控制台（`/auth/admin`）和 SSO 登录（`/auth/realms/...`）走同一个端点，admin 控制台再叠一层：**IP 白名单或 Tailscale 内部网络访问**（[本系列 Tailscale 文](/zh/post/vps-tailscale-zero-config-remote-access/)），管理面与登录面分离。

### 3.4 验证

1. `curl -I https://sso.yourdomain.com/management/health` → 200（management 端点 26.x 默认开启；Kuma 拨测目标）
2. Admin 控制台登录 → 建 realm（员工域）→ 建用户 + OIDC client（你的应用）→ 应用里 SSO 登录走通
3. SAML 联邦：给现有 SAML 应用（Jira/Confluence 类）加 SAML client → 登录 URL 换成 Keycloak 端点 → 联邦登录走通
4. SCIM：Admin 控制台建 service account client + client secret → 端点 `https://sso.yourdomain.com/scim/v1/Realms/{realm}/...` → HR 同步 / Google Workspace SCIM 指向它（26.8.4 默认开启，老版本确认 `scim` feature flag）
5. `pg_isready` + Kuma 拨测挂上（§四）

## 四、监控 + 备份三件套（本系列标准）

```bash
# 1. Uptime Kuma 外网拨测：/management/health（60s）+ /auth/realms/master（200 即存活）
# 2. 磁盘水位告警：/opt/keycloak 的 kc-db 卷 >80% 告警（身份库 = 单数据源，盘满即全员 SSO 挂）
# 3. Healthchecks dead-man 26h（备份管线，[本系列 Healthchecks 文](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/)）
```

备份（数据全在 PostgreSQL，Keycloak 本体无文件状态，备份 = 备库 + 凭证两处）：

```bash
# /etc/cron.daily/keycloak-backup
pg_dump -Fc -U keycloak -d keycloak -f /var/backups/keycloak/$(date +%F).dump
rclone copy /var/backups/keycloak/ r2:backups/keycloak/   # $0 出口费，[本系列 R2 文](/zh/post/cloudflare-r2-zero-egress/)
rclone copy /opt/keycloak/.env r2:backups/keycloak/creds/  # 两个密码 = 总钥匙，和 dump 同桶不同目录
# 本地留 4 周日备 + 12 个月月备；季度做一次恢复演练（新 2C8G 还原 + 验证一个应用 SSO 登录 + SCIM 令牌仍可用）
```

## 五、五个坑

1. **裸 8080 上公网 = 花名册 + 所有 SSO 应用的钥匙暴露公网**。Admin 控制台、`/auth` 登录页、`/scim` 端点全在同一端口：弱 bootstrap 密码 + 公网 = 目录被扫（SCIM 端点裸露 = 用户 CRUD API 裸露）。绑回环 + Caddy ACME，admin 面再叠 IP 白名单 / Tailscale；26.x 默认开 brute force protection，admin 账号强制 MFA。
2. **`start-dev` 上生产 / `:latest` 浮动 = 静默降级到内存 H2 或特性漂移**。`start-dev` 默认内存 H2，容器重启全员失忆；`:latest` 跨版本特性开关默认值会漂移（scim、par 等 feature flag 在版本间改过默认），一升级应用 SSO 配置静默失配。钉 26.8.4，升级前读 migration guide。
3. **PG 丢 = 身份丢，且是全网性事故**。用户记录、client secrets、SAML 签名证书、SCIM 令牌全在库：备份缺失 = 全员所有 SSO 应用登录失败 + 每个 SAML 应用要重发证书。每日 `pg_dump -Fc` + `.env` 进 R2（$0 出口，7 代保留），bootstrap admin 密码进密码管理器——**丢了它连 admin 都进不去，只剩恢复备份一条路**。
4. **不设 mem_limit = Java 吃光整箱内存，峰值 OOM**。JVM 默认 cgroup-aware：容器不限内存就把宿主 RAM 全当堆用。2C4G 箱子里 PG + restic 备份同时跑，GC 压力上来 OOM-killer 专挑 keycloak 下手。`mem_limit: 2g`（keycloak）+ `512m`（PG）；10K+ 用户或峰值登录 >15/s 直接上 4C8G+（官方 1 vCPU = 15 登录/秒）。
5. **SCIM 服务账号 = 用户写操作的超权限通道**。SCIM bearer 令牌等价于用户 CRUD API：泄露 = 攻击者建假管理员 → SSO 全线接管。令牌只存 `.env`（永不进 git）、走内网（VPN / IP 白名单限制 `/scim` 访问源）、90 天轮换；SAML entity 证书与 client secret 同待遇。

## 六、版本注

钉 `quay.io/keycloak/keycloak:26.8.4`（2026-12-21 发布：修复 CVE-2026-54515 / CVE-2026-59889（jackson-databind）、CVE-2026-59903（netty-codec-http），新增 SAML OneTimeUse brokering 重放防护，Quarkus 3.40 LTS）。升级 = 换镜像 tag + `docker compose pull && up -d`（启动时自动 schema 迁移，**永远先备份**，旧镜像留 7 天）。26.8.0 关键特性：SCIM 供给社区版默认开启、OID4VCI/OID4VP 数字钱包凭证、stateless 多集群（无需外部缓存）、AI agent 令牌交换委托。许可：Apache-2.0，无 copyleft——商用、改源码都不触发开源义务。

## 七、边界：什么时候留在 Okta / Auth0

- **<20 人、要厂商 SLA + 支持 + ITP（身份威胁防护）+ 设备姿态** → Okta Starter。$1,500/年 底（~$125/月）其实比自托管 + 你的 oncall 时间便宜——**省钱要算人力账**。
- **消费端 ≤25K MAU** → Auth0 Free 直接够用（含 25K MAU + SCIM + 自助 SSO），别急着自托管；25K+ MAU 消费端 → Auth0 B2C（$35-3,500/月）或自托管 Keycloak + 自建登录体验。
- **10-500 人内部员工 SSO / SAML + OIDC + SCIM / 不需要厂商支持** → 自托管，省 91%-99.8%，2C8G 一箱搞定。
- **1000+ 人或峰值登录 >15/s 或多区域 HA / 99.99 SLA / SOC2 审计** → 双节点 stateless 集群（26.8）+ PG 主从，年基础设施成本 ~$1,500-3,000，仍 < Okta 账单的 4%；要厂商审计报告与 M2M 配额 → Enterprise 报价。
- **on-prem 访问隧道（Okta Access Gateway）/ 设备姿态** → Okta 独有能力，自托管用 WireGuard / Tailscale 补位。

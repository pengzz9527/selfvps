---
title: "Okta $14-23/用户/月？Authentik 自托管 2C4G，$0 SSO + MFA 替代 SaaS 身份平台"
date: 2026-12-05
slug: vps-authentik-selfhosted-sso-gateway
tags: ["VPS", "Authentik", "SSO", "OAuth2", "OIDC", "SAML", "MFA", "自托管", "云省钱", "DevOps"]
draft: false
image: /images/posts/vps-authentik-selfhosted-sso-gateway/featured.png
description: "Authentik（Python/Django + PostgreSQL + Redis，4 容器空闲 ~400-800MB）在 1C2G/2C4G VPS 上以 $0 边际成本提供 OIDC/SAML/SCIM + TOTP/WebAuthn MFA + 访问策略，替代 Okta（$14-23/用户/月，10 人 $140-230/月）、OneLogin、Auth0 Essentials、Entra P1，10 人团队年省 $1000-1900。30 分钟部署：docker-compose（postgres/redis/server/worker）+ cgroup 硬顶 + Caddy ACME 公网入口（9000 只绑回环）；一个 OIDC 应用即可接 Gitea/Grafana/n8n/Uptime Kuma/Portainer/Vaultwarden；3 条告警（Kuma /health/、DB 磁盘 >80%、Healthchecks 备份死信）+ 每晚 pg_dump→restic→R2（$0 egress）；5 个坑（NTP 漂移毁 SAML、audience/ACS 不匹配、GeoLite2 无 license、升级迁移锁 UI、MFA 锁定无第二管理员）；边界：>50 用户 / SLA / DR 上托管或双机 HA。"
---

# Okta $14-23/用户/月？Authentik 自托管 2C4G，$0 SSO + MFA 替代 SaaS 身份平台

自托管生态做到一定程度后，会出现一个很现实的痛点：**每个工具一套账号**——Gitea 一套、Grafana 一套、n8n 一套、Portainer 又一套。密码散落各处，离职/忘密码/被盗都是日常，给每个工具单独开 MFA 又极其麻烦。正规解法是上身份平台（IdP）：Okta $14-23/用户/月（通常 10 用户起售，**$140-230/月**）、OneLogin $1-4/用户/月、Entra ID P1 $8/用户/月、Auth0 免费版只带基础 MFA、Essentials 起 $9/月 + 按 MAU 超额。10 人小团队一年 **$1000-1900**——而且**用户目录、MFA 密钥、登录记录全部躺在别人的服务器上**。

身份平台恰恰是自托管 ROI 最高的场景之一：**一个 Python 服务 + Postgres + Redis，空闲 400-800MB，1C2G 能跑、2C4G 舒服，$0 边际成本**。Authentik 一个 OIDC 应用就能把所有自托管工具接进同一套 SSO + 强制 MFA，个人 5-30 个工具、小团队 1-10 人完全够用。

## 一、成本账：先算清楚再动手

场景：小团队 / 个人开发者，1-10 用户，20-40 个内部工具需要 SSO + MFA，目录数据不出自己服务器。

| 方案 | 单价（约数） | 10 用户/月 | 备注 |
|------|:---:|:---:|------|
| Okta | $14-23/用户/月（10 起售） | $140-230 | SSO + MFA + 目录 |
| OneLogin | $1-4/用户/月 | $10-40 | 企业向 |
| Entra ID P1 | $8/用户/月 | $80 | 需 M365 生态 |
| Auth0 Essentials | $9/月 + $45/2.5K MAU 超额 | $50-100 | 免费版只带基础 MFA |
| **自托管 Authentik（挂在现有 VPS）** | **$0** | **$0** | 4 容器 ~400-800MB |
| **自托管（独享 2C4G Hetzner 档）** | $5-9/月 | **$5-9** | 替代上面所有方案 |

**10 人团队年省 $1000-1900**，且目录/MFA 密钥/登录审计全部自有（导出、删除、保留期自己定）。注意：托管 IdP 真正的价值是 **99.9% SLA + 合规（SOC2 等）+ 免运维**——如果"身份平台挂 30 分钟导致大家进不了内网"对你不致命，自托管是理性选择。

## 二、Authentik 是什么：一个服务跑完整套身份链路

**Authentik**（goauthentik，MIT 许可）是开源身份平台，栈很小：

- **Python/Django + Celery + PostgreSQL + Redis**：Docker 起来就 4 个容器（postgres、redis、server、worker），空闲合计 **~400-800MB**，1C2G 紧、2C4G 舒服。
- **协议全家桶**：出站 **OIDC/OAuth2、SAML 2.0、SCIM、LDAP**——下游工具要哪个给哪个；入站还能**联邦**现有源（LDAP/AD/其他 SAML/OIDC IdP、GitHub/Google/Microsoft 社交登录），老目录不用搬家。
- **MFA**：TOTP（Authenticator App）、**WebAuthn/passkey**（硬件密钥/系统内置）、Duotag，可全局强制、可按应用/按策略细粒度下发。
- **访问控制**：组 + 策略引擎（policy-bundle）挂到应用/事件上：按组、按 IP 段、按设备信任、按 MFA 状态放行，支持 JIT 自动开号（首次登录即建用户）。
- **事件与审计**：登录/授权事件可记录（生产建议关或加清理，见坑 5），REST API 全量覆盖（建应用、建用户、查事件都能 `curl` 自动化）。

一句话：**OIDC/SAML 双向 + 强制 MFA + 策略引擎，一个 4 容器栈 $0 替代 $140-230/月的 Okta 入门档**。

## 三、部署：docker-compose + Caddy（Debian 12 / Ubuntu 22.04+，1C2G 起，推荐 2C4G）

```bash
# 0) 目录与密钥
mkdir -p /opt/authentik/{postgres,redis}
export AUTHENTIK_SECRET_KEY=*** rand base64 32)   # 写进 /opt/authentik/.env，server/worker 共用
export AUTHENTIK_POSTGRESQL_PASSWORD=*** rand 32)
export AUTHENTIK_REDIS_PASSWORD=*** rand 32)
```

`/opt/authentik/docker-compose.yml`（端口全部走内部网络；9000 只绑回环，cgroup 硬顶防 OOM 拖垮邻居）：

```yaml
services:
  postgres:
    image: postgres:15
    restart: unless-stopped
    environment:
      POSTGRES_DB: authentik
      POSTGRES_USER: authentik
      POSTGRES_PASSWORD: ${AUTHENTIK_POSTGRESQL_PASSWORD}
    volumes: ["/opt/authentik/postgres:/var/lib/postgresql/data"]
    deploy: {resources: {limits: {memory: 300M, cpus: "1.0"}}}

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: redis-server --requirepass ${AUTHENTIK_REDIS_PASSWORD}
    volumes: ["/opt/authentik/redis:/data"]
    deploy: {resources: {limits: {memory: 100M, cpus: "0.5"}}}

  server:
    image: ghcr.io/goauthentik/server:latest   # 生产请 pin 明确 tag
    restart: unless-stopped
    ports: ["127.0.0.1:9000:9000"]
    environment:
      AUTHENTIK_SECRET_KEY: ***
      AUTHENTIK_POSTGRESQL_HOST: postgres
      AUTHENTIK_POSTGRESQL_USER: authentik
      AUTHENTIK_POSTGRESQL_PASSWORD: ${AUTHENTIK_POSTGRESQL_PASSWORD}
      AUTHENTIK_REDIS_HOST: redis
      AUTHENTIK_REDIS_PASSWORD: ${AUTHENTIK_REDIS_PASSWORD}
    depends_on: [postgres, redis]
    deploy: {resources: {limits: {memory: 1G, cpus: "1.5"}}}

  worker:
    image: ghcr.io/goauthentik/server:latest   # 必须与 server 同 tag（见坑 4）
    restart: unless-stopped
    command: worker
    environment:
      AUTHENTIK_SECRET_KEY: ***
      AUTHENTIK_POSTGRESQL_HOST: postgres
      AUTHENTIK_POSTGRESQL_USER: authentik
      AUTHENTIK_POSTGRESQL_PASSWORD: ${AUTHENTIK_POSTGRESQL_PASSWORD}
      AUTHENTIK_REDIS_HOST: redis
      AUTHENTIK_REDIS_PASSWORD: ${AUTHENTIK_REDIS_PASSWORD}
    depends_on: [postgres, redis]
    deploy: {resources: {limits: {memory: 700M, cpus: "1.5"}}}
```

```bash
cd /opt/authentik
docker compose up -d
# 首次通过 127.0.0.1:9000（Tailscale/SSH 隧道）打开向导：
# 创建超级管理员 + 设置公网 URL（sso.example.com）
```

公网入口走 Caddy（ACME 自动签证书；9000 永远不直接暴露公网——IdP 是皇冠资产，裸奔 = 撞库 + 全量 SSO 应用沦陷）：

```
# /etc/caddy/Caddyfile
sso.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:9000
}
```

管理后台建议再套一层：Caddy 上对 `/if/`（SSO 流程）放行，对 `/api/v3/` 与 `/flow/` 之外的后台路径加 Basic Auth 或走 Tailscale 只留内网（具体按 Caddy 路径匹配，或干脆管理员走 Tailscale IP）。

## 四、接入下游：一个 OIDC 应用 + 强制 MFA

Authentik UI（或 REST API `/api/v3/integrations/application/`，全量自动化）里：**Applications → New → OAuth2/OpenID**，选 "Standard" 类型 Provider，保存即得 Client ID / Secret。所有应用共用这一个 Provider（或按应用各建一个，隔离更干净）。

**示例一：Gitea**（Admin Console → Authentication → OAuth）：

```
Provider Name:  authentik
Provider URL:   https://sso.example.com/if/<slug>/application/o/<CLIENT_ID>/
Client Key:     <CLIENT ID>
Client Secret:  <SECRET>
Scopes:         openid email
AutoCreateUser: on          # 首次登录 JIT 自动开号
```

**示例二：Grafana**（`grafana.ini`）：

```ini
[auth.generic_oauth]
enabled = true
name = Authentik
client_id = <ID>
client_secret = ***
scopes = openid email
auth_url  = https://sso.example.com/if/<slug>/application/o/<ID>/authorize/
token_url = https://sso.example.com/if/<slug>/application/o/<ID>/token/
api_url   = https://sso.example.com/if/<slug>/application/o/<ID>/userinfo/
```

常用工具的协议对照（都支持，UI 里新建应用时选对应协议即可）：

| 工具 | 协议 | 工具 | 协议 |
|------|:---:|------|:---:|
| Gitea / GitLab | OIDC | Outline / Confluence 自托管 | OIDC / SAML |
| Grafana | OIDC | Miniflux / FreshRSS | OIDC |
| n8n / Uptime Kuma / Portainer | OIDC | Cloudflare | SAML |
| Vaultwarden / 1Panel | OIDC | Tailscale（auth extension） | OIDC |

**强制 MFA**：Settings → Security → **Enforce MFA**（全局），或更细：Policies 建 "MFA required" 策略绑定到 Login 事件，再按组/IP 段/设备信任做 step-up（例如"陌生 IP 首次登录要 passkey"）。登录方式给全员发 **WebAuthn**（手机/系统内置即可，免 App），硬件 YubiKey 用户直接走 passkey。

## 五、监控与告警（3 条就够）

1. **Kuma HTTP 探活**：`https://sso.example.com/health/`（回环 `http://127.0.0.1:9000/health/`），down 2 分钟 = critical（IdP 挂 = 所有 SSO 应用进不去，按最高优先级告警）。
2. **磁盘水位**（cron 每 10 分钟查 `/opt/authentik`）：

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/authentik | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/5/ping" \
  --data "status=down&message=authentik 数据目录 ${USE}% > 80%（开了事件日志或表膨胀，见坑 5）"
```

3. **Healthchecks 死信开关**：每晚备份成功后 ping 一次，`grace` 26h。

**备份**：每晚 `docker compose exec -T postgres pg_dump -U authentik authentik` → 压缩 → restic 推 Cloudflare R2（$0 egress；Authentik 的 DB 很小，全量通常 50-500MB/年，增量更小），保留 7 代；每月在 scratch 实例（5433）做一次恢复演练。**事件日志**：开了的话 `ak_events` 表会一直涨（部分版本无自动保留期），生产建议关掉，或加月度 `DELETE FROM ak_events WHERE created < now() - interval '30 days'` + `VACUUM` cron。

## 六、5 个坑

1. **NTP 漂移毁 SAML/JWT**：SAML 断言与 JWT 都带时间戳校验（通常 5 分钟容差），VPS 没装 chrony 或宿主机漂移后，报"签名无效/断言过期"，实际就是时钟问题。对策：`chrony` + 监控 offset；云厂商迁移/快照恢复后第一时间校时。
2. **SAML audience / ACS URL 不匹配**：断言里的 Audience URI 与应用配置的 ACS URL 必须逐字符一致（尾斜杠、路径大小写都算）。错一个字符应用直接 500 且日志难读。对策：从应用侧 SAML metadata 精确复制，别手敲；调试时开 Authentik 的 flow debugging 看原始断言。
3. **GeoLite2 没有 license**：IP 地理/风险评分靠 MaxMind DB，不给 MaxMind license key（免费注册）时启发式静默降级或数据过期，"基于 IP 风险 step-up MFA"看起来工作着实际不准。对策：领免费 key 填 `AUTHENTIK_GEOLITE_LICENSE` 环境变量，或干脆关掉 IP 启发式、只信设备信任。
4. **升级版本漂移 + 迁移锁 UI**：server 与 worker 必须同 tag，混版本直接启动失败；大版本升级时 server 容器启动先跑 DB migration，期间 UI 无响应（DB 大时几分钟以上），worker 落后一个版本时后台任务静默积压。对策：升级前 pg_dump，server+worker 一次性同版本，Kuma 的 /health/ 窗口内别误报（grace 拉长）。
5. **MFA 锁定 = 管理员被锁在门外**：Enforce MFA 之后，手机丢了/换了 = 超管进不去后台，而后台正是解锁的地方。对策：**第二个超管用 WebAuthn（passkey 跨设备同步或硬件密钥）+ TOTP 恢复码打印存 Vault**（本站 Vault 文章）；再留一个策略级豁免的应急账号，但务必套 Tailscale + IP 白名单，它是全链路最弱环。

## 七、边界：什么时候该上托管 / HA

- **>50 用户、要 99.9% SLA / 合规审计 / DR** → 托管 IdP（Okta/Auth0 付费档）是买保险，不是买存储；或 Authentik 双机 HA（2× server/worker 挂 LB，共享同一 PG+Redis）。
- **深度 SAML 企业联邦（AD 联合、大规模 JIT/SCIM 同步数百应用）** → 协议都支持，但 metadata 交换、证书轮换的维护成本是真实的，评估后再上。
- 反向边界：个人 5-30 个工具、1-5 人 → **2C4G 就是天花板**，不需要 HA、不需要 8 核；想加容量先加内存（4G→8G），加核没用（瓶颈是 PG/Redis 的 IO 与查询）。

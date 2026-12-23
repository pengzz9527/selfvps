---
title: "$1,500-84,000/yr → ~$135/yr: Self-Host Keycloak on a VPS — Open-Source SSO/IdP That Replaces Okta Workforce's Per-User Tax + $1,500/yr Minimum Contract, with SCIM Now Free in Community Edition"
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
image: /images/posts/vps-keycloak-selfhosted-okta-sso-alternative/featured-en.png
description: "Keycloak (keycloak/keycloak, Apache-2.0, single Quarkus container + PostgreSQL) on a 2C8G VPS at $0 license replaces Okta Workforce ($6-17/user/mo billed annually + $1,500/yr minimum contract: 10 users pay the $1,500 floor, 100 users Starter $7,200/yr, 500 users Core Essentials $84,000/yr, year one incl. professional services + support $105-160K) and Auth0 B2B Essentials ($150-3,800/mo by MAU tier: 10K MAU = $25,200/yr), saving 91-99.8%; self-hosted = Hetzner CX32 (~$110/yr) + R2 backups (~$8/yr) + domain (~$15/yr) = ~$135/yr. 30-minute deploy: docker compose pinned to quay.io/keycloak/keycloak:26.8.4 + Caddy loopback reverse proxy on 8080. Five pitfalls (bare 8080 on the public net = your directory + every SSO app's keys exposed; start-dev = in-memory H2, reboot amnesia; lose the PG = lose identity, every SAML cert / SCIM token reissued; no mem_limit = Java eats the whole box, peak OOM; a leaked SCIM service-account token = user-CRUD super channel). Version note: pin 26.8.4 (2026-12-21, jackson/netty CVE fixes + SAML OneTimeUse replay protection + Quarkus 3.40 LTS); 26.8.0 defaults SCIM provisioning on in community edition, adds OID4VCI/OID4VP digital wallets and stateless multi-cluster. Boundaries: <20 people / need vendor SLA + ITP -> Okta $1,500 floor; consumer <=25K MAU -> Auth0 Free; 10-500 people internal SSO -> self-host; 1000+ / 99.99 SLA -> 2-node stateless cluster (~$1,500-3,000/yr) or Enterprise."
---

# $1,500-84,000/yr → ~$135/yr: Self-Host Keycloak on a VPS — Open-Source SSO/IdP That Replaces Okta Workforce's Per-User Tax + $1,500/yr Minimum Contract, with SCIM Now Free in Community Edition

This series has already emptied out a lot of SaaS bills: [Authentik](/en/post/vps-authentik-selfhosted-sso-gateway/) covers the SSO gateway side for self-hosted apps, [GoTrue](/en/post/gotrue-selfhosted-auth-guide/) covers Supabase-lineage auth, and [Vault](/en/post/vps-vault-selfhosted-secrets-management/) covers secrets. The bill on the company-directory layer is still untouched: **enterprise IdPs — Okta / Auth0 / OneLogin**. That is the most expensive SSO tax you can pay, and it stacks two layers: a **per-user head tax** (Okta $6-17/user/mo) **plus a $1,500/yr minimum contract** (teams under 21 people pay the floor anyway), and on the consumer side an Auth0 **per-MAU head tax**. Keycloak (keycloak/keycloak, Apache-2.0) is the open-source implementation of the same capability set — OIDC + SAML 2.0 + OAuth2 + SCIM + MFA/passkeys, all included — running as a single Quarkus container plus one PostgreSQL, and the head tax drops to zero.

## 1. The math: how Okta / Auth0 bill in 2026-11

Scenario: a 10 / 100 / 500-person company with workforce SSO on Okta Workforce; a B2B SaaS with 10K MAU of end-user authentication on Auth0. Okta 2026-11 list prices (okta.com/pricing, cross-checked against third-party 2026-11/12 snapshots):

- Three published suites (all billed annually): **Starter $6/user/mo** (SSO + MFA + Universal Directory + basic provisioning + 5 Workflows), **Core Essentials $14/user/mo** (+ adaptive MFA, privileged access, lifecycle management, access governance), **Essentials $17/user/mo** (50 Workflows); Professional / Enterprise are quote-only
- **$1,500/yr minimum contract on every suite**: below ~21 users on Starter you pay the floor (10 users = $720 at list, still $1,500)
- Year one adds professional services ($20-60K) and Premier support ($14-17K at the 500-user scale)

Auth0 2026-12 list prices (auth0.com/pricing, verified 2026-11-29):

- **Free: $0 up to 25,000 MAU** (B2C and B2B at the same price), includes 5 Organizations, 1 enterprise connection, SCIM + self-service SSO, passwordless — small teams should stay on Free first, don't rush to self-host (§7 boundaries)
- B2C Essentials: $35/mo (500 MAU) → $700/mo (10K) → $3,500/mo (50K); Professional: $240/mo (500) → $1,600/mo (10K)
- B2B Essentials: $150/mo (500) → $300/mo (1K) → **$2,100/mo (10K)** → $3,800/mo (20K); Professional: $800/mo (500) → $2,400/mo (10K)
- Yearly billing = 11× the monthly price

| Scenario | 2026-11/12 list price | Annualized |
|---|---|---|
| 10-person startup (Okta Starter, hits minimum) | $1,500/yr floor (list is only $720/yr) | **$1,500** |
| 100-person company (Okta Starter) | 100 × $72/yr | **$7,200** |
| 100-person company (Okta Core Essentials) | 100 × $168/yr | **$16,800** |
| 500-person company (Okta Core Essentials) | 500 × $168/yr, year one + services/support ≈ $105-160K | **$84,000+** |
| B2B SaaS (Auth0 B2B Essentials, 10K MAU) | $2,100/mo | **$25,200** |
| B2B SaaS (Auth0 B2B Essentials, 20K MAU) | $3,800/mo | **$45,600** |
| Keycloak self-hosted | 2C8G VPS ≈ $110/yr + R2 backups ~$8/yr + domain ~$15/yr | **~$135** |

Key structure:

- **The minimum contract is a head tax on small teams**: 10 people pay the $1,500 floor ≈ paying for 21 users at list. Okta restructured pricing in 2025-26: the old a la carte model ($2 SSO + $3 MFA + $4 Lifecycle) is gone; the three bundles + the $1,500 floor is the current shape.
- **The head tax scales linearly with headcount**: 500 people on Core Essentials = $84,000/yr ≈ $168 per person per year, and the adaptive MFA / lifecycle / governance inside Core are Okta's paid features — **all of them are free in Keycloak 26.8 community edition** (SCIM provisioning on by default since 26.8.0).
- **Save 91%-99.8%**: $1,500→$135 saves 91%; $7,200→$135 saves 98.1%; $84,000→$135 saves 99.8%. Note the oncall cost of self-hosting (1 Java container + 1 PG) works out to ~$15/mo — **under 20 people, Okta's $1,500 floor is actually cheaper than self-hosting + your oncall time**. §7 says when to stay on Okta.

Self-hosted cost (2026-12 Hetzner list prices):

| Item | Annual |
|---|---|
| Hetzner CX32 (2vCPU/8GB NVMe, EUR 8.70/mo) | ≈ $110 |
| Cloudflare R2 (pg_dump + credential backups, ~5GB) | ~$8 |
| Domain (sso subdomain, Caddy ACME $0) | ~$15 |
| **Total** | **~$135** |

## 2. Self-hosted Keycloak = one container + one database

Keycloak 26.8 deploys much more cleanly than the old lines: **the Quarkus distribution has been the default since 24.0** (replacing the WildFly line), one container, sub-second cold start, a far smaller memory footprint:

| Component | Form | Responsibility |
|---|---|---|
| keycloak (quay.io/keycloak/keycloak) | single Java container (JDK 21) | AuthN/AuthZ: OIDC + SAML 2.0 + OAuth2 + login pages + admin console |
| PostgreSQL | single instance (PG 16/17/18) | the only persistent layer: users, realms, clients, certificates, SCIM data |

What you get = the three published Okta suites minus managed operations: **dual-protocol OIDC/SAML SSO (15+ mainstream apps wire up directly: GitHub, Jira, the whole Atlassian stack, Salesforce, SAML apps), MFA (TOTP/SMS/email OTP), WebAuthn passkeys, identity brokering (use your existing Google Workspace / Microsoft Entra / LDAP as the IdP — swap the SSO front door without migrating accounts), SCIM user provisioning (on by default in community edition since 26.8, replaces Okta's paid provisioning workflows), M2M client-credentials (service-to-service auth), fine-grained authorization (FGAP), and OID4VCI/OID4VP digital-wallet credentials (new in 26.8)**. What you don't get: Okta's ITP (identity threat protection), device posture, Access Gateway (on-prem tunneling), and vendor SLA + audit support — you either build the equivalents or stay on Okta (§7 boundaries).

Official sizing rules (keycloak.org performance-tuning docs + the 26.4 benchmark):

- **1 vCPU ≈ 15 password logins/sec at peak**; add +1 vCPU per 120 refresh tokens/sec; keep 150% CPU headroom
- Base memory **starts around ~1.25GB** (70% heap + ~300MB non-heap), grows with concurrent users

| User scale | Recommended |
|---|---|
| 10-100 people (≤10K user records, peak logins <15/s) | 2C4G minimum, **2C8G for headroom** (can co-locate this series' monitoring/backup stack) |
| 100-1,000 people | 4C8G |
| 1,000+ or high concurrency | 2-node **stateless cluster** (26.8 supports it without an external cache) + PG primary/reader |

## 3. 30-minute deploy: 2C8G VPS + docker compose + Caddy loopback

### 3.1 Machine prep

- 2C8G / 40GB+ SSD VPS (Hetzner CX32 as the floor; 2C4G works under 100 people, 4C8G covers 1,000)
- Docker Engine 28 + Compose v2
- DNS A record: `sso.yourdomain.com` → VPS IP, 80/443 open (80 for ACME)

### 3.2 compose (pinned)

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
    image: quay.io/keycloak/keycloak:26.8.4   # pinned; version note in §6
    restart: unless-stopped
    command: start                              # production mode (Quarkus); start-dev is dev-only, do not use
    depends_on: [db]
    environment:
      KC_BOOTSTRAP_ADMIN_USERNAME: admin
      KC_BOOTSTRAP_ADMIN_PASSWORD: ${ADMIN_PASSWORD}
      KC_DB: postgres
      KC_DB_URL: jdbc:postgresql://db:5432/keycloak
      KC_DB_USERNAME: keycloak
      KC_DB_PASSWORD: ${DB_PASSWORD}
      KC_PROXY_HEADERS: xforwarded               # behind Caddy, correct external URL/HTTPS detection
    ports:
      - "127.0.0.1:8080:8080"
    mem_limit: 2g                                # JVM is cgroup-aware; no limit = it eats the whole box (pitfall 4)
volumes:
  kc-db:
```

```bash
# /opt/keycloak/.env (never in git; .gitignore rule #1)
DB_PASSWORD=***        # openssl rand -base64 24
ADMIN_PASSWORD=***     # bootstrap admin; set a strong password at first login
```

Deploy notes:

- Since 26.4 the image source is **quay.io/keycloak/keycloak** (the Docker Hub repo is deprecated); `start` = production mode, `start-dev` = dev mode (in-memory H2 by default, **in production that's reboot amnesia**, pitfall 2)
- Keycloak keeps no filesystem state (everything lives in PG) — no data volume needed on the keycloak container; schema migrations run automatically at boot — **always back up before upgrading, never hand-delete the db volume**
- After the first `docker compose up -d`, the bootstrap admin creates the master realm; everything else happens in the admin console

### 3.3 Loopback reverse proxy (Caddy edge, this series' standard)

```
# /etc/caddy/Caddyfile
sso.yourdomain.com {
    reverse_proxy 127.0.0.1:8080
}
```

8080 binds to 127.0.0.1; the public attack surface is one Caddy 443 endpoint. But the admin console (`/auth/admin`) and SSO logins (`/auth/realms/...`) share that endpoint, so add a second layer for the admin surface: **IP allowlist or Tailscale internal access** ([this series' Tailscale post](/en/post/vps-tailscale-zero-config-remote-access/)) — separate the management plane from the login plane.

### 3.4 Verification

1. `curl -I https://sso.yourdomain.com/management/health` → 200 (management endpoints on by default in 26.x; this is the Kuma probe target)
2. Admin console → create a realm (workforce) → create a user + an OIDC client (your app) → SSO login works end to end
3. SAML federation: add a SAML client for an existing SAML app (Jira/Confluence class) → point its login URL at the Keycloak endpoint → federated login works
4. SCIM: create a service-account client + client secret in the admin console → endpoint `https://sso.yourdomain.com/scim/v1/Realms/{realm}/...` → point your HR sync / Google Workspace SCIM at it (on by default in 26.8.4; on older releases verify the `scim` feature flag)
5. `pg_isready` + Kuma probes wired up (§4)

## 4. Monitoring + backup three-piece set (this series' standard)

```bash
# 1. Uptime Kuma external probes: /management/health (60s) + /auth/realms/master (200 = alive)
# 2. Disk watermark alert: the kc-db volume >80% (identity DB = single source of truth; a full disk takes down everyone's SSO)
# 3. Healthchecks dead-man 26h on the backup pipeline (this series' Healthchecks post)
```

Backup (all data lives in PostgreSQL; Keycloak itself has no file state, so backup = the database + the credentials, two places):

```bash
# /etc/cron.daily/keycloak-backup
pg_dump -Fc -U keycloak -d keycloak -f /var/backups/keycloak/$(date +%F).dump
rclone copy /var/backups/keycloak/ r2:backups/keycloak/   # $0 egress, this series' R2 post
rclone copy /opt/keycloak/.env r2:backups/keycloak/creds/  # the two passwords = the master key; same bucket, separate dir
# keep 4 weekly + 12 monthly locally; quarterly restore drill (fresh 2C8G, restore, verify one app's SSO login + the SCIM token still works)
```

## 5. Five pitfalls

1. **Bare 8080 on the public net = your directory + every SSO app's keys exposed to the internet**. The admin console, the `/auth` login page, and the `/scim` endpoint all share one port: weak bootstrap password + public net = directory scraping (a naked SCIM endpoint = a naked user-CRUD API). Bind loopback + Caddy ACME; put the admin surface behind an IP allowlist / Tailscale; brute-force protection is on by default in 26.x, and the admin account should enforce MFA.
2. **`start-dev` in production / `:latest` floating = silent downgrade to in-memory H2 or feature drift**. `start-dev` defaults to in-memory H2 — a container restart is total amnesia. `:latest` across releases shifts feature-flag defaults (the scim, par, and other flags have had their defaults change between versions); one floating upgrade and your app SSO configs silently stop matching. Pin 26.8.4 and read the migration guide before every upgrade.
3. **Lose the PG and you lose identity — a company-wide incident**. User records, client secrets, SAML signing certs, and SCIM tokens all live in that one database: a missing backup = every SSO app fails to log in + every SAML app has to reissue its certs. Nightly `pg_dump -Fc` + `.env` to R2 ($0 egress, 7 generations); the bootstrap admin password goes in a password manager — **lose it and even the admin door is gone, and only restoring from backup gets you back in**.
4. **No mem_limit = Java eats the whole box and OOMs at peak**. The JVM is cgroup-aware by default: an unlimited container gets the host's entire RAM as heap. On a 2C4G box with PG + a restic backup running together, GC pressure makes the OOM-killer pick off keycloak first. `mem_limit: 2g` (keycloak) + `512m` (PG); 10K+ users or peak logins >15/s → 4C8G+ (official: 1 vCPU = 15 logins/sec).
5. **A SCIM service account = a user-write super channel**. A SCIM bearer token is equivalent to a user-CRUD API: leak it and an attacker creates a fake admin → takes over the whole SSO estate. The token lives in `.env` only (never in git), is served over the internal network (VPN / IP-restricted `/scim` access), rotates every 90 days; SAML entity certs and client secrets get the same treatment.

## 6. Version note

Pin `quay.io/keycloak/keycloak:26.8.4` (released 2026-12-21: fixes CVE-2026-54515 / CVE-2026-59889 (jackson-databind) and CVE-2026-59903 (netty-codec-http), adds SAML OneTimeUse brokering replay protection, Quarkus 3.40 LTS). Upgrade = change the image tag + `docker compose pull && up -d` (schema migrates automatically at boot, **always back up first**, keep the previous image for 7 days). Key 26.8.0 features: SCIM provisioning on by default in community edition, OID4VCI/OID4VP digital-wallet credentials, stateless multi-cluster (no external cache required), token-exchange delegation for AI agents. License: Apache-2.0, no copyleft — commercial use and source modification trigger no open-source obligations.

## 7. Boundaries: when to stay on Okta / Auth0

- **<20 people, need vendor SLA + support + ITP (identity threat protection) + device posture** → Okta Starter. The $1,500/yr floor (~$125/mo) is actually cheaper than self-hosting + your oncall time — **count the labor cost when you count the savings**.
- **Consumer app ≤25K MAU** → Auth0 Free covers it (25K MAU + SCIM + self-service SSO included); don't rush to self-host. 25K+ MAU consumer → Auth0 B2C ($35-3,500/mo) or self-hosted Keycloak with your own login experience.
- **10-500 people, internal workforce SSO / SAML + OIDC + SCIM / no vendor support needed** → self-host, save 91-99.8%, one 2C8G box does it all.
- **1,000+ people or peak logins >15/s, or multi-region HA / 99.99 SLA / SOC2 audit** → 2-node stateless cluster (26.8) + PG primary/replica; annual infra ~$1,500-3,000 is still <4% of the Okta bill. Need vendor audit reports + M2M quotas → Enterprise quote.
- **On-prem access tunnel (Okta Access Gateway) / device posture** → Okta-only capability; self-host and close the gap with WireGuard / Tailscale.

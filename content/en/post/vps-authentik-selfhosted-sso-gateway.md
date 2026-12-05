---
title: "Okta at $14-23/user/mo? Self-Host Authentik: $0 SSO + MFA Gateway on a 2C4G VPS"
date: 2026-12-05
slug: vps-authentik-selfhosted-sso-gateway
tags: ["VPS", "Authentik", "SSO", "OAuth2", "OIDC", "SAML", "MFA", "Self-hosting", "Cloud Cost Savings", "DevOps"]
draft: false
image: /images/posts/vps-authentik-selfhosted-sso-gateway/featured.png
description: "Authentik (Python/Django + PostgreSQL + Redis, 4 containers ~400-800MB idle) on a 1C2G/2C4G VPS at $0 marginal cost delivers OIDC/SAML/SCIM + TOTP/WebAuthn MFA + policy engine, replacing Okta ($14-23/user/mo, 10 users = $140-230/mo), OneLogin, Auth0 Essentials and Entra P1; a 10-person team saves $1000-1900/yr. 30-min deploy: docker-compose (postgres/redis/server/worker) + cgroup hard caps + Caddy ACME public edge (9000 loopback-only); one OIDC app wires Gitea/Grafana/n8n/Uptime Kuma/Portainer/Vaultwarden; 3 alerts (Kuma /health/, DB disk >80%, Healthchecks dead-man on backup) + nightly pg_dump -> restic -> R2 ($0 egress); 5 pitfalls (NTP skew breaks SAML, audience/ACS mismatch, GeoLite2 without license, upgrade migration locks UI, MFA lockout with no second admin); boundary: >50 users / SLA / DR -> managed or dual-node HA."
---

# Okta at $14-23/user/mo? Self-Host Authentik: $0 SSO + MFA Gateway on a 2C4G VPS

Past a certain point in the self-hosting journey you hit a very practical pain: **every tool has its own account set** — one for Gitea, one for Grafana, one for n8n, another for Portainer. Passwords scatter everywhere, forgotten/stolen credentials are a weekly event, and per-tool MFA is miserable. The textbook fix is an identity platform (IdP): Okta at $14-23/user/mo (usually sold in 10-user minimums, **$140-230/mo**), OneLogin $1-4/user/mo, Entra ID P1 $8/user/mo, Auth0 free-tier with only basic MFA and Essentials from $9/mo + per-MAU overage. A 10-person team spends **$1000-1900/yr** — and the **user directory, MFA keys and login records all live on someone else's servers**.

Identity is one of the best self-hosting-ROI scenarios: **one Python service + Postgres + Redis, 400-800MB idle, runs on 1C2G, comfortable on 2C4G, $0 marginal cost**. One Authentik OIDC app plugs every self-hosted tool into the same SSO + enforced MFA. Plenty for a personal stack of 5-30 tools or a small team of 1-10 people.

## 1. The Cost Math: Do It Before You Build

Scenario: small team / solo developer, 1-10 users, 20-40 internal tools needing SSO + MFA, directory data never leaves your server.

| Option | Unit price (approx.) | 10 users/mo | Notes |
|------|:---:|:---:|------|
| Okta | $14-23/user/mo (min. 10) | $140-230 | SSO + MFA + directory |
| OneLogin | $1-4/user/mo | $10-40 | enterprise-oriented |
| Entra ID P1 | $8/user/mo | $80 | M365 ecosystem |
| Auth0 Essentials | $9/mo + $45/2.5K MAU overage | $50-100 | free tier = basic MFA only |
| **Self-hosted Authentik (existing VPS)** | **$0** | **$0** | 4 containers, ~400-800MB |
| **Self-hosted (dedicated 2C4G, Hetzner tier)** | $5-9/mo | **$5-9** | Replaces every option above |

**Saves $1000-1900/yr for a 10-person team**, and the directory / MFA keys / login audit trail are entirely yours (export, delete, retention — your call). Caveat: a managed IdP's real value is **99.9% SLA + compliance (SOC2 etc.) + zero ops** — if "the IdP is down for 30 minutes so nobody can reach the internal portal" is not fatal for you, self-hosting is the rational choice.

## 2. What Authentik Is: One Service Runs the Whole Identity Chain

**Authentik** (goauthentik, MIT license) is an open-source identity platform with a tiny stack:

- **Python/Django + Celery + PostgreSQL + Redis**: four containers in Docker (postgres, redis, server, worker), **~400-800MB total idle** — tight on 1C2G, comfortable on 2C4G.
- **Full protocol set**: egress **OIDC/OAuth2, SAML 2.0, SCIM, LDAP** — whatever the downstream app wants; ingress can **federate** existing sources (LDAP/AD/other SAML/OIDC IdPs, GitHub/Google/Microsoft social), so you never have to migrate an old directory.
- **MFA**: TOTP (authenticator app), **WebAuthn/passkeys** (hardware key or OS built-in), Duotag — globally enforced or targeted per-app / per-policy.
- **Access control**: groups + a policy engine (policy-bundles) attached to apps/events: by group, IP range, device trust, MFA state; JIT auto-provisioning (first login creates the user).
- **Events & audit**: login/authorization events are loggable (in production: disable or add cleanup, see Pitfall 5); the REST API covers everything (create apps, users, query events — all `curl`-able).

In one line: **bidirectional OIDC/SAML + enforced MFA + policy engine — a 4-container stack at $0 replacing Okta's entry tier at $140-230/mo**.

## 3. Deployment: docker-compose + Caddy (Debian 12 / Ubuntu 22.04+, 1C2G up, 2C4G recommended)

```bash
# 0) Directories and keys
mkdir -p /opt/authentik/{postgres,redis}
export AUTHENTIK_SECRET_KEY=*** rand base64 32)   # write to /opt/authentik/.env, shared by server/worker
export AUTHENTIK_POSTGRESQL_PASSWORD=*** rand 32)
export AUTHENTIK_REDIS_PASSWORD=*** rand 32)
```

`/opt/authentik/docker-compose.yml` (all ports on the internal Docker network; 9000 loopback-only; cgroup hard caps so an OOM can't take down neighbors):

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
    image: ghcr.io/goauthentik/server:latest   # pin an explicit tag in prod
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
    image: ghcr.io/goauthentik/server:latest   # MUST match server's tag (Pitfall 4)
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
# First run: open 127.0.0.1:9000 (via Tailscale/SSH tunnel) and run the wizard:
# create the super-admin + set the public URL (sso.example.com)
```

Public edge goes through Caddy (ACME auto-certs; 9000 never exposed directly — the IdP is the crown jewel; bare on the internet = credential stuffing + total SSO-app compromise):

```
# /etc/caddy/Caddyfile
sso.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:9000
}
```

Extra lock on the admin surface: let Caddy serve the SSO flow paths (`/if/`) publicly, and keep `/api/v3/` plus the rest of the admin UI behind Tailscale-only IPs (path matching, or simply admin-via-Tailscale).

## 4. Wiring Downstream Apps: One OIDC App + Enforced MFA

In the Authentik UI (or the REST API at `/api/v3/integrations/application/` — fully automatable): **Applications → New → OAuth2/OpenID**, pick a "Standard" provider; saving hands you the Client ID / Secret. All apps can share one provider, or one per app for cleaner isolation.

**Example 1: Gitea** (Admin Console → Authentication → OAuth):

```
Provider Name:  authentik
Provider URL:   https://sso.example.com/if/<slug>/application/o/<CLIENT_ID>/
Client Key:     <CLIENT ID>
Client Secret:  <SECRET>
Scopes:         openid email
AutoCreateUser: on          # JIT: first login creates the user
```

**Example 2: Grafana** (`grafana.ini`):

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

Protocol map for common tools (all supported — pick the matching protocol when creating the app in the UI):

| Tool | Protocol | Tool | Protocol |
|------|:---:|------|:---:|
| Gitea / GitLab | OIDC | Outline / Confluence (self-hosted) | OIDC / SAML |
| Grafana | OIDC | Miniflux / FreshRSS | OIDC |
| n8n / Uptime Kuma / Portainer | OIDC | Cloudflare | SAML |
| Vaultwarden / 1Panel | OIDC | Tailscale (auth extension) | OIDC |

**Enforce MFA**: Settings → Security → **Enforce MFA** (global), or finer-grained: create an "MFA required" policy bound to the login event, then step-up by group / IP range / device trust (e.g. "first login from a new IP needs a passkey"). Issue **WebAuthn** to everyone (phone/OS built-in, no app needed; hardware-key users just use passkeys as-is).

## 5. Monitoring & Alerts (Three Is Enough)

1. **Kuma HTTP probe**: `https://sso.example.com/health/` (loopback `http://127.0.0.1:9000/health/`), down 2 min = critical (dead IdP = every SSO app unenterable; highest-priority alert by definition).
2. **Disk watermark** (cron every 10 min on `/opt/authentik`):

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/authentik | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/5/ping" \
  --data "status=down&message=authentik data dir ${USE}% > 80% (event log enabled or table bloat, see Pitfall 5)"
```

3. **Healthchecks dead-man's switch**: ping once after the nightly backup succeeds, `grace` 26h.

**Backup**: nightly `docker compose exec -T postgres pg_dump -U authentik authentik` → compress → restic push to Cloudflare R2 ($0 egress; the Authentik DB is small — typically 50-500MB/yr in full form, deltas even smaller), keep 7 generations; monthly restore drill into a scratch instance on port 5433. **Event log**: when enabled, the `ak_events` table grows unbounded (some versions have no automatic retention) — disable it in production, or add a monthly `DELETE FROM ak_events WHERE created < now() - interval '30 days'` + `VACUUM` cron.

## 6. Five Pitfalls

1. **NTP skew breaks SAML/JWT**: SAML assertions and JWTs carry timestamp checks (typically 5-minute tolerance). A VPS without chrony, or a host whose clock drifted after migration/restore, yields "invalid signature / assertion expired" errors that are actually clock problems. Fix: `chrony` + offset monitoring; verify time first thing after any cloud migration or snapshot restore.
2. **SAML audience / ACS URL mismatch**: the Audience URI in the assertion must match the app's configured ACS URL character-for-character (trailing slashes and case count). One wrong character → the app 500s with an unreadable log. Fix: copy exact values from the app's SAML metadata, never type them by hand; enable Authentik's flow debugging to inspect the raw assertion.
3. **GeoLite2 without a license**: IP geo/risk scoring uses a MaxMind DB; without a MaxMind license key (free to register) the heuristics silently degrade or run on stale data — "IP-risk step-up MFA" *looks* like it works but isn't. Fix: grab a free key into the `AUTHENTIK_GEOLITE_LICENSE` env var, or disable IP heuristics and trust device-trust only.
4. **Upgrade version drift + migration lock**: server and worker must share the exact same tag — mixed versions fail to boot; on a major upgrade the server container runs DB migrations on boot and the UI is unresponsive meanwhile (minutes on a large DB), while a laggard worker silently backs up background tasks. Fix: pg_dump before upgrading, bump server+worker in one shot, and stretch the /health/ grace window so Kuma doesn't false-alarm mid-migration.
5. **MFA lockout = admins locked out**: after Enforce MFA, a lost/changed phone means the super-admin can't reach the admin UI — which is the very place you'd unlock. Fix: **a second super-admin on WebAuthn (passkey synced across devices or a hardware key) + printed TOTP recovery codes stored in Vault** (see the Vault article on this site); keep one policy-exempt break-glass account, but put it behind Tailscale + IP allowlist — it's the weakest link in the chain.

## 7. Boundaries: When to Go Managed / HA

- **>50 users, need a 99.9% SLA / compliance audit / DR** → a managed IdP (paid Okta/Auth0) is insurance, not storage; or run Authentik HA (2× server/worker behind an LB sharing one PG+Redis).
- **Deep SAML enterprise federation (AD join, large-scale JIT/SCIM to hundreds of apps)** → the protocols are all supported, but metadata exchange and cert-rotation maintenance is real work; estimate before committing.
- Reverse boundary: 5-30 personal tools, 1-5 people → **a 2C4G VPS is the ceiling**; no HA, no 8-core box; if you need more headroom add RAM (4G→8G) before cores — the bottleneck is PG/Redis IO and queries, not CPU.

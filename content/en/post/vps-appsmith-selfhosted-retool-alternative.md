---
title: "Self-Host Appsmith on a VPS: Open-Source Internal Tool Builder That Replaces Retool ($5,700/yr → $600/yr, No Seat Cap)"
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
image: /images/posts/vps-appsmith-selfhosted-retool-alternative/featured-en.png
description: "A 20-person team (5 tool builders + 15 app-only internal users) on Retool Team annual pays 5×$10 + 15×$5 = $125/mo = $1,500/yr; Business annual is 5×$50 + 15×$15 = $475/mo = $5,700/yr — and SSO/SCIM/audit logs sit in the quoted Enterprise tier. Appsmith is an Apache-2.0 open-source internal tool platform (41k+ GitHub stars): a drag-and-drop page builder with 200+ datasource connectors (Postgres/MySQL/MongoDB/REST/GraphQL), free to self-host, no user cap, no license key. This post walks the full deployment on a 4C8G VPS: an all-in-one container (embedded MongoDB + Redis) pinned at appsmith/appsmith-ce:v2.7.3, the container's internal port 80 mapped to 127.0.0.1:3000 only, Caddy ACME edge, and the single /appsmith-stacks volume that holds the embedded Mongo data + docker.env (the encryption password+salt, private-key-grade — back it up together) + git-storage. Monitoring: Kuma HTTP probe on /api/v1/ping, disk >80% alert, 26-hour Healthchecks dead-man. Backup: daily restic of the whole stacks volume (container stopped for a consistent Mongo snapshot) to Cloudflare R2 (per-GB pricing, $0 egress). VPS ~$50/month = ~$600/year — 89% off Retool Business, 60% off Team, $0 license, unlimited seats. Includes a Retool 2026 pricing breakdown (builder/internal-user dual pricing), the version wave (pin v2.7.3, v2.8.x native-SAML-by-default and the MongoDB SSRF-filter breaking change), 5 pitfalls, and when to stay on Retool."
---

We already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/) (project management), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support), [AnythingLLM](/en/post/vps-anythingllm-selfhosted-glean-alternative/) (search), [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (e-signatures), and [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/) (team chat) to our own metal. One SaaS invoice still bleeds money every month without much noticing: **internal tooling**. Ops dashboards, data views, approval flows, support back offices, internal reports — every team glues databases and APIs into little apps, and the default choice is Retool or a similar hosted platform.

The subtle part of that invoice is that **Retool bills on two tracks: builders vs. internal users**. The people who build the tools pay builder prices (expensive); the people who just use them pay internal-user prices (cheaper, but it still adds up per head). Want SSO, audit logs, Git source control? You get pushed into the quoted Enterprise tier. Today we close that gap: **self-host Appsmith to replace Retool — Apache-2.0, no seat cap, $0 license.**

## 1. The math: what a 20-person team pays Retool

Retool's published pricing (2026):

| Plan | Builder (builds tools) | Internal user (uses tools) | Key limit / value |
| --- | --- | --- | --- |
| Free | $0 | $0 | Up to 5 users, 250 AI credits/mo — fine to try, not production |
| Team | $10/mo annual, $12/mo monthly | $5/mo annual, $7/mo monthly | Unlimited users, 1,000 AI credits/mo; **no audit logs / fine-grained roles** |
| Business | $50/mo annual, $65/mo monthly | $15/mo annual, $18/mo monthly | Unlimited users, 3,000 AI credits/mo, audit logs, rich permissions, external users + embedded apps |
| Enterprise | Quoted | Quoted | **SSO/SCIM, Git source control, self-hosting**, 10,000 AI credits |

Notice the last row: Retool locks **self-hosting** and SSO into the quoted Enterprise tier — the vendor itself does not sell a cheap "run it yourself" path.

A typical 20-person team: 5 builders (devs/ops/analysts who build internal tools), 15 internal users who just use them (support, sales, ops). On Team annual:

```
5 × $10 + 15 × $5 = $125/mo = $1,500/yr
```

Audit logs and rich permissions (which most teams need eventually) force Business annual:

```
5 × $50 + 15 × $15 = $475/mo = $5,700/yr
```

And SSO against your corporate IdP? Not in Team or Business — Enterprise, quote-based.

The self-hosted option:

```
4C8G VPS ($40~50/mo, this series' 4C8G tier, e.g. Hetzner AX41) ≈ $540/yr
+ domain $10/yr + R2 backup (a few GB) ≈ $15/yr
= ~$600/yr
+ $0 license (Apache-2.0), no seat cap — 20 users or 200, the bill doesn't move
```

**Retool Business $5,700 → $600: 89% off; Retool Team $1,500 → $600: 60% off.** Two things matter more than the sticker price: first, the tool definitions, queries, and datasource configs live on your own VPS — **your database connection strings and API keys never go to a third-party SaaS** (and internal-tool platforms are exactly where your most sensitive databases get connected). Second, the AI: Retool's pooled 3,000 AI credits are metered and cost extra when you exceed them; on Appsmith you can wrap your existing [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/)/Ollama box in a REST datasource and build AI features into internal tools at **$0 marginal cost**.

## 2. What Appsmith is, and whether it's enough

[Appsmith](https://appsmith.com) is an open-source internal-tooling / low-code platform (core under Apache-2.0, 41k+ GitHub stars), positioned as the self-hosted Retool: a drag-and-drop page builder with 200+ datasource connectors (Postgres, MySQL, MongoDB, REST, GraphQL, Redis, S3, …). Component output binds straight into buttons, tables, and charts; JS custom logic runs in the page or the server; published pages go to your team on the intranet.

The edition/price map on both sides (2026):

| Tier | Price | License / delivery | Key limits |
| --- | --- | --- | --- |
| **Appsmith CE (self-hosted)** | Free, no user cap | Apache-2.0 | **No SSO (SAML/OIDC/SCIM), no audit logs, no custom roles** — those are paid tiers |
| Appsmith Business (self-hosted, license key required) | $15/user/mo (≤99 users) | Commercial | Custom roles, audit logs, workflows, reusable packages, branding removal |
| Appsmith Enterprise | $2,500/mo (100 users) | Commercial | SAML/OIDC SSO, SCIM, CI/CD, private embedding, air-gapped, SLAs |
| Retool Free | $0 | Cloud | ≤5 users, 250 AI credits |
| Retool Team / Business | See table above | Cloud | Self-hosting and SSO only in Enterprise (quoted) |

One-line verdict: **standard internal-tooling use cases (dashboards over your own DBs/APIs, approval flows, data views, admin back offices) are fully covered by Appsmith CE with no seat cap; if you need SSO/SCIM/audit/CI-CD, buy the Appsmith Business/Enterprise license and still deploy it yourself, or stay on Retool Enterprise.**

Tech stack and sizing: the official deployment is an **all-in-one container** — Appsmith (Node) + embedded MongoDB (the primary store: every app, workspace, user, and datasource definition) + Redis (sessions/cache) + PostgreSQL (used by Keycloak/Temporal; from v2.8 SAML runs natively and no longer needs it, and since v2.5 the native workflow engine dropped the Temporal dependency). The vendor's starting point is **2 vCPU + 8 GB** (the AWS AMI's minimum tier is t3.large, also 2C8G) — note that **8 GB is a hard floor**. This is one of the few tools in this series that genuinely needs the 4C8G tier, not 2C4G.

## 3. Deployment: 30 minutes on a 4C8G VPS + Docker

### 3.1 Machine prep

Same as the series: Hetzner AX41 / equivalent (4C8G), Ubuntu 24.04, Docker installed.

```bash
sudo apt install -y caddy
sudo systemctl enable --now caddy
```

> Do **not** cram Ollama/vLLM onto this box: the all-in-one container's embedded MongoDB and the Node runtime share the 8 GB, and inference jobs would OOM it. Keep models on the dedicated inference box ([the vLLM post](/en/post/vps-vllm-selfhosted-llm-inference-api/)); Appsmith reaches it via `host.docker.internal` (see 3.5).

### 3.2 Layout

```
/opt/appsmith/
├── compose.yaml
├── stacks/            # -> /appsmith-stacks: embedded Mongo data + configuration/docker.env + git-storage
└── logs/              # -> /appsmith-logs
```

### 3.3 Docker Compose (pinned version)

**Version policy first**: as of 2026-12-12 the release line is **v2.7.3 (released 2026-12-02, 10 days stable)**; **v2.8.0 (12-10) / v2.8.1 (12-11) are a two-day-old wave** (native SAML by default, Keycloak 26.8.2, the MongoDB datasource SSRF filter — a breaking change, see Pitfall 4). Per this series' habit we **don't chase the day's release**: pin `v2.7.3` in production; fresh installs or teams that want native SAML can start on `v2.8.1` directly.

Use the **`appsmith-ce`** image (Apache-2.0, free, no user cap, no license key); `appsmith-ee` is the commercial edition (a free trial tier, upgradeable, but under a commercial license):

```yaml
services:
  appsmith:
    image: appsmith/appsmith-ce:v2.7.3     # pinned, never :latest
    container_name: appsmith
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    ports:
      - "127.0.0.1:3000:80"                # key: the container listens on 80 internally; loopback only, Caddy proxies in
    volumes:
      - /opt/appsmith/stacks:/appsmith-stacks   # all state lives in this one volume (see 3.2)
      - /opt/appsmith/logs:/appsmith-logs
    extra_hosts:
      - "host.docker.internal:host-gateway"  # key: reach the host's Ollama/vLLM from inside the container
    environment:
      TZ: Asia/Shanghai
    mem_limit: 6g                          # 4C8G: all-in-one (app+mongo+redis+keycloak-pg) gets 6G
    cpus: 3.5
    healthcheck:
      test: curl -fsS http://localhost:80/api/v1/ping || exit 1
      start_period: 5m                    # first boot initializes the embedded DBs; slow is normal
      interval: 30s
      timeout: 10s
      retries: 10
```

```bash
mkdir -p /opt/appsmith/{stacks,logs}
docker compose -f /opt/appsmith/compose.yaml up -d
```

### 3.4 Caddy ACME + reverse proxy

`/etc/caddy/Caddyfile`:

```
tools.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
sudo systemctl reload caddy
curl -s http://127.0.0.1:3000/api/v1/ping          # first boot can take up to 5 minutes; then expect 200
```

### 3.5 First boot and hardening

1. Open `https://tools.example.com` in a browser and create the admin account (first-boot admin);
2. Create a workspace, connect a real datasource (Postgres/MySQL/REST — any), drop a table + filters, hit "Publish", and log in with a second account to verify read-only access;
3. **Turn off "Sign up for new user" in admin settings** — a fresh CE instance allows public signup by default; leaving it on hands a self-service registration portal to the internet;
4. For AI features in internal tools: add a REST datasource pointing at your inference box's Ollama/vLLM (`http://host.docker.internal:11434/v1` — note the `host-gateway` from 3.3; inside the container `localhost` is the container itself, not the host), wrap chat completions in a JS action, and hang it on a page — **AI in your internal tools at $0 marginal cost**.

## 4. Monitoring & backup

### 4.1 Monitoring: three probes

| Probe | Target | Cadence | On failure |
| --- | --- | --- | --- |
| Kuma HTTP (self-hosted, this series) | `https://tools.example.com/api/v1/ping` (expect 200) | 1/min | Telegram alert |
| Disk >80% | `/opt/appsmith/stacks` (embedded Mongo data + git clones — the main growth source) | 5 min | Telegram alert |
| Healthchecks dead-man | Daily 03:10 restic run pings on success; **26h without a ping = backup broke** | daily | Telegram alert |

### 4.2 Backup: restic → R2 ($0 egress)

All of Appsmith's state is one volume, `/opt/appsmith/stacks`, and its three parts have different restore priorities: **embedded MongoDB (every app/datasource/user definition) > `configuration/docker.env` (the encryption password+salt — private-key-grade) > git-storage (clones of Git-connected apps)**.

Because the embedded MongoDB runs inside the container, the cleanest routine is a **daily stopped-container snapshot** (a few seconds of downtime, inside the 03:10 maintenance window):

```bash
#!/usr/bin/env bash
# /root/bin/appsmith-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) stop the container for a consistent embedded-MongoDB snapshot (a few seconds of downtime)
docker compose -f /opt/appsmith/compose.yaml stop appsmith

# 2) restic the whole volume (embedded Mongo + docker.env encryption keys + git-storage)
restic -r r2:bucket backup /opt/appsmith/stacks --tag "appsmith-$(date +%F)"
restic forget --tag "appsmith-*" --keep-daily 7 --keep-weekly 4 --prune

# 3) bring it back
docker compose -f /opt/appsmith/compose.yaml start appsmith

curl -s "https://hc.example.com/ping/appsmith-backup"
```

```bash
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/appsmith-backup.sh >> /var/log/appsmith-backup.log 2>&1" ) | crontab -
```

Restore drill: monthly, grab a clean 4C8G box, `restic restore` the whole stacks volume, boot the container, and verify: old apps open, datasources still connect, and — the check that specifically proves the docker.env encryption keys pair with the Mongo data — **an old account password still logs in**. Miss either half of that pair and every password and datasource credential in the DB is undecryptable.

### 4.3 Cost

```
Backup 1~5 GB/mo (Mongo growth + git clones) → R2 standard storage $0.015/GB·mo ≈ $0.1/mo, $0 egress
```

## 5. Five pitfalls and the boundary

### Pitfall 1: exposing port 3000 = a free multi-tenant internal-tool SaaS for the internet

The `127.0.0.1:3000:80` binding in compose **is not optional**: flip it to `0.0.0.0` and, with CE's default-open signup still on, your instance becomes a public self-service internal-tooling platform — any stranger can create a workspace, connect datasources reachable from the server, and publish web pages over your internal APIs. Internal tooling is more dangerous than team chat, because it's *meant* to hold database connection strings and API keys.

### Pitfall 2: the encryption password + salt in `docker.env` is private-key-grade — lose it and the whole DB is ciphertext

`/opt/appsmith/stacks/configuration/docker.env` holds the generated encryption password + salt that **user passwords and datasource credentials are encrypted with**. It pairs with the Mongo data: back up Mongo without docker.env (or vice versa) and the restore is an instance where "the data is there but can't be read" — old accounts won't log in, datasources won't connect. That's why the backup script takes the whole volume, and why the restore drill includes "old passwords still work." Treat it like an SSH private key: 0600, into restic, offsite copy.

### Pitfall 3: 8 GB is a hard floor — co-locating heavy workloads OOMs the embedded Mongo

The vendor's starting point is 2 vCPU + 8 GB (the minimum AWS AMI tier is t3.large, also 8 GB), because the all-in-one container splits memory between Appsmith (Node), embedded MongoDB, and Redis. Put Ollama/vLLM or other heavy services on the same 4C8G box and swap kicks in, the embedded Mongo loses its cache, and pages get visibly slow. The flip side: **if you only have 4C4G, don't run all-in-one** — externalize MongoDB/Redis into separate containers (`mongo` official image + `redis:alpine`) and point Appsmith at them with `APPSMITH_DB_URL`/`APPSMITH_REDIS_URL`; the app itself then fits in ~2 GB. There's also a 2025-08 gotcha for the externalized path: Bitnami's image repository moved wholesale to `bitnamilegacy`, so compose files copied from pre-2025 tutorials that reference `bitnami/mongodb` won't pull — use `bitnamilegacy/*` or switch to the official `mongo` image.

### Pitfall 4: v2.8.x has breaking changes — read the release notes before upgrading

This is the most "right on time" one. The v2.8.1 (2026-12-11) release notes state: **MongoDB datasources now block connections to Appsmith's own platform MongoDB** (a new SSRF filter) — any app of the "query the Appsmith platform DB" variety (the Monitor-App-Usage pattern in the official docs) stops working after the upgrade; restoring access means setting `APPSMITH_DISABLE_MONGODB_SSRF_FILTER=true` and restarting (which disables the security filter — your call). The same version upgrades the bundled Keycloak to 26.8.2 for EE (fixing CVE-2026-111497), and the vendor is explicit: **back up the Keycloak database before upgrading**, or a rollback breaks SAML sign-in. So the upgrade window = stop the container and run the 4.2 backup first → change one tag line in compose → after boot, verify the 3.5 checklist before letting traffic through.

### Pitfall 5: `:latest` + upgrading without keeping the old image = no rollback, and Mongo schema migration is one-way

MongoDB schema migrations are one-way; after `:v2.7.3` → `:v2.8.x`, the data files may not boot under 2.7 anymore. Per this series' habit: before upgrading, `docker pull appsmith/appsmith-ce:v2.7.3` to confirm the old tag is still local, keep the old image for 7 days, and the whole-volume snapshot from 4.2 is your exit ramp; don't chase the day's release — read the release notes (scan for breaking changes; Pitfall 4 is the example) and community issues first, follow once it settles.

### When to stay on Retool

- Heavy compliance, SSO (SAML/OIDC)/SCIM/audit logs/CI-CD required → buy the Appsmith Business ($15/user/mo) or Enterprise ($2,500/mo floor) license and deploy it yourself, or stay on Retool Enterprise;
- Team <5 people, occasional little tool → Retool Free (≤5 users) is enough; don't spin up a VPS;
- Just want chart dashboards, no CRUD panels → [Metabase](/en/post/metabase-ai-nl2sql-selfhosted-bi/) is lighter; want workflow automation → [n8n](/en/post/n8n-ai-automation-workflows/).

## 6. Version & upgrade path

- **Currently pinned v2.7.3** (released 2026-12-02, 10 days of community validation, stable);
- **The v2.8.x wave** (12-10/12-11): native SAML by default (no more bundled Keycloak/PostgreSQL dependency — SAML actually gets lighter), the native workflow engine, and the MongoDB SSRF filter (breaking). Fresh installs can start on `v2.8.1`; production instances wait one week of community feedback before following;
- `docker pull` for new tags every 2 weeks; upgrade window is Sunday 03:00 maintenance (same window as the backup script — backup first, then upgrade); whole-volume restic before every upgrade; keep the old tag for 7 days;
- Don't chase the day's release — read the release notes (scan for breaking changes) and community issues first, patch once it settles.

## Wrap-up

One more brick on the self-hosted wall: **Appsmith replaces Retool, $5,700/yr → $600/yr, $0 license, no seat cap.** Scheduling (Cal.com), wiki (Docmost), project management (OpenProject), LLM (vLLM), support (Chatwoot), search (AnythingLLM), e-signatures (Documenso), team chat (Mattermost), and internal tooling (Appsmith) — nine SaaS blocks now live on the same set of VPS boxes, the annual bill dropping from six figures to three. And this particular block is the most valuable of the bunch: it's where your most sensitive databases get connected. Connection strings, API keys, and tool definitions all stay in your own rack.

Next post candidate: build the nine-block SaaS fleet's "unified ops dashboard" as an Appsmith app itself — the three-probe monitoring, restic backup status, R2 usage, and per-VPS bills on one board, closing the ops loop of this series inside your own rack too.

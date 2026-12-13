---
title: "Self-Host Twenty on a VPS: The Open-Source CRM That Replaces HubSpot & Salesforce ($12,300/yr → ~$80/yr, No Seat Cap)"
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
image: /images/posts/vps-twenty-selfhosted-crm-alternative/featured-en.png
description: "Twenty (AGPL-3.0 core + application exception, 62k+ GitHub stars) on a 2C4G VPS at $0 marginal cost, replacing HubSpot Sales Hub Professional (10 seats × $90/seat + $1,500 onboarding = $12,300 year one), Salesforce Pro Suite ($12,000/yr, API extra +$25/seat) and Pipedrive Growth ($4,680/yr); 92% off even vs. Twenty's own SaaS, Twenty Cloud Pro ($1,080/yr). 30-minute deploy: docker compose, 4 containers (server on loopback 3000 + worker + pg16 + redis noeviction), pinned twentycrm/twenty:v2.70.0 (install script rejects `latest`), Caddy ACME edge; .env trio (ENCRYPTION_KEY is private-key-grade, PG password without special chars, SERVER_URL must be set); 3 alerts (Kuma /healthz, volume >80%, Healthchecks 26h dead-man) + nightly pg_dump -Fc + attachments volume + .env restic→R2 ($0 egress) + monthly 5433 clean-box restore drill + zero-downtime key rotation via FALLBACK_ENCRYPTION_KEY; 5 pitfalls (naked 3000 = public multi-tenant CRM, lost key = all OAuth/TOTP secrets orphaned, :latest + breaking changes, empty-string-means-configured env semantics, missing worker = silent queue backlog); version note: pin v2.70.0 (2026-12-07); boundary: SSO-SCIM/audit/SLA → Organization license $19/seat (self-hosted) or Cloud $39/seat, <3 people → HubSpot Free / Pipedrive Lite. RAM-before-cores; dark gradient covers zh/en."
---

# Self-Host Twenty on a VPS: The Open-Source CRM That Replaces HubSpot & Salesforce ($12,300/yr → ~$80/yr, No Seat Cap)

We've already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/) (project management), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support), [AnythingLLM](/en/post/vps-anythingllm-selfhosted-glean-alternative/) (search), [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (e-signatures), [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/) (team chat), and [Appsmith](/en/post/vps-appsmith-selfhosted-retool-alternative/) (internal tools) onto our own metal. One SaaS invoice is among the most expensive of them all: **the CRM**.

That invoice has three hidden taxes:

1. **Per-seat billing with feature walls** — HubSpot locks sequences/forecasting behind the $90/seat/mo Professional tier, plus a mandatory one-time onboarding fee; Salesforce charges $25/seat/mo extra just for the API;
2. **Your customer data sits on someone else's hardware** — contacts, deals, closed revenue, and every piece of communication, all in a third-party datacenter; switching vendors = export, cleanse, re-import;
3. **Price only moves up** — SaaS pricing pages get re-tiered every half-year; seats, features, and add-ons all ratchet.

Today the CRM joins the VPS: **Twenty — the open-source Salesforce alternative (AGPL-3.0, 62k+ GitHub stars), 2C4G box, 4 containers, $0 license, no seat cap.**

## 1. The math: what a 10-person sales team pays for a CRM

2026 published pricing (annual billing):

| Product | Plan | Per-seat | 10 seats × 1 yr | Extra costs |
| --- | --- | --- | --- | --- |
| HubSpot | Sales Hub Professional | $90/seat/mo | $10,800 | **Mandatory** one-time onboarding $1,500 → $12,300 year one |
| Salesforce | Pro Suite | $100/seat/mo | $12,000 | Web Services API extra +$25/seat/mo → $15,000 |
| Pipedrive | Growth | $39/seat/mo | $4,680 | Automations/email sequences start here |
| Zoho CRM | Standard | $14/seat/mo | $1,680 | — |
| **Twenty Cloud** | Pro | $9/seat/mo | $1,080 | The SaaS host of the same code |

Two details worth noticing: HubSpot's mixed-tier rule re-prices every seat in the account to the highest tier the first invoice you mix on; and Salesforce's API being a paid add-on means any automation integration costs another $3,000/yr on top of $12,000.

The self-hosted side:

```
2C4G VPS (Hetzner CAX21 tier ≈ $6-7/mo) ≈ $80/yr
+ domain $10/yr + R2 backups (tens of GB) ≈ $5/yr
= ~$95/yr
+ license $0 (AGPL-3.0), no seat cap — 10 or 100 seats, the bill doesn't move
```

**HubSpot Professional year one $12,300 → ~$95, 99% off; Salesforce Pro Suite $12,000 → ~$95, 99% off; even against Twenty's own SaaS (Cloud Pro, $1,080/yr), 92% off.** And the marginal-cost logic holds: if the VPS already runs [n8n](/en/post/n8n-ai-automation-workflows/), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/), and [VictoriaMetrics](/en/post/vps-victoriametrics-selfhosted-metrics-store/), Twenty adds $0 — its AI features (summarization, deal scoring, follow-up drafts) point at your own inference box at $0.17-0.35/M output tokens, not HubSpot's metered credits.

## 2. What Twenty is, and whether it can replace

[Twenty](https://twenty.com) pitches itself as "the open alternative to Salesforce, designed for AI":

- **Moldable data model**: companies/contacts/deals plus custom objects, fields, and views in TypeScript — the CRM can grow into your own domain shape;
- **Workflows + AI agents**: trigger→action automations built in; AI tasks (email summaries, deal scoring, follow-up drafts) can run against a local LLM;
- **Two-way email/calendar sync**: Google Workspace and Microsoft 365 mailboxes and calendars sit inside the CRM UI; customer communications auto-attach to the right record;
- **API-first**: REST + GraphQL + webhooks, MIT-licensed CLI/SDKs — build on Twenty like your own backend;
- **Importers**: CSV, HubSpot, and Salesforce exports move over in one shot — switching cost compressed to a single import.

**The license is the part commercial users must read**: Twenty's core is AGPL-3.0 with an "Application Exception" — **apps you build against the published REST/GraphQL APIs, webhooks, and SDKs do not inherit AGPL and may be licensed however you want, including proprietary terms**. The CLI, SDKs, and UI component library are MIT. Only files marked `/* @license Enterprise */` carry the commercial license. In practice: **running Twenty as your internal CRM, or building external systems on its API, does not trigger AGPL contamination; AGPL obligations start when you modify Twenty's own source and offer it as a network service.**

Stack and footprint: the official deploy is **4 containers** — Twenty server (Node, port 3000, `/healthz`) + worker (`yarn worker:prod`; runs flows/AI tasks/notifications, migrations and cron disabled to avoid double-running) + PostgreSQL 16 + Redis 8 (`noeviction`). Official floor **2GB RAM**; the 2C4G tier in this series (Hetzner CAX21 class) is comfortable, ~1.2-1.5GB idle in total.

Version / tier map (2026, Twenty's pricing page + self-hosted licensing):

| Tier | Price | SSO | Key limits |
| --- | --- | --- | --- |
| **Self-hosted Free (AGPL)** | $0 | No | Admin/Member roles only; **SSO/audit logs/row-level permissions moved to paid licensing as of 2026-08** |
| Self-hosted Organization license | $19/seat/mo annual | SAML/OIDC + audit logs + row/field-level permissions | You still host; expired key stops the features, data stays |
| Twenty Cloud Pro | $9/seat/mo annual ($12 monthly) | No | Shared cloud, API rate limit 50/min |
| Twenty Cloud Organization | $39/seat/mo | SAML/OIDC + audit logs | Shared cloud |
| Enterprise | From $50k/yr | SSO + SCIM + IP allow-list + SLA + single-tenant isolation | Sales-led |

One-line verdict: **standard sales-CRM use (pipeline, automations, email sync, custom objects, REST API) is fully covered by the free self-hosted edition with no seat cap; if InfoSec demands SSO/audit/row-level permissions, buy the $19/seat/mo Organization license for your own instance (data still on your hardware) or go Cloud — rather than returning to HubSpot/Salesforce.**

## 3. 30-minute deploy: 2C4G VPS + Docker

### 3.1 Machine prep

Hetzner CAX21 (2C4G, ~$6/mo) or any 2C4G box from this series; working dir `/opt/twenty`. Start with 10GB disk (the attachments volume grows; move it to R2 later).

### 3.2 Install script (pinned version)

The official one-liner **only accepts a full release tag (e.g. `v2.70.0`) — aliases like `latest` or `v2` are rejected**:

```bash
VERSION=v2.70.0 bash <(curl -sL https://raw.githubusercontent.com/twentyhq/twenty/main/packages/twenty-docker/scripts/install.sh)
```

It pulls the matching `docker-compose.yml` + `.env.example` from the `twenty/v2.70.0` git tag into the current directory (releases older than v2.9.0 have no companion tag — you'd download them manually).

### 3.3 Edit `.env` (three of the pitfalls live on this page)

```bash
cd /opt/twenty
# 1) ENCRYPTION_KEY: openssl rand -base64 32
#    private-key grade — lose it and every OAuth token / TOTP / app variable in the DB is unrecoverable
# 2) PG_DATABASE_PASSWORD: openssl rand -hex 32
#    no @ / # % characters: the password is spliced into the DSN unencoded and special chars break the connection string
# 3) SERVER_URL=https://crm.example.com (must be non-empty, see pitfall 4)
# 4) TAG=v2.70.0
```

Note the empty-value semantics: variables that the compose file forwards **without a `:-` default (SERVER_URL, the STORAGE_S3_* set) reach the server as an empty string**, and the server treats empty as "configured" — `STORAGE_S3_NAME` empty in S3 mode breaks every upload. With `STORAGE_TYPE=local` just leave that one line and ignore the S3 block.

### 3.4 Boot + loopback reverse proxy

```bash
docker compose up -d
```

Four containers up: server (3000) probed by Kuma at `/healthz`. **Bind the port to loopback** in compose:

```yaml
ports:
  - "127.0.0.1:3000:3000"
```

Caddy edge (ACME auto-certificates, the series standard):

```
crm.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

First visit → create the workspace + admin account. Then **disable public signup** in the admin panel — workspaces are join-by-invitation, and an open instance is a public multi-tenant CRM (pitfall 1).

Email/calendar sync (optional): `AUTH_GOOGLE_*`, `MESSAGING_PROVIDER_GMAIL_ENABLED`, `CALENDAR_PROVIDER_GOOGLE_ENABLED`, and `EMAIL_*` (SMTP) are commented out by default. Two-way mailbox sync requires **registering your own GCP OAuth app (or Azure app registration)** and pasting the client id/secret — without it the feature silently does nothing, and a wrong setup fails silently too.

### 3.5 Resource footprint (2C4G, measured class)

Idle: server ~0.4-0.6G + worker ~0.3-0.5G + pg16 ~0.1-0.2G + redis ~0.05G ≈ **1.2-1.5G p95** — 4GB leaves the headroom upgrades need (the server runs db migrations at boot; the worker has them disabled to avoid double execution). When attachments grow, switch `STORAGE_TYPE` to R2/MinIO (all `STORAGE_S3_*` fields required) and keep only hot data local.

## 4. Monitoring + backup trio

**Three alerts**:

| Alert | Rule |
| --- | --- |
| Kuma HTTP | `https://crm.example.com/healthz` == 200, page on 2 consecutive failures |
| Disk | `/opt/twenty` + `db-data` / `server-local-data` volumes >80% critical |
| Healthchecks dead-man | backup job not pinging within 26h (a failed backup ≠ a dead app, so it gets its own dead-man) |

The worker exposes no health endpoint, so add a container-liveness probe for it in Kuma to cover "worker died but /healthz is still green" (pitfall 5).

**Nightly backup** (restic → R2, $0 egress):

```bash
docker exec twenty-postgres pg_dump -Fc -U postgres twenty > /opt/twenty-backup/twenty_$(date +%Y%m%d).dump   # in crontab escape % as \%
# attachments volume (when STORAGE_TYPE=local)
docker run --rm -v twenty_server-local-data:/data -v /opt/twenty-backup:/out alpine tar czf /out/attachments.tgz -C /data .
# the key page ships with the backup
restic backup /opt/twenty-backup /opt/twenty/.env
```

**Monthly restore drill** (clean box on 5433): `pg_restore` + restore `server-local-data` + `.env` (ENCRYPTION_KEY must match the original instance), log in → open any record → confirm attachments don't 404 and OAuth sync tokens still work.

**Key rotation (zero downtime)**: the official procedure keeps the old key in `FALLBACK_ENCRYPTION_KEY` while the new one goes into `ENCRYPTION_KEY`; the worker re-encrypts records in the background, then you retire the old key. ENCRYPTION_KEY is the most private-key-like thing in this instance — put an annual rotation in the runbook.

## 5. Five pitfalls

1. **Naked 3000 = a free public multi-tenant CRM**: without the loopback bind and a signup lock, anyone on the internet can create or join workspaces and read your customer list, deal values, and notes — the same accident class as Chatwoot's bare 3000, except what leaks is the most valuable data a CRM holds.
2. **Lost ENCRYPTION_KEY = every secret in the database is orphaned**: OAuth tokens, TOTP, and app variables are encrypted with it; the rows survive but none of them decrypt, and the instance is effectively dead. Same class as Cal.com's `SECRET_KEY_BASE` and Chatwoot's. `.env` ships with the restic backup + a second copy in your password manager.
3. **:latest + unbacked upgrades**: the install script explicitly rejects `latest`, and v2.x upgrades have carried breaking changes (e.g. SSO leaving the free self-hosted edition as of 2026-08 — you find out only after upgrading). Standard move: `pg_dump -Fc` before every upgrade + keep the previous image tag for 7 days.
4. **Empty string means configured**: `SERVER_URL` / `STORAGE_S3_*` have no compose defaults, so leaving them blank sends an empty value the server treats as set — an empty SERVER_URL breaks every OAuth callback and notification link; an empty `STORAGE_S3_NAME` breaks all uploads. A PG password containing `@`/`#`/`%` breaks the DSN outright.
5. **Missing worker = silent queue backlog**: flows, AI tasks, and notifications all run through the worker container; when it dies (OOM, image pull failure) the server's `/healthz` still returns 200, Kuma stays green, and every automation stalls — OpenProject's missing sidekiq, same class. Cover it with a container-liveness probe plus the dead-man.

## 6. Version note

Pin **v2.70.0** (latest stable, released 2026-12-07); the install script fetches the compose from the `twenty/v2.70.0` tag, so upgrades = change `VERSION=` + re-run + `pg_dump` first; keep the previous image for 7 days.

## 7. Boundary: when to stay on SaaS

- **>50 seats / InfoSec mandates SSO-SCIM / audit logs / 99.9 SLA / HIPAA** → the Twenty Organization self-hosted license ($19/seat/mo annual, data stays on your hardware) or Cloud Organization ($39/seat); single-tenant isolation + SCIM + IP allow-listing + custom SLA is Enterprise (from $50k/yr);
- **<3 people, you just need a pipeline** → HubSpot Free (2 seats) or Pipedrive Lite ($14/seat/mo annual) is cheaper than keeping a VPS;
- **Heavy marketing automation / dependence on the HubSpot Marketplace or Salesforce AppExchange ecosystem** → stay in the vendor's ecosystem; Twenty is "CRM + lightweight workflows", not an all-in-one suite;
- **The CRM must chain with [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (contracts), [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (meetings), or [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support)** → Twenty's REST API plugs into n8n for a fully internal, $0-licensed loop.

The CRM is the category where "customer relationships + revenue" data has sat on someone else's hardware the longest — and moving it home is the most direct win this series offers.

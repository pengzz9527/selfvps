---
title: "Confluence at $5-18/Seat/Mo and Your Data Locked Elsewhere? Self-Hosted Docmost on Your VPS for a $0-Marginal-Cost Team Knowledge Base"
date: 2026-12-08
slug: vps-docmost-selfhosted-confluence-notion-alternative
tags: ["VPS", "Docmost", "Confluence", "Notion", "Knowledge Base", "Self-hosting", "Cloud Cost Savings", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-docmost-selfhosted-confluence-notion-alternative/featured-en.png
description: "Docmost (AGPL-3.0 core + enterprise ee/ dirs, open-core) - one NestJS app + PostgreSQL + Redis - on a 2C4G VPS at $0 marginal cost, replacing Confluence Standard/Premium (~$5-11/seat/mo, 10 seats = $600-1320/yr) and Notion Business (~$18/seat/mo, 10 seats = $2160/yr); real-time co-editing with live cursors, spaces/groups, page history, comments, Draw.io/Excalidraw/Mermaid all on your own box; 30-min deploy: docker compose, 3 containers (app 1G / PG 300M / Redis 128M cgroup hard caps, Redis must run appendonly yes + maxmemory-policy noeviction, 3000 loopback + Caddy ACME edge); open-core boundary: SSO (SAML/OIDC/LDAP), 2FA, page-level permissions, API, Bases/templates/AI live in ee/ under an enterprise license, an expired key auto-reverts to OSS features with content intact, community MIT docmost-sso OIDC shim as a stopgap; 3 alerts (Kuma HTTP, /opt/docmost disk >80%, Healthchecks dead-man 26h) + nightly restic of DB+attachments volume -> R2 ($0 egress) + monthly 5433 restore drill; 5 pitfalls (license-scope misjudgment, bare 3000 leaks the whole wiki, DATABASE_URL password URL-escaping, misconfigured Redis silently loses collab state, backup missing the attachments volume = every image 404s); version note: pre-1.0 (v0.98.0) - pin the tag and keep the previous image 7d; boundary: need SSO-SCIM/audit/SLA -> Business key or Atlassian Cloud. RAM-before-cores."
---

# Confluence at $5-18/Seat/Mo and Your Data Locked Elsewhere? Self-Hosted Docmost on Your VPS for a $0-Marginal-Cost Team Knowledge Base

The standard way to run a team knowledge base — SOPs, meeting notes, architecture decisions, customer playbooks — is **Confluence / Notion**:

- **Confluence**: Standard is ~$5/seat/mo (annual, 10-seat minimum), Premium ~$11/seat/mo — a 10-person team pays $600-1320/yr, and smooth collaboration is gated to the vendor's account ecosystem;
- **Notion Business**: ~$18/seat/mo — a 10-person team pays $2160/yr; the free tier caps at 500 blocks/page and 2 co-editors, so it falls apart fast under real team use;
- **Data lives elsewhere**: your SOPs, architecture decisions, and customer workflows sit in someone else's database; your way out is a CSV/Markdown export, page by page.

But a knowledge-base engine is not heavy: **Docmost (AGPL-3.0 core with an open-core enterprise edition, ee/ dirs) is one NestJS/Node app + PostgreSQL + Redis**, measured idling around 285MB of RAM — fine on 1C2G, comfortable on 2C4G. Total marginal cost: **$0**, no seat cap, and **real-time co-editing with live cursors, spaces/groups, page history, comments, attachments, and Draw.io/Excalidraw/Mermaid diagrams** all live on your own box.

> Honesty first: Docmost is **open-core** — SSO (SAML/OIDC/LDAP), 2FA, page-level permissions, the REST API, Bases (table/kanban/calendar/timeline views), templates, AI, and Confluence/DOCX/PDF import are locked behind the paid Business edition. If your team logs in via Google/AD and you don't want to buy a key, this article includes a community OIDC stopgap; if those are hard requirements, price the Business key's minimum seat count before committing. This article targets the "**~10-person team + internal collaboration + content assets stay on the internal network + no SSO/SLA needed**" scenario.

## 1. The Cost Math: Do It Before You Build

Scenario: 10-person team, an internal knowledge base of 500-2000 pages (SOP/architecture/customer workflows), multiple people co-editing daily, with page history + comments + attachments.

| Option | Unit price (approx.) | 10-person team / yr | Real-time collab | Data |
|------|:---:|:---:|:---:|:---:|
| Notion Free | $0 | $0 | 2 users only, 500 blocks/page cap | at Notion |
| Confluence Standard | ~$5/seat/mo (annual) | **$600** | yes | at Atlassian |
| Confluence Premium | ~$11/seat/mo | **$1320** | yes | at Atlassian |
| Notion Business | ~$18/seat/mo | **$2160** | yes | at Notion |
| **Docmost OSS (your VPS)** | **$0** | **$0** | yes (unlimited seats) | **your own server** |

Bottom line: **you save $600-2160/yr, and 100% of your content assets (SOPs, customer workflows) stay in your own hands**. For a knowledge base, data sovereignty matters more than for most SaaS — the lock-in isn't just access, it's the export path.

## 2. Deployment: 30 Minutes, 3 Containers + a Caddy Edge

2C4G VPS (1C2G works — idle ~285MB; go 4G if attachments and concurrency are heavy). Directory `/opt/docmost`.

```bash
mkdir -p /opt/docmost && cd /opt/docmost
# Generate secrets: APP_SECRET >= 32 chars; DB password in hex so you skip URL-escaping in DATABASE_URL
openssl rand -hex 16 > app_secret.txt
openssl rand -hex 16 > db_pass.txt
chmod 600 app_secret.txt db_pass.txt
```

`docker-compose.yml` (pin the version — pre-1.0, don't trust :latest):

```yaml
services:
  docmost:
    image: docmost/docmost:0.98.0          # circa 2026-11, pinned
    restart: unless-stopped
    environment:
      APP_URL: "https://docs.example.com"
      APP_SECRET: ${APP_SECRET}
      DATABASE_URL: "postgresql://docmost:${DB_PASS}@db:5432/docmost"
      REDIS_URL: "redis://redis:6379"
    volumes:
      - storage:/app/data/storage
    mem_limit: 1g
    cpus: "1.5"
    ports:
      - "127.0.0.1:3000:3000"              # loopback only, public via Caddy

  db:
    image: postgres:18
    restart: unless-stopped
    environment:
      POSTGRES_DB: docmost
      POSTGRES_USER: docmost
      POSTGRES_PASSWORD: ${DB_PASS}
    volumes:
      - pgdata:/var/lib/postgresql/data
    mem_limit: 300m
    cpus: "0.8"

  redis:
    image: redis:8
    # two flags from the official compose - do not drop them:
    command: ["redis-server", "--appendonly", "yes", "--maxmemory-policy", "noeviction"]
    restart: unless-stopped
    volumes:
      - redis_data:/data
    mem_limit: 128m
    cpus: "0.3"

volumes:
  storage:
  pgdata:
  redis_data:
```

```bash
cat > .env <<EOF
APP_SECRET=$(cat app_secret.txt)
DB_PASS=$(cat db_pass.txt)
EOF
chmod 600 .env
docker compose up -d
```

Caddy as the ACME public edge (`/etc/caddy/Caddyfile`):

```
docs.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

All three containers stay on loopback; the public internet only sees 443. Measured total RAM: app ~285MB + PG ~200MB + Redis ~20MB ≈ **500-700MB** — on 2C4G you have headroom to co-locate other services.

## 3. SSO Boundary and the Alternative Paths

Where the open-core paywall sits (verified on v0.98.0):

| Capability | OSS (AGPL-3.0) | Business/Enterprise |
|------|:---:|:---:|
| Spaces/pages/real-time co-editing/history/comments/attachments/diagrams | yes | yes |
| Login (email + password) | yes | yes |
| SSO: SAML / OIDC / LDAP | no | yes |
| 2FA / page-level permissions / API keys / REST API | no | yes |
| Bases (table/kanban/calendar/timeline), templates | no | yes |
| AI / MCP, Confluence/DOCX/PDF import, full-text search inside attachments | no | yes |
| Audit logs, SIEM, SCIM, read confirmations | no | Enterprise |

Three paths:

1. **No SSO**: a small internal team is fine with the built-in email+password login — don't pay for what you don't use;
2. **Community OIDC stopgap**: the MIT-licensed [docmost-sso](https://github.com/postmaxin/docmost-sso) shim — a small independent service that talks to Docmost only through PostgreSQL and the `authToken` cookie, bridging your existing OIDC identity provider (tested with Google Workspace and Authentik) so users land without a Docmost password; it's a third-party shim, so read the source before running it in production;
3. **Buy the Business key**: if you need SAML/LDAP/audit/SLA, go through the front door; when a key expires the workspace **auto-reverts to the OSS feature set with accounts and content intact** (per the official docs), so you can trial first and decide later.

## 4. Backup & Restore: DB + Attachments Volume, Together

Docmost data is two pieces: **PostgreSQL (pages/spaces/users/comments) + the `storage` volume (attachment files)**. Backing up the DB without attachments = every image 404s after a restore.

```bash
# Nightly backup: pg_dump + storage volume -> restic -> R2 ($0 egress)
cat > /opt/docmost/backup.sh <<'EOF'
#!/usr/bin/env bash
set -euo pipefail
cd /opt/docmost
docker compose exec -T db pg_dump -Fc docmost > /tmp/docmost.dump
docker run --rm -v docmost_storage:/data -v /tmp/backups:/backups \
  -e REPOSITORY=r2:bucket -e RESTIC_PASSWORD="$RESTIC_PW" \
  restic/restic:0.18 restic backup /data /tmp/backups/docmost.dump
EOF
chmod +x /opt/docmost/backup.sh
# cron: 0 2 * * *; if attachments grow heavy, point the app at S3-compatible storage (Minio/R2) so backups follow automatically
```

Monthly restore drill (1st of the month): spin up a throwaway PG on 5433 + a temp Docmost container, `restic restore` + `pg_restore` + mount the restored storage volume, open a page, and verify its images/attachments render.

> The official backup guide **stops the app container and keeps PostgreSQL running** while copying attachments, so you don't grab half-written files. Redis doesn't need backing up (it only holds queues/caches/real-time sync state, not content) — just confirm its AOF is on before a restore.

## 5. Alerts: Three Lines

1. **Uptime Kuma**: HTTP check on `https://docs.example.com/`, critical (2 consecutive fails in 5 min);
2. **Disk**: `/opt/docmost`'s PG volume + storage volume combined >80% (attachments only grow — this one fires first);
3. **Healthchecks dead-man**: backup pipeline pings every 24h, alert only if the ping is >26h late (2h grace).

## 6. Five Pitfalls

1. **License-scope misjudgment**: "internal free use of the enterprise features" is not a thing — SSO/2FA/API/Bases live in `apps/server/src/ee`, `apps/client/src/ee`, and `packages/ee` under the Docmost Enterprise license and need a seat-matched key. The AGPL core is unlimited for internal use; but if you run Docmost as a **commercial service for others**, both the AGPL network clause and the enterprise-feature line need a legal pass.
2. **Bare 3000 port**: exposing the wiki publicly = leaking the whole library (Confluence public-exposure data breaches are not hypothetical). `127.0.0.1:3000` + Caddy is the floor; "share a single page publicly" uses the built-in public sharing, not an open port.
3. **PASSWORD escaping in DATABASE_URL**: a DB password containing `@`/`:`/`/` breaks parsing or connects to the wrong database. Generate hex passwords with `openssl rand -hex` once and never think about it; `.env` mode 600, APP_SECRET at least 32 chars (the app refuses to boot with the placeholder).
4. **Misconfigured Redis silently loses collab state and jobs**: keep the official `redis-server --appendonly yes --maxmemory-policy noeviction` flags verbatim; switch to the defaults (AOF off, allkeys-lru) and restarts drop queued jobs while memory pressure evicts real-time sync keys — edits break with no error log anywhere.
5. **Backup missing the attachments volume**: only `pg_dump` without `/app/data/storage` (or the S3 bucket it points at), and after a restore every image/attachment in every page is a 404 — including references inside page history. restic both the dump and the volume together, or store attachments on R2/Minio directly ($0 egress).

One more: **pre-1.0, so pin the tag** (0.98.0) and keep the previous image for 7 days before `docker compose pull` — 0.x upgrades carry no smooth-migration guarantee.

## 7. Boundary: When You Should Not Self-Host

- Team **>30 people**, SAML/LDAP unified login, audit logs, SLA required → take the Business key (self-hosted + paid key) or go back to Atlassian Cloud; don't fight the open-core paywall;
- Pure content collaboration, **no code, no internal systems**, small team (≤5) → Notion Free or BookStack (MIT, free LDAP/SAML/OIDC) is the lower-maintenance path;
- Heavy migration from Confluence (thousands of pages) → the Confluence importer is in Business; the OSS edition has none — export Markdown and paste, or buy the key for the importer;
- RAM planning: **RAM before cores** — large attachment uploads plus heavy multi-user co-editing push the app container's memory; 2C4G is the comfort zone, 1C2G is the floor.

## TL;DR

Docmost compresses "team knowledge base" to its minimum runnable form: **one Node container + PG + Redis**, buying out Confluence/Notion seat bills ($600-2160/yr for 10 people) at $0 marginal cost, and putting **data sovereignty over your SOPs and customer workflows** back on your own hardware. The trade is knowing the new boundary: SSO/2FA/API/Bases are the paid line, the attachments volume and DB back up together, and pre-1.0 means pinned versions. Three containers, three alerts, one nightly restic→R2 job — a weekend afternoon.

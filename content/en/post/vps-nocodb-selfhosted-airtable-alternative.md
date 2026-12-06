---
title: "Airtable at $16-24/user/mo? Self-Host NocoDB: $0 Airtable/Notion Database on a 1C2G VPS"
date: 2026-12-06
slug: vps-nocodb-selfhosted-airtable-alternative
tags: ["VPS", "NocoDB", "Airtable", "Spreadsheet", "Self-hosting", "Cloud Cost Savings", "API", "DevOps"]
draft: false
image: /images/posts/vps-nocodb-selfhosted-airtable-alternative/featured-en.png
description: "NocoDB (single Node.js container, SQLite single-file ~200MB idle / 512MB-1GB active; or Postgres-backed) on a 1C2G VPS at $0 marginal cost replaces Airtable ($16-24/user/mo, 10 users = $160-240/mo) and Notion Business ($20-24/user/mo), putting spreadsheets + auto REST API + Webhooks on your own server; a 10-person team saves $1900-2900/yr. 15-min deploy: single-container SQLite (--memory=900m/--cpus=1.5 hard caps, 8080 loopback-only + Caddy ACME public edge) or Postgres compose; close signup + 2FA; every Base auto-generates a REST API + row-level Webhooks wiring n8n/Gitea; one-click CSV/Excel/Airtable/Notion import; 3 alerts (Kuma /, data dir >80%, Healthchecks dead-man on backup) + nightly restic -> R2 ($0 egress, whole data volume incl. uploads); 5 pitfalls (bare 8080 leaks all data + API keys, SQLite single-writer, v0.301+ Fair Code license is not OSI, import type drift, attachments live outside the DB); boundary: >50 heavy users / SLA / SSO-SCIM -> managed or Apache-licensed Teable."
---

# Airtable at $16-24/user/mo? Self-Host NocoDB: $0 Airtable/Notion Database on a 1C2G VPS

Once a team scales you hit a very practical pain: **a separate Airtable / SaaS database per project** — scheduling, CRM, content calendar, tickets, KPI boards scattered everywhere. Airtable bills per seat: Pro $16-24/user/mo, Team $20-45/user/mo (10 people = **$160-450/mo**), and the low tiers cap your records. Notion Business is $20-24/user/mo. Worse, **the data all lives on someone else's servers**: exporting is a request, deleting is a form, retention is their call.

Spreadsheets are one of the best self-hosting-ROI scenarios: **one Node.js container + one SQLite file (or a Postgres instance), ~200MB idle, 512MB-1GB active, runs on 1C2G, $0 marginal cost**. NocoDB turns CSV/Excel/Airtable/Notion into a spreadsheet in one click, auto-generates a REST API + row-level Webhooks per Base, and is plenty for a personal 5-30 tables or a small team of 1-10 people.

## 1. The Cost Math: Do It Before You Build

Scenario: small team / solo developer, 1-10 users, several spreadsheets (schedule / CRM / content / tickets / KPIs), data never leaves your server.

| Option | Unit price (approx.) | 10 users/mo | Notes |
|------|:---:|:---:|------|
| Airtable Pro | $16-24/user/mo | $160-240 | record caps on low tiers |
| Airtable Team | $20-45/user/mo | $200-450 | higher caps, collab |
| Notion Business | $20-24/user/mo | $200-240 | pages + DB, per-seat |
| **Self-hosted NocoDB (existing VPS)** | **$0** | **$0** | 1 container, ~200MB idle |
| **Self-hosted (dedicated 2C4G, Hetzner tier)** | $5-9/mo | **$5-9** | Postgres-backed, replaces all above |

**Saves $1900-2900/yr for a 10-person team** (vs Airtable Pro), and the records / links / attachments are entirely yours (export, delete, retention — your call). Caveat: a managed SaaS DB's real value is **zero ops + higher record caps + cross-device sync** — if "the DB is down for 30 minutes so nobody schedules" is not fatal for you, self-hosting is the rational choice.

## 2. What NocoDB Is: One Container Runs the Whole Spreadsheet + API Stack

**NocoDB** is an open-source "Airtable / Notion database" replacement. License note: **v0.301+ (Jan 2026) moved to the Fair Code / Sustainable Use License (not OSI open source); v0.300 and earlier were AGPL-3.0** (see pitfall 3).

- **Tiny stack**: a single Node.js container. SQLite single-file mode is **~200MB idle, 512MB-1GB active**; Postgres-backed adds ~100MB. 1C2G single container is fine; 2C4G is comfortable for a concurrent team.
- **Data model**: Base (≈ a DB) → Table (≈ a sheet, many rows/fields, types: text / number / date / multi-select / link / file, etc.) → Row / Field.
- **View buffet**: the same data cut into Grid / Kanban / Gallery / Form / Calendar / Gantt views.
- **Auto REST API**: every Base auto-generates a CRUD API — `curl` it or wire n8n / Gitea / your services with no hand-written CRUD.
- **Webhooks**: fire on row create / update to drive downstream automation.
- **Permissions**: workspace / user / group + RLS (row-level) + field-level; 2FA supported.
- **Import**: one-click from CSV / Excel / Airtable / Notion.

In one line: **spreadsheets + auto API + Webhooks, a 1C2G container at $0 replacing $160-240/mo of Airtable Pro**.

## 3. Deploy: Single-Container SQLite (1C2G) or Postgres-Backed (2C4G)

### 3.1 Single Container + SQLite (simplest, $0 marginal, 1C2G)

```bash
# 0) Directory and secret
mkdir -p /opt/nocodb
export NC_AUTH_JWT_SECRET=*** rand -base64 32)   # write to /opt/nocodb/.env
# Without NC_DB it defaults to SQLite; data (db + uploads) all live in /usr/app/data
```

```bash
docker run -d --name nocodb \
  --restart unless-stopped \
  -e NC_AUTH_JWT_SECRET="$NC_AUTH_JWT_SECRET" \
  -e NC_PUBLIC_URL="https://db.example.com" \
  -e NC_DISABLE_TELE="true" \
  -e NC_DISABLE_ERR_REPORTS="true" \
  -p 127.0.0.1:8080:8080 \
  -v /opt/nocodb/data:/usr/app/data \
  --memory=900m --cpus=1.5 \
  nocodb/nocodb          # pin an explicit tag in prod, e.g. 0.301.5
```

```bash
# First boot: open 127.0.0.1:8080 (via Tailscale / SSH tunnel):
# create the super admin + close signup; 8080 never goes public
```

### 3.2 Postgres-Backed (concurrent team / big tables, 2C4G)

`/opt/nocodb/docker-compose.yml` (8080 loopback-only, cgroup hard caps to avoid OOM-killing neighbors):

```yaml
services:
  pg:
    image: postgres:16
    restart: unless-stopped
    environment:
      POSTGRES_DB: nocodb
      POSTGRES_USER: nocodb
      POSTGRES_PASSWORD: ${NC_PG_PASSWORD}
    volumes: ["/opt/nocodb/pg:/var/lib/postgresql/data"]
    deploy: {resources: {limits: {memory: 300M, cpus: "0.8"}}}

  nocodb:
    image: nocodb/nocodb            # pin an explicit tag in prod
    restart: unless-stopped
    depends_on: [pg]
    environment:
      NC_DB: "pg://pg:5432?u=nocodb&p=${NC_PG_PASSWORD}&d=nocodb"
      NC_AUTH_JWT_SECRET: ${NC_AUTH_JWT_SECRET}
      NC_PUBLIC_URL: "https://db.example.com"
      NC_DISABLE_TELE: "true"
      NC_DISABLE_ERR_REPORTS: "true"
    ports: ["127.0.0.1:8080:8080"]
    volumes: ["/opt/nocodb/data:/usr/app/data"]   # app data + uploads
    deploy: {resources: {limits: {memory: 1G, cpus: "1.5"}}}
```

```bash
cd /opt/nocodb && docker compose up -d
```

Public edge via Caddy (ACME auto-signs certs; Caddy forwards `X-Forwarded-Proto`/`Host`, which NocoDB uses to build correct https callback URLs — so `NC_PUBLIC_URL` must be the public https address):

```
# /etc/caddy/Caddyfile
db.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8080
}
```

For a small team, add one more layer: Caddy Basic Auth on the root path, or admin access only via Tailscale / SSH tunnel — 8080 never runs bare.

## 4. Wiring Downstream: Auto REST API + Webhooks + Import

- **REST API**: every Base auto-generates one. Read a row: `GET /api/v1/db/data/nq/table/<TABLE_ID>` (with token / Basic Auth) — `curl` it, wire n8n / Gitea / your services, no hand-written CRUD.
- **Webhooks**: configure "row added / updated" triggers per Base / column, pushing to n8n, Gitea, your services (schedule status change → auto-create an issue).
- **Import**: one-click from CSV / Excel / Airtable / Notion into a Table (spot-check after import, see pitfall 4).
- **Permissions**: workspace / user / group + RLS ("each member sees only their row") + field-level hiding; 2FA for everyone.

## 5. Monitoring & Alerts (3 Is Enough)

1. **Kuma HTTP probe**: `https://db.example.com/` (loopback `http://127.0.0.1:8080`), down 2 min = critical.
2. **Disk watermark** (cron every 10 min on `/opt/nocodb/data`, covers DB + uploads):

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/nocodb/data | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/5/ping" \
  --data "status=down&message=nocodb data dir ${USE}% > 80% (DB or uploads bloat, see pitfall 5)"
```

3. **Healthchecks dead-man's switch**: ping once after each successful nightly backup, `grace` 26h.

**Backups** (restic → Cloudflare R2, $0 egress):
- SQLite mode: restic the entire `/opt/nocodb/data` volume (main DB + `uploads/` attachments — **don't back up only the db file**).
- Postgres mode: `pg_dump nocodb` + restic `uploads/`.
Keep 7 generations; monthly restore drill on a scratch instance (changed port / fresh volume). **Attachments live outside the DB** (pitfall 5) — back up the whole volume.

## 6. 5 Pitfalls

1. **Bare 8080 = full data + API-key leak**: NocoDB binds `0.0.0.0:8080` by default; expose it publicly with signup open and anyone can register, read every table, and grab API keys (same line as NATS 8222 / Authentik 9000). Fix: loopback-only + Caddy/Tailscale edge + close signup + 2FA.
2. **Wrong SQLite vs Postgres backend**: the single container defaults to SQLite, which is **single-writer** — fine for <5 concurrent / small tables; a concurrent team, big tables, or frequent imports will lock and slow down → use `NC_DB=pg://`. Migrating off SQLite later follows the community migration guide; restic-backup first.
3. **License changed (v0.301+, Jan 2026: Fair Code / Sustainable Use License, not OSI open source)**: internal use at any company size is **free**; offering NocoDB as a hosted / multi-tenant service to third parties needs a **commercial license**. Want hard open source → pin `0.300` or earlier (AGPL-3.0), but don't expect it to stay open-source-licensed long-term.
4. **Import type drift**: after importing from CSV / Airtable / Notion, some date / number fields become **strings**, and "link / multi-select" fields don't always map. Fix: spot-check field types and values after import, before building views / APIs.
5. **Attachments live outside the DB + single-node SPOF**: `uploads/` is a separate directory; backing up only SQLite / Postgres loses attachments; and the single container has no built-in HA. Fix: restic the whole `/opt/nocodb/data` volume to R2; for HA add a second node + Postgres primary/replica (see boundary).

## 7. Boundary: When to Go Managed / Switch License

- **>50 heavy users, 99.9% SLA / multi-region / SSO·SCIM / compliance audit** → back to Airtable Team/Enterprise (the SaaS you just escaped is now justified), or NocoDB Cloud; want to stay self-hosted but with a **more permissive Apache license** → switch to **Teable**.
- **Deep multi-tenant / offering data services to the public** → the Fair Code license requires a commercial license; evaluate before committing; or just go managed.
- Reverse boundary: personal 5-30 tables, 1-5 people → **1C2G single-container SQLite is the ceiling**, no need for Postgres; to add capacity **add memory first** (the bottleneck is NocoDB app + Postgres I/O, not cores).

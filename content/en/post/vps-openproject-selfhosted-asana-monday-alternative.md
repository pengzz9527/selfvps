---
title: "Asana/Monday Bill $10-39/Seat and Gantt + Time-Tracking Cost an Upgrade? OpenProject on Your VPS for $0-Marginal-Cost Self-Hosted Project Management"
date: 2026-12-09
slug: vps-openproject-selfhosted-asana-monday-alternative
tags: ["VPS", "OpenProject", "Asana", "Monday", "Project Management", "Self-hosting", "Cloud Cost Savings", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-openproject-selfhosted-asana-monday-alternative/featured-en.png
description: "OpenProject (AGPL open source: work packages + kanban + Gantt + time tracking + budget) on a 2C4G VPS at $0 marginal cost, replacing Asana/Monday/Smartsheet (~$10-39/seat/mo, 10 seats = $1200-4800/yr, with Gantt/time-tracking mostly behind paid tiers): docker compose, 4 containers (Rails app + sidekiq worker + PG 16 + Redis 7 cgroup hard caps, 3000 loopback + Caddy ACME edge); 3 alerts (Kuma HTTP, db/files volume >80%, Healthchecks dead-man 26h) + nightly pg_dump -Fc with the .env secret key into restic->R2 ($0 egress) + monthly 5433 restore drill; 5 pitfalls (open public registration turns it into a free multi-tenant SaaS, missing sidekiq/Redis silently queues jobs, lost secret key orphans sessions, untagged :latest breaks the Rails migration mid-flight, unbounded attachments volume growth); boundary: >50 seats / SSO-SCIM / SLA -> SaaS. RAM-before-cores; dark gradient covers zh/en."
---

# Asana/Monday Bill $10-39/Seat and Gantt + Time-Tracking Cost an Upgrade? OpenProject on Your VPS for $0-Marginal-Cost Self-Hosted Project Management

The standard way to run team project management is **Asana / Monday / Smartsheet** — do the math first:

- **Per-seat billing**: Asana Basic is roughly $10-11/seat/mo (annual), Monday Standard roughly $9-10 with Premium at $12-19, Smartsheet Core about $19-25 — a 10-person team is $1200-4800/yr, and every new head is a new bill;
- **Key features are paywalled**: Gantt (Timeline), time tracking, automations, and reporting sit in paid tiers on most tools — Asana's Timeline/time-tracking wants Premium, Monday's time tracking wants the higher tier. A 10-person team wanting the full feature set actually lands in the $1500-4800/yr band;
- **Data lives elsewhere**: work packages, dependencies, time entries, budgets, and attachments sit in the vendor's database; your way out is a CSV/JSON export, and wiring the SaaS into your own Slack/n8n means one more integration layer.

But a project-management engine is not heavy: **OpenProject (AGPL open source since 2012) is one Rails app + PostgreSQL + Redis + a background worker**, idling around 0.8-1.4GB on a 2C4G VPS. Work packages, kanban, Gantt, Scrum, time tracking, cost/budget, and OKRs are all in the core — **the full feature set for $0 marginal cost**, with every record on your own box.

> Honesty first: OpenProject's advantage is **"everything free + data sovereignty"**, not zero ops — the ops are yours. If you're under 5 people and the work is simple to-dos, the Asana/Monday free tiers or Todoist are enough — don't build this. This article targets the "**10-50 person team + full Gantt/time-tracking/budget + project data stays on the internal network**" scenario.

## 1. The Cost Math: Do It Before You Build

Scenario: a 15-person product/engineering team running iterations (kanban + Gantt + time tracking), 200-400 work packages flowing per month, needing cross-project reporting and cost tracking.

| Option | Price (approx., annual) | 15 people / yr | Gantt/time-tracking | Data |
|------|:---:|:---:|:---:|:---:|
| Asana Basic | ~$10-11/seat/mo | **$1800-1980** | needs Premium | at Asana |
| Asana Premium (full) | ~$24-25/seat/mo | **$4300-4500** | included | at Asana |
| Monday Standard | ~$9-10/seat/mo | **$1620-1800** | time-tracking needs higher tier | at Monday |
| Monday Premium (full) | ~$12-19/seat/mo | **$2160-3420** | included | at Monday |
| Smartsheet Core | ~$19-25/seat/mo | **$3420-4500** | included | at Smartsheet |
| **Self-hosted OpenProject (on your existing VPS)** | **$0 marginal** | **$0** | **all included** | **on your server** |

Conclusion: **you save $1800-4500/yr and the seat cap disappears forever** (every new head on SaaS is a new bill; on OpenProject a new head is a new free account). Prices are taken from the 2026 annual-billing lists — recheck before you commit.

## 2. Resource Budget: the 2C4G Sweet Spot

| Component | Image | cgroup hard cap | idle RAM (order of) |
|------|:---:|:---:|:---:|
| App (Rails) | `openproject/openproject:<tag>` | 1200m / 1.5cpu | ~400-700MB |
| Sidekiq worker (background jobs) | same image | 500m / 1.0cpu | ~200-400MB |
| PostgreSQL 16 | `postgres:16` | 300m / 0.8cpu | ~100-250MB |
| Redis 7 (cache + queues) | `redis:7` | 128m / 0.5cpu | ~10-30MB |
| Total | — | **~2.1G** | **~0.8-1.4GB** |

- **2C4G is comfortable** for 10-20 concurrent users; 1C2G works but cross-project reports and bulk PDF/CSV exports will push into swap — **add RAM before you add cores**;
- If it co-locates with n8n or a docs suite, plan the box at 4C8G;
- Version note: OpenProject moves fast through major versions (13/14/15…), so **pin an explicit tag before deploying and read that version's changelog + `.env.example`** — environment variable names (database, Redis, secret key, the disable-registration switch) drift between releases; the pinned version's docs are the source of truth. Never run bare `:latest`.

## 3. 30-Minute Deploy: docker compose + Caddy

### 3.1 Secrets and environment

```bash
mkdir -p /opt/openproject && cd /opt/openproject
openssl rand -base64 32   # -> OPENPROJECT_SECRET_KEY (signs sessions / encrypts fields; treat like a private key)
openssl rand -base64 16   # -> POSTGRES_PASSWORD
```

```bash
# /opt/openproject/.env
OPENPROJECT_DATABASE_ADAPTER=postgresql
OPENPROJECT_DATABASE_HOST=database
OPENPROJECT_DATABASE_NAME=openproject
OPENPROJECT_DATABASE_USER=openproject
OPENPROJECT_DATABASE_PASSWORD=***
OPENPROJECT_HOST_NAME=https://pm.example.com
OPENPROJECT_SECRET_KEY=<first random string above>
OPENPROJECT_DISABLE_REGISTRATION=true    # name varies by release; trust your pinned .env.example
OPENPROJECT_USE_REDIS=true
```

### 3.2 Compose (four containers, all ports loopback)

```yaml
# /opt/openproject/docker-compose.yml
services:
  database:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_USER: ${OPENPROJECT_DATABASE_USER}
      POSTGRES_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      POSTGRES_DB: ${OPENPROJECT_DATABASE_NAME}
    volumes: [db:/var/lib/postgresql/data]
    deploy:
      resources:
        limits: { memory: 300m, cpus: "0.8" }

  redis:
    image: redis:7
    restart: always
    command: ["redis-server", "--maxmemory", "96mb", "--maxmemory-policy", "noeviction"]
    deploy:
      resources:
        limits: { memory: 128m, cpus: "0.5" }

  openproject:
    image: openproject/openproject:14   # pin the tag; the official all-in-one docker-openproject embeds PG — split PG out here for clean backups
    restart: always
    depends_on: [database, redis]
    ports: ["127.0.0.1:3000:3000"]
    environment:
      OPENPROJECT_DATABASE_ADAPTER: ${OPENPROJECT_DATABASE_ADAPTER}
      OPENPROJECT_DATABASE_HOST: ${OPENPROJECT_DATABASE_HOST}
      OPENPROJECT_DATABASE_NAME: ${OPENPROJECT_DATABASE_NAME}
      OPENPROJECT_DATABASE_USER: ${OPENPROJECT_DATABASE_USER}
      OPENPROJECT_DATABASE_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      OPENPROJECT_HOST_NAME: ${OPENPROJECT_HOST_NAME}
      OPENPROJECT_SECRET_KEY: ${OPENPROJECT_SECRET_KEY}
      OPENPROJECT_DISABLE_REGISTRATION: "true"
      OPENPROJECT_USE_REDIS: "true"
    volumes: [files:/opt/openproject/files]
    deploy:
      resources:
        limits: { memory: 1200m, cpus: "1.5" }

  sidekiq:
    image: openproject/openproject:14   # same tag as the app; worker handles notifications/reminders/report exports
    restart: always
    depends_on: [database, redis, openproject]
    command: ["bundle", "exec", "sidekiq"]   # worker entrypoint varies by release; check your pinned docs
    environment:
      OPENPROJECT_DATABASE_HOST: ${OPENPROJECT_DATABASE_HOST}
      OPENPROJECT_DATABASE_NAME: ${OPENPROJECT_DATABASE_NAME}
      OPENPROJECT_DATABASE_USER: ${OPENPROJECT_DATABASE_USER}
      OPENPROJECT_DATABASE_PASSWORD: ${OPENPROJECT_DATABASE_PASSWORD}
      OPENPROJECT_SECRET_KEY: ${OPENPROJECT_SECRET_KEY}
      OPENPROJECT_USE_REDIS: "true"
    volumes: [files:/opt/openproject/files]
    deploy:
      resources:
        limits: { memory: 500m, cpus: "1.0" }

volumes:
  db:
  files:
```

> Attachments and generated reports land in the `files` volume — **your backup must include it** (see pitfall 5). The optional Elasticsearch container in the official compose is only for large-scale full-text search; leave it off by default.

### 3.3 Caddy edge + boot

```
# /etc/caddy/Caddyfile
pm.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd /opt/openproject
cp .env .env.bak   # local backup (also goes into restic later)
docker compose up -d
docker compose logs -f openproject   # Rails boot complete (first run includes the DB schema migration) = ready
```

Open `https://pm.example.com` in a browser:

1. **First-run wizard**: language/timezone/instance name → create the first admin account;
2. confirm in the admin panel that **public registration is off** (consistent with `OPENPROJECT_DISABLE_REGISTRATION` — belt and suspenders);
3. outbound SMTP (your own Stalwart, or Postmark/Resend) or task-notification mail won't fly — **first thing after deploy: create a test project, assign a task, verify the whole loop**;
4. SSO, pick one: newer releases have built-in LDAP/SAML, or wire Authentik OIDC (the same integration path as the SSO-gateway article);
5. create project templates (Scrum board / Gantt + time tracking / budget tracking), so future projects clone from templates.

## 4. Monitoring & Alerts (3)

1. **Kuma liveness**: `https://pm.example.com/`, expect 200/302, down 1 minute = critical (a team tool — a full day down is half a day of the whole org standing still);
2. **Disk**: `/opt/openproject` (db volume + files volume) >80% = critical — attachments only grow, and a full disk kills writes and exports together;
3. **Healthchecks dead-man's switch**: pinged after the nightly backup succeeds, `grace` 26h.

## 5. Backup: pg_dump + .env secret key + files volume into restic→R2

**Nothing here is regenerable; what is irreplaceable is three things: Postgres (work packages/time/budgets) + the `.env` secret key + the files volume attachments. Back up all three together.**

```bash
# nightly 03:00 (cron), ping Healthchecks on success
cd /opt/openproject
mkdir -p backups
docker compose exec -T database pg_dump -Fc openproject > backups/openproject-$(date +%F).dump
/usr/local/bin/restic -r r2:bucket/openproject backup /opt/openproject   # covers .env (secret key) + files volume
```

- Retention: restic keeps 7 daily + 4 weekly generations; a 15-person team's yearly DB delta is usually <1GB, and the files volume depends on attachment habits (screenshot/doc-heavy teams: 5-20GB/yr). R2 egress is **$0**;
- **Monthly restore drill**: scratch `postgres:16` container, `pg_restore` to 5433, spot-check one time-tracking entry, and confirm the backed-up `OPENPROJECT_SECRET_KEY` matches the data in the DB — restoring the dump without the key orphans every session and encrypted field (see pitfall 3).

## 6. 5 Pitfalls

1. **Open public registration = free multi-tenant SaaS**: OpenProject is multi-tenant by nature; with 443 public and signup open, anyone can open an account, create projects on your box, and your SMTP becomes a spam relay. Fix: `OPENPROJECT_DISABLE_REGISTRATION=true` + admin-panel registration off + team access via Authentik OIDC/LDAP or a Tailscale allowlist.
2. **Missing sidekiq or Redis = jobs silently queue**: notifications, due-date reminders, report PDF/CSV exports, and bulk operations are all background jobs; a missing worker doesn't crash anything, it just **gets slower the more you use it** — exports take minutes, notifications are hours late, and every Kuma probe is green. Fix: keep all four containers in place, cron-check the sidekiq queue length, alert on a threshold.
3. **Lost `OPENPROJECT_SECRET_KEY` = dead sessions and unreadable encrypted fields**: the key signs sessions and encrypts fields (same nature as Cal.com's `CALENDSO_ENCRYPTION_KEY`). Fix: keep `.env` restic-encrypted next to the pg_dump; the restore drill must include the "boot the DB with the key" step.
4. **Untagged `:latest` upgrades = Rails migration stuck mid-flight**: OpenProject runs its DB schema migration at app boot; one version drift can wedge the migration in a boot loop, and **a half-finished migration does not roll back**. Fix: pin tags; `pg_dump` before every upgrade; read the changelog for breaking changes; keep the previous image for 7 days.
5. **Attachments + generated reports grow the files volume without bound**: uploads and PDF/CSV exports all land in the files volume, monotonically increasing → disk fills → writes, exports, and even the app itself fail. Fix: df alert >80% + restic backup includes the files volume + a retention policy that purges old generated reports.

## 7. Boundary: When to Go Back to Asana/Monday / Managed Cloud

- **>50 active seats, SSO-SCIM / 99.9 SLA / audit compliance** → Asana/Monday SaaS or a managed instance; this article is single-node;
- **Co-locating with n8n + the full docs suite on 1C2G** → go 4C8G; don't squeeze (the Rails app + sidekiq + PG are the RAM hogs — RAM before cores);
- **Solo or <5 people with simple tasks** → Todoist or Trello's free tier is enough; the self-hosting case is "full features free + data stays internal + your own automations" — miss two of the three and it's not worth it;
- **Need finance/inventory/supply-chain (ERP-grade)** → Odoo / ERPNext; OpenProject is PMO/agile, not an ERP;
- Reverse sweet spot: **10-50 person team, full Gantt/time-tracking/budget, project data must stay on the internal network** → 2C4G + this architecture, saving $1800-4500/yr, no seat cap.

---
title: "Calendly Bills $12-20/Seat/Mo and You Pay Again for Zapier? Cal.com (Cal.diy) on Your VPS for $0-Marginal-Cost Self-Hosted Scheduling"
date: 2026-12-07
slug: vps-calcom-selfhosted-calendly-alternative
tags: ["VPS", "Cal.com", "Cal.diy", "Calendly", "Scheduling", "Self-hosting", "Cloud Cost Savings", "Docker", "PostgreSQL"]
draft: false
image: /images/posts/vps-calcom-selfhosted-calendly-alternative/featured-en.png
description: "Cal.com (the 2026 OSS tree rebranded to Cal.diy, MIT) - a Next.js + PostgreSQL + Redis scheduling engine - on a 2C4G VPS at $0 marginal cost, replacing Calendly Professional/Team (~$12-20/seat/mo, 10 seats = $1440-2400/yr): docker compose, 3 containers (web 1.2G / PG 300M / Redis 128M cgroup hard caps, 3000 loopback + Caddy ACME edge); Google/M365 OAuth + CalDAV + iCal + per-event webhooks wired to n8n in place of Zapier; CALENDSO_ENCRYPTION_KEY binds the calendar-connection tokens, losing it orphans every connected calendar, so the .env goes to restic->R2 with the dumps; 3 alerts (Kuma HTTP, db volume >80%, Healthchecks dead-man 26h) + nightly pg_dump -Fc + weekly restic + monthly 5433 restore drill; 5 pitfalls (open public signup turns it into a free multi-tenant SaaS, lost encryption key, NEXT_PUBLIC_WEBAPP_URL baked at build time, older tutorials omit Redis so jobs silently pile up, untagged :latest breaks Prisma migrations on upgrade); boundary: >50 seats / SSO-SCIM / SLA / HIPAA -> managed cloud."
---

# Calendly Bills $12-20/Seat/Mo and You Pay Again for Zapier? Cal.com (Cal.diy) on Your VPS for $0-Marginal-Cost Self-Hosted Scheduling

The standard way to give outsiders a "book a meeting with us" page is **Calendly**:

- **Per-seat billing**: Professional is roughly $12-15/seat/mo (annual), Team roughly $16-20/seat/mo — 10 people means $1440-2400/yr, and that's seats only; automation costs extra;
- **Automation is a second bill**: moving data between Calendly and Slack/CRM/email mostly needs Zapier (~$23/mo and up);
- **Data lives elsewhere**: customer names, emails, and meeting records sit in Calendly's database; your way out is a CSV export.

But a scheduling engine is not heavy: **Cal.com (the 2026 OSS tree rebranded as Cal.diy, MIT-licensed) is one Next.js app + PostgreSQL + Redis**, idling under 1GB of RAM on a 2C4G VPS. Total marginal cost: **$0**, no seat cap, and every customer record lands on your own box.

> Honesty first: Cal.com's selling point is the **team seat bill**, not missing features. If you're a solo who books 20 meetings a year, a shared Google/M365 calendar is enough — don't build this. This article targets the "**~10-person team + webhook automation + customer data stays on the internal network**" scenario.

## 1. The Cost Math: Do It Before You Build

Scenario: 10-person team doing external sales/consulting/support bookings, 200-500 meetings/month, with calendar sync (Google Workspace or M365) and post-meeting Slack/CRM notifications.

| Option | Unit price (approx.) | 10-person team / yr | Automation | Data |
|------|:---:|:---:|:---:|:---:|
| Calendly Free | $0 | $0 | none (basic calendar sync only) | at Calendly |
| Calendly Professional | ~$12-15/seat/mo (annual) | **$1440-1800** | limited native integrations | at Calendly |
| Calendly Team | ~$16-20/seat/mo (annual) | **$1920-2400** | native integrations + API | at Calendly |
| Calendly + Zapier | above + ~$23/mo | +$276 | paid automation | split across two vendors |
| **Self-hosted Cal.com (on your existing VPS)** | **$0 marginal** | **$0** | **webhooks straight into n8n, $0** | **on your server** |

Conclusion: **you save $1500-2700/yr and the seat cap disappears forever** (every new head on Calendly is a new bill; on Cal.com a new head is a new free account). Send booking confirmation mail from your own Stalwart or Postmark and save another $0-4/mo. Prices are taken from the 2026 annual-billing list — recheck before you commit.

## 2. Resource Budget: the 2C4G Sweet Spot

| Component | Image | cgroup hard cap | idle RAM (order of) |
|------|:---:|:---:|:---:|
| Web (Next.js app + built-in job workers) | `calcom/cal.com:<tag>` | 1200m / 1.5cpu | ~500-800MB |
| PostgreSQL 16 | `postgres:16` | 300m / 0.8cpu | ~80-150MB |
| Redis 7 (queues + cache + rate limits) | `redis:7` | 128m / 0.5cpu | ~10-30MB |
| Total | — | **~1.6G** | **~0.6-1GB** |

- **2C4G is comfortable**; 1C2G works but shared free-busy lookups under a booking rush will push it into swap — when in doubt, add RAM before you add cores;
- If it co-locates with n8n, a CRM, or a docs suite, plan the box at 4C8G;
- Version note: in 2026 the project rebranded the OSS tree to **Cal.diy** (`calcom/cal.diy`, MIT, enterprise code stripped; the old `calcom/cal.com` repo and docs redirect to cal.diy, and `calcom/docker` is archived). **Pin an explicit tag before deploying and check that tag's license** (historically AGPL-3.0 core, new tree MIT). Never run bare `:latest`.

## 3. 30-Minute Deploy: docker compose + Caddy

### 3.1 Environment variables

```bash
mkdir -p /opt/calcom && cd /opt/calcom
openssl rand -base64 32   # -> NEXTAUTH_SECRET
openssl rand -base64 32   # -> CALENDSO_ENCRYPTION_KEY (encrypts calendar-connection tokens; treat like a private key)
```

```bash
# /opt/calcom/.env
POSTGRES_USER=calcom
POSTGRES_PASSWORD=***
POSTGRES_DB=calcom
NEXTAUTH_SECRET=<random value 1>
CALENDSO_ENCRYPTION_KEY=<random value 2>
NEXTAUTH_URL=https://booking.example.com
NEXT_PUBLIC_WEBAPP_URL=https://booking.example.com
DATABASE_URL=postgresql://calcom:<POSTGRES_PASSWORD>@database:5432/calcom
DATABASE_DIRECT_URL=postgresql://calcom:<POSTGRES_PASSWORD>@database:5432/calcom
```

### 3.2 Compose (three containers, all ports loopback)

```yaml
# /opt/calcom/docker-compose.yml
services:
  database:
    image: postgres:16
    restart: always
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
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

  calcom:
    image: calcom/cal.com:v6.2.0   # pin the tag; after the cal.diy rename, verify current tags and license
    restart: always
    depends_on: [database, redis]
    ports: ["127.0.0.1:3000:3000"]
    environment:
      DATABASE_URL: ${DATABASE_URL}
      DATABASE_DIRECT_URL: ${DATABASE_DIRECT_URL}
      REDIS_URL: redis://redis:6379
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      CALENDSO_ENCRYPTION_KEY: ${CALENDSO_ENCRYPTION_KEY}
      NEXTAUTH_URL: ${NEXTAUTH_URL}
      NEXT_PUBLIC_WEBAPP_URL: ${NEXT_PUBLIC_WEBAPP_URL}
      CALCOM_TELEMETRY_DISABLED: "1"
    deploy:
      resources:
        limits: { memory: 1200m, cpus: "1.5" }

volumes:
  db:
```

> The upstream compose also ships an optional `calcom-api` (API v2 sidecar on port 80) and `Prisma Studio` (a DB browser on 5555) — remove Studio in production, and add the API v2 container later per its version docs (loopback-only, same discipline).

### 3.3 Caddy edge + start

```
# /etc/caddy/Caddyfile
booking.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd /opt/calcom
cp .env .env.bak   # local backup (it goes into restic later too)
docker compose up -d
docker compose logs -f calcom   # ready when Prisma migrate + Next startup finish
```

Open `https://booking.example.com` in a browser: register the first (super-admin) account → **disable public signup** in Settings (otherwise your instance becomes a free multi-tenant SaaS for the whole internet, see pitfall 1) → connect calendars.

### 3.4 Calendar connections and notifications

- **Google Workspace / Microsoft 365**: OAuth gives two-way free-busy sync (tokens are encrypted at rest with `CALENDSO_ENCRYPTION_KEY` — which is exactly why that key is managed like a private key);
- **CalDAV / iCal read-only feeds**: for people who won't do OAuth;
- **Outbound SMTP**: configure per the pinned version's `.env.example` (point it at your own Stalwart or Postmark/Resend). Without it, booking confirmations never send — **the first production test is a real end-to-end booking**;
- **Automation**: every event type can carry webhooks (created/confirmed/cancelled), wired straight into n8n (same box, or across boxes over Tailscale) → Slack pings, CRM tasks, generated meeting docs. This is the Zapier replacement in the classic Calendly setup.

## 4. Monitoring & Alerting (3 rules)

1. **Kuma probe**: `https://booking.example.com/`, expect 200, down 1 min = critical (a dead booking page is customer churn, not an internal-tool annoyance);
2. **db volume disk**: `/opt/calcom` (compose volume) >80% = critical — a full PG volume also fills the path where `pg_dump` writes, killing your backup;
3. **Healthchecks dead-man's switch**: ping after the nightly backup succeeds, `grace` 26h.

## 5. Backup: pg_dump + the .env, both into restic→R2

**Everything here is irreplaceable in two pieces: the Postgres data (bookings/users/calendar connections) and the two keys in `.env`. Back up both, together.**

```bash
# nightly 03:00 (cron), ping Healthchecks on success
cd /opt/calcom
mkdir -p backups
docker compose exec -T database pg_dump -Fc calcom > backups/calcom-$(date +%F).dump
# .env (contains CALENDSO_ENCRYPTION_KEY) goes to the same restic repo, encrypted
/usr/local/bin/restic -r r2:bucket/calcom backup /opt/calcom
```

- Retention: 7 daily + 4 weekly restic generations; a full pg_dump of a 10-person team is well under 100MB/yr of growth, and R2 egress is **$0**;
- **Monthly restore drill**: spin up a scratch `postgres:16`, `pg_restore` to 5433, spot-check one calendar connection, and verify the backed-up `CALENDSO_ENCRYPTION_KEY` can decrypt its stored OAuth token — a dump without the key restores a database where every calendar is dead (see pitfall 2).

## 6. Five Pitfalls

1. **Public signup left open = free multi-tenant SaaS**: Cal.com is multi-tenant by design. Public 443 + open registration means anyone can register and book against your calendars. Fix: disable public signup in Settings, onboard the team via Authentik OIDC or a Tailscale allow-list, and let Kuma watch the home page (a signup flood is also the first sign of downtime).
2. **Lose `CALENDSO_ENCRYPTION_KEY` and every calendar connection dies**: OAuth tokens are encrypted with it; without the key the rows in the DB are inert and each member re-does OAuth from scratch. Fix: restic the key together with the dumps, and make "restore key, then decrypt a token" part of the monthly drill.
3. **`NEXT_PUBLIC_WEBAPP_URL` is baked into static files at build time**: after a domain/port change, every calendar link and webhook URL still points at the old address, and the page shows no error. Fix: changing the host means rebuild/re-image + cache flush + asking customers to update their booking links; make the URL a build parameter in CI.
4. **Deploying from an older tutorial = no Redis**: early compose files predate Redis; the current app puts its queues, cache, and rate limits on it. Missing Redis doesn't crash — it **silently piles up jobs**: late confirmation mails, webhook re-send storms. Fix: three containers, always; `redis-cli ping` in your daily checks.
5. **Bare `:latest` + wrong upgrade order blows up Prisma migrations**: a Cal.com upgrade must migrate first, then start the new version; one tag drift can leave the app stuck in a migrate-and-restart loop. Fix: pin tags; an upgrade = pull the new tag + `docker compose exec calcom prisma migrate deploy` (or the pinned version's documented step) + keep the previous image for 7 days for rollback.

## 7. Boundary: When to Go Back to Calendly or the Cloud

- **>50 seats, SSO-SCIM, HIPAA, a 99.9 SLA, or multi-region HA** → Cal.com Cloud or a managed instance; this architecture is single-node;
- **Co-locating the full n8n + CRM + docs stack on 1C2G** → move to 4C8G, don't cram (Next.js + PG + Redis are RAM hogs; extra RAM helps more than extra cores);
- **Solo, low-frequency bookings** → a shared Google/M365 calendar + iCal is enough; self-hosting only pays for the trio "team seats + data stays internal + webhook automation" — miss two of three and it isn't worth the build;
- Reverse sweet spot: **10-50 person team, data must stay on the internal network, automation wired to n8n/Slack/CRM** → 2C4G + this architecture: $1500-2700/yr saved, no seat cap, RAM-first when it grows.

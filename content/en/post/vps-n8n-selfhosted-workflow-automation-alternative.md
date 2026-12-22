---
title: "Self-Host n8n on a VPS: Unlimited Workflow Automation That Replaces Zapier's Per-Task Bill ($4,788/yr → ~$110/yr, 4GB Floor, $0 License)"
date: 2026-12-18T10:20:00+08:00
lastmod: 2026-12-18T10:20:00+08:00
slug: vps-n8n-selfhosted-workflow-automation-alternative
tags:
  - "n8n"
  - "zapier"
  - "automation"
  - "workflow"
  - "selfhosted"
  - "docker"
  - "postgres"
draft: false
image: /images/posts/vps-n8n-selfhosted-workflow-automation-alternative/featured-en.png
description: "n8n (fair-code, Sustainable Use License — free for internal business use, no caps on executions/users/workflows, 1,500+ integrations, 9,000+ templates per n8n README 2026-12) on a 4GB VPS at $0 license, replacing Zapier Team: a 5-person team running 120 workflows at 50,000 tasks/month (≈4 action steps per run) at 2026-11 list pricing = Team 50k tier (25 seats) $399/mo billed yearly = $4,788/yr ($598.50/mo monthly-billed = $7,182/yr; Pro is single-seat, so 5 editors need Team; overage converts to pay-per-task at higher rates). Self-hosted Hetzner CX23 (1vCPU/4GB NVMe, €5.99/mo ≈ $89/yr) + Caddy ACME + R2 backups (~$6/yr) + domain (~$15/yr) ≈ $110/yr, 98% off. 20-minute deploy: pin docker.n8n.io/n8nio/n8n:3.6.6 (released 2026-12-17, v3 stable line), postgres:16-alpine + N8N_EXECUTIONS_DATA_PRUNE=14d + Caddy reverse proxy. 5 pitfalls (1GB is a death sentence: 50 concurrent requests → OOM crash x4 with webhooks returning 404, 2GB floor / 4GB comfortable plus concurrency limits; weekly rolling releases + version-line split: 2.x in maintenance until 2027-12, 1.x EOL 2027-01-31, pin the image tag; Sustainable Use License boundary: internal use free and uncapped, automation consulting for clients is legal, but selling managed hosting / embedding n8n in a paid product / .ee Enterprise features require a commercial agreement; SQLite vs Postgres: queue mode requires Postgres, execution data 0.76MB vs 1.8MB per Code-heavy run, prune or the disk bloats; credentials + N8N_ENCRYPTION_KEY all live in Postgres — nightly pg_dump to R2 + a rebuild playbook are mandatory). Version note: pin 3.6.6 (2026-12-17 release). Boundaries: ≤100 tasks/mo with two-step Zaps → Zapier free plan ($0); need 9,000+ app integrations + SSO/SOC2/SLA → Zapier Team/Enterprise; 50k–500k tasks/mo with no compliance needs → self-host; 2M+ tasks with multi-region HA → n8n Cloud or a self-hosted queue cluster."
---

# Self-Host n8n on a VPS: Unlimited Workflow Automation That Replaces Zapier's Per-Task Bill ($4,788/yr → ~$110/yr, 4GB Floor, $0 License)

This series has already covered error monitoring ([Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/)), ETL ([Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/)), CRM ([Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/)), and social scheduling ([Postiz](/en/post/vps-postiz-selfhosted-social-scheduler-alternative/)). One line item remains: the "glue" between your systems — form into CRM, ticket into Slack, webhook into the database. In most stacks that's Zapier, and the billing logic is **per task: every successfully executed action step counts as one task**, so the bill scales with volume and overage gets *more* expensive per task. n8n is the self-hosted version of the same thing: a visual canvas plus JS/Python code nodes plus AI agent nodes, 1,500+ integrations (per the n8n README), and — for internal business use — **free with no execution cap**.

## 1. The math: how the $4,788/yr bill comes together

Scenario: a 5-person team, 120 workflows (leads into CRM + Slack, ticket status sync, report generation, AI summarization into the warehouse), **50,000 tasks/month** on average (≈4 action steps per run).

Zapier list pricing, 2026-11 (zapier.com/pricing, billed-yearly, USD):

| Plan | Seats | Tasks/mo | Yearly price | Billed-monthly equivalent |
|---|---|---|---|---|
| Free | 1 | 100 (two-step Zaps only) | $0 | $0 |
| Pro 10k | 1 | 10,000 | $129/mo | $193.50 |
| Pro 50k | 1 | 50,000 | $289/mo | $433.50 |
| **Team 50k** | **25** | **50,000** | **$399/mo** | **$598.50** |
| Team 100k | 25 | 100,000 | $599/mo | $898.50 |
| Top tier (2M) | 25 | 2,000,000 | $3,389/mo | $5,099/mo |

The structural trap: **Professional is a single seat** — if five people build and edit Zaps, you're on Team (25 seats, from 2,000 tasks at $69/mo yearly). So 50k tasks + 5 users = Team 50k = **$399/mo billed yearly = $4,788/yr**. Monthly billing: $598.50/mo = $7,182/yr. Overage converts to pay-per-task at higher rates (~$1.78/1k at the 20k tier, ~$1.09/1k at 50k — you pay more per task the further you go over).

Self-hosted n8n costs (Dec-2026 pricing):

| Item | Monthly | Annual |
|---|---|---|
| Hetzner CX23 (1vCPU/4GB NVMe) | €5.99 ≈ $7.4 | $89 |
| Cloudflare R2 backups (~1GB of pg_dump snapshots) | ~$0.5 | ~$6 |
| Domain (n8n.yourdomain.com) | — | ~$15 |
| **Total** | **~$9/mo** | **~$110** |

**$4,788/yr → ~$110/yr, 98% off.** And the structure flips: Zapier bills "per execution", while a VPS bills flat whether it's working or idle — which is exactly why self-hosting only wins at stable volume above roughly 10k tasks/mo (§6).

Memory numbers (third-party load test, n8n 2.42.6 + Postgres, Oct 2026): ~510 MB whole-server at idle; 1 vCPU sustains ~10 simple webhook executions/second, 2 vCPU ~18, 4 vCPU ~27. CPU is not the constraint — **memory is** (pitfall 1).

## 2. Deploy: 20 minutes, 3 containers

One 2vCPU/4GB VPS (Hetzner CX23 is the sweet spot; 4–8GB if you run AI agent nodes or big-file workflows). Debian 12/13 or Ubuntu 24.04.

```yaml
# ~/n8n/docker-compose.yml
services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: n8n
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: n8n
    volumes:
      - pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U n8n"]
      interval: 5s
      retries: 10

  n8n:
    image: docker.n8n.io/n8nio/n8n:3.6.6   # pin the tag, never :latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:5678:5678"               # loopback only, fronted by Caddy
    environment:
      - DB_TYPE=postgresdb
      - DB_POSTGRESDB_HOST=postgres
      - DB_POSTGRESDB_DATABASE=n8n
      - DB_POSTGRESDB_USER=n8n
      - DB_POSTGRESDB_PASSWORD=${POSTGRES_PASSWORD}
      - N8N_ENCRYPTION_KEY=                # auto-generated on first boot, persisted — back it up
      - N8N_EXECUTIONS_DATA_PRUNE=true
      - N8N_EXECUTIONS_DATA_PRUNE_MAX_AGE=14
      - TZ=UTC
    volumes:
      - n8n_data:/home/node/.n8n
    depends_on:
      postgres:
        condition: service_healthy

  caddy:
    image: caddy:2
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data

volumes:
  pg_data:
  n8n_data:
  caddy_data:
```

Caddyfile (automatic ACME):

```
n8n.yourdomain.com {
    reverse_proxy 127.0.0.1:5678
}
```

```bash
mkdir -p ~/n8n && cd ~/n8n
# put POSTGRES_PASSWORD in .env (openssl rand -hex 32)
docker compose up -d
curl -fsS http://127.0.0.1:5678/healthz   # → {"status":"ok"}
```

On first boot, open `https://n8n.yourdomain.com` and create the admin account (local deployments have no signup flow). If pulling from Docker Hub fails, use `docker.n8n.io/n8nio/n8n:3.6.6` — same image, different registry.

## 3. Migration: Zapier → n8n

- **n8n can import Zapier JSON** (Workflows → Import from URL/File, with built-in Zapier node mapping). Anything the mapping doesn't hit gets wired manually: n8n app nodes plus the HTTP Request node as the fallback — anything with an API connects directly.
- **Polling → Webhook is the hidden win**: Zapier Pro polls every 2 minutes (Free: 15). n8n's Webhook trigger is push, so latency drops from minutes to seconds — and you stop burning executions on empty poll cycles.
- **Templates**: 9,000+ official templates; most patterns (Slack alerts, Google Sheets sinks, OpenAI summarization) have a starting point.
- Credentials have to be re-entered (different credential model) — realistically the most time-consuming part. For a 120-Zap estate, budget ~10 minutes each ≈ 20 person-hours.

## 4. Scaling: when to switch to queue mode

The default single-instance mode handles ~20 parallel executions/second (per the 1GB main-process limit tests). Beyond that, switch to queue mode:

- Requires **Postgres** (hard requirement — SQLite is not supported) + **Redis/Valkey** (the [Valkey self-hosting post](/en/post/vps-valkey-selfhosted-redis-replacement/) in this series plugs straight in)
- Env vars: `N8N_QUEUE_BULL_REDIS_HOST`, `N8N_EXECUTOR_TYPE=queue`, `N8N_CONCURRENCY_PRODUCTION_LIMIT`
- Spin up 1..N worker containers sharing the same Postgres; scale throughput by adding workers

50k tasks/mo (≈35 tasks/min average) is trivially single-instance. Queue mode is the 500k+/mo play.

## 5. Five pitfalls

1. **1GB RAM is a death sentence.** In the third-party load test (n8n 2.42.6), a 1GB machine with 50 concurrent requests OOM-crashed 4 times; webhooks in the window returned 404. `N8N_CONCURRENCY_PRODUCTION_LIMIT=5` stopped the bleeding. Verdict: **2GB floor, 4GB comfortable**; big-file or Code-node workflows can spike past 2GB on a single run (2,000 items between nodes), where 8GB buys headroom.
2. **Weekly rolling releases + version-line split.** n8n ships every week. As of Dec 2026: v3 (currently 3.6.6) is the stable line and the Cloud/Docker default; 2.x gets security fixes only until at least 2027-12; **1.x hits EOL 2027-01-31**. Pin the image tag (`3.6.6`) or a random Thursday could take your automations down; test upgrades on a staging instance first.
3. **Know the license boundary.** n8n is fair-code (Sustainable Use License): **internal business use is free with no caps on executions, users, or workflows**; building automations for clients is allowed as long as clients get outputs, not editor access. What's *not* allowed: selling managed n8n hosting, embedding n8n inside a paid product, or stripping license headers. `.ee` directories (SAML SSO, environments, …) need an Enterprise license. Unsure? Email license@n8n.io.
4. **SQLite vs Postgres.** SQLite is fine for a light single instance and saves 120–300 MB of RAM; but queue mode requires Postgres, and Code-heavy execution data costs ~0.76 MB/run on Postgres vs ~1.8 MB on SQLite. Either way, set `N8N_EXECUTIONS_DATA_PRUNE=true` (14 days) and prune workflows periodically, or the execution history will eat gigabytes of disk every month.
5. **Credentials and the encryption key live in the DB.** Workflow definitions, encrypted credentials, and `N8N_ENCRYPTION_KEY` all sit in Postgres — lose the DB and you lose the entire automation estate. Nightly `pg_dump` + the key, pushed to R2 (the pattern from the [backup-pipeline post](/en/post/vps-tar-backup-pipeline-r2/)), plus a written rebuild playbook (restore the dump before `docker compose up`).

## 6. Boundaries: when NOT to self-host

- **≤100 tasks/mo, two-step Zaps only** → the Zapier free plan is $0; a VPS to run it isn't worth the ops.
- **Need 9,000+ app integrations, SSO/SOC2, a 99.9 SLA, or 1-minute team polling** → Zapier Team/Enterprise: you're paying for integration breadth and compliance, not compute.
- **50k–500k tasks/mo, multiple users, no compliance requirements** → self-host n8n (this post).
- **2M+ tasks/mo, multi-region HA, vendor accountability** → n8n Cloud or a self-hosted queue cluster with multiple replicas.
- One-off job? Don't build a workflow at all — cron + curl.

**Version note**: n8nio/n8n:3.6.6 pinned (released 2026-12-17, v3 stable line); Zapier prices read from zapier.com/pricing on 2026-11-17.

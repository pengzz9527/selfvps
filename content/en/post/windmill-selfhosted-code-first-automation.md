---
title: "Zapier Is Too Expensive and n8n Too Heavy? Windmill, the Code-First Automation Platform, on a 1C1G VPS in 30 Minutes"
date: 2026-11-29
tags: ["VPS", "Windmill", "Workflow Automation", "Self-hosting", "Cost Savings", "DevOps", "PostgreSQL"]
draft: false
image: /images/posts/windmill-selfhosted-code-first-automation/featured.png
description: "Windmill turns scripts into webhooks, scheduled jobs, internal apps and AI agents. Rust core + Postgres for state and the job queue (no Redis), ~450-550MB idle on a 1C1G VPS. Replaces Zapier ($20-70/mo) / Make / n8n cloud / Retool at $0-4/mo, saving $360-1800/yr. Includes cgroup caps, queue-backlog alerts, 5 pitfalls, hybrid modes."
---

# Zapier Is Too Expensive and n8n Too Heavy? Windmill, the Code-First Automation Platform, on a 1C1G VPS in 30 Minutes

Team automation needs usually come in three flavors: **scheduled jobs** (pull data daily at 9am, clean logs on Fridays), **event-driven glue** (webhook → forward → call an API), and **internal tooling** (a form that collects data, a button that batch-applies config). Zapier/Make are excellent at the first two, but they bill per task — a data-cleaning run of 100k items becomes a bill you'll stare at in silence. n8n cloud doesn't meter runs, but starts at $20-70/mo, and node-dragging feels like a downgrade if you're an engineer. Retool can build internal apps, but it's $10-15/seat/mo.

**Windmill** folds all three into one platform: code-first (20+ languages, scripts stored in Postgres, Git-synced, executed in sandboxes), with any script turning into a scheduled job, a webhook, a flow (multi-step orchestration), an app (form/button UI), or an AI agent. The open-source Community edition is **unmetered** when self-hosted, and every bit of state lives in a single Postgres — **no Redis**.

## 1. The cost math: do it before you touch anything

Scenario: a small team (2-5 people) already running a VPS plus a few SaaS tools, executing 5k-50k automation runs a month, with 2-5 internal micro-apps (forms, batch operations, approvals).

| Option | Monthly | Notes |
|------|:---:|------|
| Zapier (Team tier) | $69 | 50k tasks/mo; per-task billing is the killer for high-volume runs |
| Zapier (Professional) | $20 | 2k tasks/mo — 5k runs blows through it instantly |
| Make (Pro) | $9-50 | Per-scenario billing; heavy batch jobs overflow fast |
| n8n cloud (Starter→Pro) | $20-70 | Unmetered, but tiered seat+execution pricing |
| Retool (Team) × 5 seats | $50-75 | Internal apps at $10-15/seat/mo |
| **Windmill Community @ existing 1C1G VPS** | **$0-4** | Unmetered executions, 3 workspaces, 50 users |

Bottom line: **$0-4/mo replaces an $80-145/mo stack, saving $840-1740/yr** — and even replacing just the Zapier Professional tier alone is $240/yr. The only real constraint is RAM, which the next sections solve.

## 2. What Windmill Is: the architecture is what makes it lighter than n8n

The official stack (2026-11) has just five component types, and **no Redis** (several older tutorials tell you to add one — they're wrong; Postgres is both the state store and the job queue):

| Component | Role | Notes |
|------|------|------|
| `db` (Postgres 18) | All state + job queue | The only stateful service; also hosts datatable, DuckLake, etc. |
| `windmill_server` (Rust) | API + web UI, port 8000 | Stateless; replicate for HA |
| `windmill_worker` | Executes jobs, `MODE=worker` | Workers coordinate through Postgres; horizontal scale = add containers |
| `windmill_extra` (port 3000) | Language servers / multiplayer / debugger | Powers the in-browser editor |
| `caddy` | Reverse proxy | Routes `/ws*` to extra, everything else to server; also takes 25→2525 for email triggers |

Community benchmark (full 8-container stack on a 16GB box): **~633MB idle total** — server 216MB, Postgres 210MB, extra 55MB, default workers ~33MB each, native worker 39MB, caddy 11MB; CPU peaked at 0.35 core. Trimmed to a 1C1G configuration, idle lands around **450-550MB**. Controllable.

The safety model is worth a sentence too: jobs run in nsjail + PID-namespace sandboxes, and a job that exceeds its worker's memory cap is killed (exit 137) while the worker survives — one bad job can't take the platform down.

## 3. The 1C1G memory budget: edit the compose before `up`

The official compose ships with **3 workers × 2048M + Postgres shm_size=1g** — on a 1C1G box that's an invitation to the OOM killer (and nginx is usually what gets killed). Before starting anything, change three things:

```yaml
# docker-compose.yml (key 1C1G diff)
db:
  image: postgres:18
  deploy:
    resources:
      limits:
        memory: 384M
  shm_size: 256m            # official default is 1g — cut it to 256m on a 1GB box

windmill_server:
  deploy:
    resources:
      limits:
        memory: 384M

windmill_worker:
  deploy:
    replicas: 1            # 3 → 1
    resources:
      limits:
        memory: 512M       # 2048M → 512M, enough for ~99% of single jobs
        cpus: "0.75"

windmill_extra:
  deploy:
    resources:
      limits:
        memory: 192M

# delete the windmill_indexer section entirely (full-text search over job history;
# you don't need it at the 1C1G stage)
# keep windmill_worker_native but cap it at 256M (lightweight native jobs run ~0.1 core / 128MB)
```

Then give the system a backstop (512MB zram or a 1GB swap file, plus OOM kill ordering):

```bash
# Backstop swap: zram preferred, otherwise a 1G swapfile
fallocate -l 1G /swapfile && chmod 600 /swapfile \
  && mkswap /swapfile && swapon /swapfile
echo -10 > /proc/sys/vm/swappiness   # keep swap as a last resort, not a lifestyle

# OOM kill ordering (cgroup v2): protect db/server, let the worker die first
# A container's cgroup path looks like /sys/fs/cgroup/system.slice/docker-<CONTAINER-ID>.scope
# Get the ID with: docker inspect -f '{{.Id}}' <container-name>, then:
#   echo -500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' db)/memory.z
#   echo -500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' windmill_server)/memory.z
#   echo  500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' windmill_worker)/memory.z
# Persist across reboots via a systemd unit or /etc/rc.local
```

Budget table:

| Component | Cap | Expected idle |
|------|:---:|:---:|
| Postgres 18 | 384M | 150-210M |
| windmill_server | 384M | ~200M |
| worker ×1 + native ×1 | 512M / 256M | ~70M |
| extra + caddy | 192M | ~65M |
| **Total** | **~1.3G caps** | **~450-550M idle** |

Caps summing past 1GB is fine — cgroup limits are ceilings, not reservations. Real idle sits around 500MB with zram as the backstop. For heavy jobs (large in-memory batches), raise the single-job cap to 1G, drop the native worker, or use the hybrid mode from section 9.

## 4. Deployment in 30 minutes

```bash
# 1. Three-file install (official commands)
mkdir -p ~/windmill && cd ~/windmill
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/windmill-labs/windmill/main/docker-compose.yml
curl -fsSL -o .env https://raw.githubusercontent.com/windmill-labs/windmill/main/.env
curl -fsSL -o Caddyfile https://raw.githubusercontent.com/windmill-labs/windmill/main/Caddyfile

# 2. Edit .env (three required changes)
sed -i 's/changeme/<strong-random-password>/' .env
# .env: WM_IMAGE=ghcr.io/windmill-labs/windmill:main  ← pin a specific version tag in production, don't use main
# Default admin is admin@windmill.dev / changeme ← change this the moment you log in

# 3. Apply the section-3 compose edits (caps + remove indexer), then:
docker compose up -d
docker compose ps          # once everything is green, open https://windmill.your-domain/
```

For TLS, reuse your existing Caddy/Traefik rules and forward 80/443 to local ports 8000 and 3000; the three WebSocket routes (`/ws/*`, `/ws_mp/*`, `/ws_debug/*`) must land on `windmill_extra` (3000) — miss those and the in-browser editor and debugger freeze.

## 5. From scripts to a platform: four capability layers

1. **Scripts (the library)**: 20+ languages (Py/JS/Go/Rust/Ruby…) written directly in the workspace, Git-synced both ways. A `fetch_orders()` function stored as a script can be called from any flow, job, app, or API — replacing the scattered cron scripts and shell snippets you have today.
2. **Schedules/webhooks (triggers)**: any script or flow gets a cron expression (`0 9 * * *`) or a webhook URL with one click. `curl -X POST https://wm.example.com/trigger/xxx -d @payload.json` is your entire integration layer; route egress through Cloudflare Tunnel and you shave off the VPS egress bill too.
3. **Flows (orchestration)**: multi-step with branching, loops, and human-in-the-loop approval nodes. "Pull → clean → upsert → alert on failure" in four steps, each with independent retry and timeout — the engineer's version of n8n node dragging.
4. **Apps (internal tooling)**: form/button/table UIs bound to flows, replacing a 5-seat Retool at $50/mo. Apps can be embedded in Slack or a web button — "clear the cache", "promote the release" become buttons instead of runbook steps.

The AI layer: call LLMs from scripts directly, or treat the LLM as one tool node in a flow (retrieval, classification, generation). Wired into section 6's monitoring, a single flow can own both "AI decides" and "human backstop".

## 6. Observability: three alerts mined from Postgres

The queue *is* in Postgres, so you don't need a new component to monitor — a 5-minute cron that queries the DB and writes a Prometheus textfile:

```bash
#!/usr/bin/env bash
# /usr/local/bin/windmill-metrics.sh → metrics/windmill.prom
P="docker exec -i db psql -U wm -d windmill -tAc"

# 1) Queue backlog (verify the table name with \d queue for your version)
BACKLOG=$($P "SELECT count(*) FROM queue;" 2>/dev/null || echo 0)
# 2) Failed jobs in the last hour
FAILED=$($P "SELECT count(*) FROM job_run WHERE finish_time > now()-interval '1 hour' AND state='failed';" 2>/dev/null || echo 0)
# 3) Disk watermark (job logs + WAL growth)
DISK=$(df -P / | awk 'NR==2{gsub("%","",$5);print $5}')

cat > /var/lib/prometheus-node-textfile/windmill.prom <<EOF
windmill_queue_backlog $BACKLOG
windmill_jobs_failed_1h $FAILED
windmill_disk_percent $DISK
EOF
```

Three Prometheus alerts:

```yaml
- alert: WindmillQueueBacklog
  expr: windmill_queue_backlog > 50 for 5m            # backlog = workers can't keep up; jobs rot
- alert: WindmillJobFailures
  expr: increase(windmill_jobs_failed_1h[1h]) > 10 for 10m  # burst of failures, usually an upstream API outage
- alert: WindmillDiskPressure
  expr: windmill_disk_percent > 80 for 10m            # WAL + job logs will fill a 40GB disk
```

Add one Uptime Kuma HTTP probe against `https://windmill.your-domain/` (a 200 on the UI) to cover a full platform outage.

> Table/field names (`queue`, `job_run`) evolve with versions — run `\d` in psql after deploying and adjust before going to production.

## 7. Expected numbers (community benchmark, not measured on this VPS)

- Idle memory 450-550MB with 1 worker (scaled down from the community 8-container 633MB baseline)
- Single-worker sequential execution: light jobs (HTTP + parse + upsert) run ~10-50ms per step; batch throughput ≈ the job's own duration — a worker runs one job at a time, so **add workers before adding RAM**
- Queue latency: <1-2s while workers are online (Postgres polling)
- Upgrade path: `docker compose pull && up -d` rolls the app; the Postgres 16→18 jump requires `pg_dumpall` of the whole cluster (see pitfall 3)

## 8. Five pitfalls

1. **Running the default compose unmodified**: 3×2048M workers + 1G shm on a 1C1G box = cascading OOM kills, and nginx is usually the casualty. Always edit the caps before the first `up`.
2. **Misdiagnosing exit 137**: a job that hits the worker's memory cap shows up as "random job failures, platform fine", with 137 in `docker logs`. Fix: raise the limit for that specific job or split the job — don't raise the global cap (you're back to pitfall 1).
3. **Upgrading Postgres 16→18 with a single-DB dump**: Windmill keeps the `datatable`, DuckLake, and `wm_fork_*` databases in the same cluster, and its RLS policies hang off **cluster-level roles** — a single-database dump silently drops the grants. Always `pg_dumpall` the whole cluster.
4. **Exposing the default install to the internet**: default credentials are `admin@windmill.dev / changeme`, and the Community edition allows up to 50 users. Wire up SSO/OIDC (Google works) and restrict app guest access *before* publishing; close the Caddyfile 25→2525 email-trigger port if you don't use it.
5. **Treating it like n8n**: Windmill is code-first, so non-engineers hit friction, and **Postgres is a single point of failure** — if the DB goes down, the whole platform stops. Scope it: engineering work (scripts, batches, CI triggers, internal tools) goes on Windmill; pure no-code SaaS-to-SaaS glue can stay on n8n/Make. Put the Postgres data in your restic backup chain (the R2 backup pipeline article on this site slots right in).

## 9. Hybrid modes: two escape routes

- **Move the heaviest consumer off-box**: point `DATABASE_URL` in `.env` at managed Postgres (RDS/Neon/Cloud SQL) and set `db` `replicas: 0` in the compose. A 1C1G box instantly reclaims 200-350MB, and you can raise worker caps to 1G for real batches — the managed-DB bill ($5-15/mo) is still far below the Zapier/Retool combo.
- **Scale out workers**: the queue lives in Postgres, so a second $5/mo 2C2G VPS running `MODE=worker` against the same DB doubles throughput with zero config changes — the most natural application of the "one worker per vCPU" rule.

## 10. One-line takeaway

Windmill uses a **Rust core + a single Postgres (no Redis)** to fold "scripts → schedules/webhooks/flows/internal apps/AI agents" into one open-source platform; on a 1C1G VPS it idles around 500MB and needs only three Postgres-sourced alerts to run safely. The Community edition is **unmetered**, replacing the Zapier/Make/n8n-cloud/Retool combo saves **$360-1800/yr**, and because the queue is in the database, scaling up means "one more worker container".

> Related reading: [n8n self-hosted](/post/n8n-ai-automation-workflows/) · [Activepieces no-code automation](/post/activepieces-selfhosted-workflow-automation/) · [restic backups to R2](/post/vps-restic-automated-backup-s3/) · [Postgres pooling with Pgbouncer](/post/vps-pgbouncer-postgres-connection-pooling/)

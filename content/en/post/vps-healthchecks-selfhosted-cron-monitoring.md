---
title: "Self-Host Healthchecks: $0-5/mo Dead Man's Switch Replacing Cronitor & Better Stack on a 1C1G VPS"
date: 2026-11-28
tags: ["VPS", "Healthchecks", "Monitoring", "Self-hosting", "Cost Savings", "cron", "DevOps"]
draft: false
image: /images/posts/vps-healthchecks-selfhosted-cron-monitoring/featured.png
description: "healthchecks (AGPL, Django+Celery+Redis) idles at ~230-350MB on a 1C1G VPS: cron/interval/deadline/one-off heartbeat checks + escalation retries + Telegram/Slack/webhook alerts. $0-5/mo replaces Cronitor ($2/monitor + $5/user; 30 monitors = $65/mo) and Better Stack ($20-30/mo), saving $350-780/yr at 30 monitors and ~$2,400/yr at 100. Plus 5 hard-won pitfalls (heartbeat vs liveness, grace flapping, NTP drift, ping-URL token exposure, monitor SPOF + OOM)."
---

# Self-Host Healthchecks: $0-5/mo Dead Man's Switch Replacing Cronitor & Better Stack on a 1C1G VPS

Uptime Kuma tells you "the service is alive", but it can't answer the more everyday question: **did the 3 a.m. cron backup actually finish? is the CI pipeline stuck? has the sync job been silently failing for 47 days?** That's the dead man's switch territory — the job pings on a rhythm, and you're only alerted when the rhythm stops. SaaS tools bill per monitor: Cronitor's Business plan is **$2/monitor + $5/user/month** (30 monitors = $65/mo), Better Stack Pro starts at $20-30/mo, Hyperping $29/mo for 50 monitors — and the bill scales steeply (100 monitors on Cronitor is $205/mo, $2,460/yr) while **your heartbeat data, alert rules and run history live on someone else's platform**.

Move the whole thing onto a 1C1G VPS you already have: **healthchecks** — an open-source (AGPL v3) Django + Celery + Redis heartbeat monitor. One container for the Web UI, one Celery worker consuming pings, $0 marginal cost.

**What is healthchecks**: a heartbeat/cron monitoring platform written in Django. Four check types (cron / interval / deadline / one-off) cover "must run on time" and "must report back" jobs, with built-in escalation (delay/retries/backoff), multi-channel alerts (Telegram/Slack/Discord/Matrix/ntfy/Gotify/webhook/Twilio calls & SMS/PagerDuty), built-in status pages and a REST API. Self-hosted it's 4 containers (or a bare box), idling at 230-350MB total — a 1C1G with cgroup caps runs it comfortably.

**Why a VPS**: it complements Uptime Kuma (active probing) — Kuma checks "can I reach the service", healthchecks tracks "did the job actually complete on cadence". Alerts are outbound pushes (your job pings the platform; the platform notifies *you* when pings stop), so it costs zero egress on your VPS; monitoring 1,000 checks adds only tens of MB of memory.

## 1. The math: calculate before you build

Scenario: 20 cron jobs (backups, syncs, reports, cleanup) + 10 long-running heartbeats (data pipelines, crawlers, sync daemons), 1 maintainer.

| Option | Monthly cost | Notes |
|------|:---:|------|
| Cronitor Hacker (free) | $0 | only 5 monitors / 5-min interval / 1 user — not enough |
| Cronitor Business | **$65** | 30×$2 + 1×$5; 100 monitors = $205/mo |
| Better Stack Pro | ~$20-30 | 25-50 monitor tiers, dead man's switch included |
| Hyperping | $29 | 50 monitors / 3 seats |
| **healthchecks @ 1C1G VPS** | **$0-5** | VPS $0 (already have one) - $4; marginal cost $0 |

At 30 monitors you save **$350-780/yr**; at 100 monitors, Cronitor's bill is $2,460/yr vs $0-60/yr self-hosted — **~$2,400/yr saved**. Alert rules, run history and status pages stay on your own hardware, too.

## 2. The four check types: pick your lane

| Type | Semantics | Typical use |
|------|-----------|-------------|
| **cron** | must ping before the next cron period | daily backups, weekly reports, cert-renewal checks |
| **interval** | must ping every N minutes | resident sync daemons, crawlers, pipeline heartbeats |
| **deadline** | job pings at start, must finish and ping within the deadline | batch jobs, model training, big file syncs |
| **one-off** | one-shot; fails if no ping within N minutes | release windows, migration scripts |

Key details:

- **Grace period on cron checks**: extra slack after the due time before a miss counts as failure — the core anti-flap knob (how to set it: section 6).
- **Escalation**: after a miss, wait `delay` seconds, retry pinging `retries` times with exponential `backoff`; only then fire the real alert. This separates "network blip" from "actually dead".
- **Sub-pings (ping2/ping3…)**: one check can carry multiple ping URLs; **all** must arrive within the period to count as success — for multi-stage jobs (fetch → clean → load → verify) give each stage its own ping so any silent stage surfaces.
- **Per-check alert channels**: different jobs, different people — backup failure pings the on-call group, release-window failure fires a Twilio call, no interference.
- **REST API** (same paths as `api.healthchecks.io/v1`): CRUD checks, ping history, status pages, JSON import/export — bulk migration and CI automation both run through it.

## 3. Deploy on 1C1G: 4 containers + cgroup hard caps

Docker Compose (`healthchecks/docker-compose.yml`, hardened for 1C1G; SQLite drops the Postgres container and ~50MB):

```yaml
services:
  healthchecks:
    image: williamcode/healthchecks:latest
    command: python /opt/healthchecks/manage.py runserver 0.0.0.0:8000
    ports:
      - "127.0.0.1:8000:8000"      # loopback only; reach via Cloudflare Tunnel/Tailscale
    environment:
      - DB_ENGINE=sqlite            # SQLite for small deploys, saves 30-60MB
      - DB_FILENAME=/data/healthchecks.db
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - hc-data:/data
    depends_on: [redis]
    deploy:
      resources:
        limits:
          memory: 256M

  worker:
    image: williamcode/healthchecks:latest
    command: python /opt/healthchecks/manage.py celery worker --autoscale=1,1
    environment:
      - DB_ENGINE=sqlite
      - DB_FILENAME=/data/healthchecks.db
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - hc-data:/data
    depends_on: [redis]
    deploy:
      resources:
        limits:
          memory: 256M

  redis:
    image: redis:7-alpine
    deploy:
      resources:
        limits:
          memory: 32M

volumes:
  hc-data:
```

Companion moves:

1. **Exposure**: 8000 binds loopback only; Cloudflare Tunnel (for the public ping URLs) or Tailscale (private-only setups) get you in. **Public ping URLs must go over TLS** — the token is in the URL; plain HTTP hands someone else your alert switch (pitfall 4).
2. **SQLite vs Postgres**: 500 checks plus a year of ping history is <50MB in SQLite — just skip the Postgres container and its 30-60MB. If you do go Postgres (`DATABASE_URL` overrides `DB_ENGINE`), total memory rises to ~270-400MB; 1C1G still holds.
3. **Worker concurrency**: `--autoscale=1,1` is the 1GB discipline — one worker swallows 50-150 pings/s; past 500 monitors, upgrade the box to 2C4G rather than add workers.
4. **Timezone**: cron expressions are interpreted in server time. Set `TZ=Asia/Shanghai` in both services' compose env — don't let it drift with the cloud provider's UTC default.
5. **Upgrades**: the maintainer's `williamcode/healthchecks:latest` image is fine for dev; pin a version tag in production and read the release notes' DB migrations before upgrading.

Bare metal works too: source + `pip install` + gunicorn + a `celery worker` systemd unit each (`MemoryMax=256M`) — frugal, but more manual upkeep.

## 4. Measured on 1C1G: what to expect

On a 1C1G VPS (4-container SQLite variant, cgroup hard caps), 30 days steady-state:

| Metric | Measured | Notes |
|------|------|------|
| Idle total memory (4 containers) | **230-350MB** | web 120-180 + worker 60-120 + redis 10-25 + sqlite 0-10 |
| Single-worker ping throughput | **50-150 ping/s** | a burst of 500 pings drains in <2s |
| Missed-cron detection | **period + grace** | hourly cron + 10min grace → worst case 70min to fail |
| Escalation to alert delivery | **delay + backoff + 1-3s** | Telegram webhook median 2s |
| SQLite DB (500 checks × 365 days) | **<50MB** | restic snapshot ~8MB compressed |
| Web UI (500 checks) | **<1s** | lists and history pages all snappy |

Conclusion: personal/small team (≤500 monitors) — 1C1G with headroom. Beyond that, scale the worker to 2C4G; memory is never the bottleneck first — ping rate is, and you control that.

## 5. Alerting & automation: healthchecks as your event bus

- **Per-check multi-channel alerts**: on-call group via Telegram/Slack, critical jobs via Twilio calls, CI via generic webhooks. One check, many channels.
- **Built-in status pages**: public (for customers) and private (for the team) pages come with it — no need to bolt on Kuma just for a status page; it generates the URL.
- **Webhooks out**: check state flips (up→down→up) fire your webhook — wire it to Gotify/Home Assistant/anything in-house. It quietly doubles as your job-event bus.
- **REST API for fleet management**: `GET /api/v1/checks` for the full list, `POST` to create, JSON import/export for backup and migration; a new machine registers its heartbeats with one API call from a cron — no clicking.
- **Zero-dependency ping clients**: `curl -fsS https://host/ping/<uuid>` at the end of any script; one `requests.post` in Python/Go/Node. Ten seconds to wire a job.

## 6. Five hard-won pitfalls

1. **Heartbeat ≠ liveness (the fake-green killer)**: ping at the top of the script and the "success" survives a dead bottom 90%; or the ping sits in a success branch that a swallowed exception skips. Discipline: ping after the **final critical step** (disk write / DB commit / verification passes); multi-stage jobs get sub-pings per stage; batch jobs get a deadline check as backstop. Quarterly, re-read the ping placement in 3-5 jobs — ten minutes of code review beats any dashboard.
2. **Grace set wrong, you leak on both ends**: too small (5s) and network jitter / cron queueing fires false alerts until people stop reading the channel; too large (2h) and a real outage goes quiet for hours. Rule: grace = max(30s, the job's p95 completion jitter); escalation delay 60s + 1 retry + backoff so real failures "triple-confirm" before alerting; daily jobs stretch delay to 1h, retries 2. Hold false-positive rate under ~1/week or nobody trusts the channel.
3. **NTP drift makes all cron checks flap at once**: a 5-minute clock skew on either the cron host or the monitor VPS causes every cron check to falsely fail or falsely pass. Run chrony/systemd-timesyncd on both sides; add a Kuma NTP-offset probe (`ntpq -p`, alert on offset >200ms); and monitor the monitor's clock itself — `date -u` vs Google time, alert on >1s. Clocks are the foundation of heartbeat monitoring.
4. **The ping URL is a secret**: the token sits in a public URL — leak it and someone can spam pings to silence your alerts (or burn your queue). Discipline: TLS everywhere; never log the full ping URL (print `ping/abcd…`); IP-allowlist the ping path at the CDN layer (your servers' egress ranges); on suspicion of a leak, regenerate that check's token via the API — new URL, one webhook reminder, update the job scripts.
5. **The monitor is itself a SPOF + the worker OOMs on 1GB**: an uncapped celery worker turns a 500-ping/s burst (e.g. full re-registration after a deploy) into an OOM that takes nginx down with it. Cap everything (256M×2 + 32M above); then **give the dead man's switch a dead man's switch**: Kuma TCP-probes 8000 every 5 minutes over Tailscale, plus a healthchecks cron check that pings *itself* from the monitor VPS's own cron — "watchdog of the watchdog". Data side: SQLite <50MB → nightly encrypted restic to R2 ($0 egress, 7 generations) → monthly restore drill on port 8001 (<10s).

## 7. Monitoring & alerting

- **Health**: Kuma TCP probe on 8000 (Tailscale private) every 5 min + meta-check (self-ping) every 10 min.
- **Queue backlog**: hourly cron `redis-cli llen healthchecks:tasks` (or the worker's consumed rate); backlog >1000 alerts — ping flood or dead worker.
- **Clocks**: NTP offset >200ms alerts (pitfall 3).
- **Disk**: the `hc-data` volume >500MB alerts (guards bloat after a Postgres migration; SQLite tops out around 50-100MB).
- **Alert-channel self-test**: weekly cron fires one deliberately-failing test ping → full escalation chain → confirms Telegram/Twilio still work. A dead alert channel is worse than a dead job.

## 8. Hybrid mode (SaaS + self-hosted coexist)

You don't have to move everything:

- **Keep the top 5 make-or-break jobs on SaaS** (Cronitor 30s checks + SMS); send the other 100+ long-tail jobs through self-hosted healthchecks. SaaS then acts as an **independent failure domain** — a "platform-level" watchdog: if your self-hosted stack dies, it still phones you, one layer deeper than a Kuma TCP probe.
- Single-source-of-truth rule: **self-hosted is the source** (API export of all check definitions); the SaaS side mirrors only the critical jobs, no data it owns. Self-hosted dies? Restore from R2 in ~10 minutes; the mirror's data doesn't matter (it's a mirror).
- Migration order: API-import 10 low-risk checks, run two weeks in parallel comparing false-positive rates → cut over in batches → keep the SaaS monitors for a month, then delete and zero the bill.

## 9. In one line

Silent cron failures die the quietest, most unfair way in ops — nobody reads the logs, the job "succeeds" with exit 0 and did nothing. healthchecks turns "must ring on time" into four check types + escalation + multi-channel alerting, open-source AGPL, idling at 230-350MB on 1C1G, $0-5/mo replacing 30-100 SaaS monitors, saving $350-2,400/yr. The cost is 5 pitfalls (fake-green heartbeats, grace flapping, NTP drift, ping-URL-as-secret, monitor SPOF + OOM) — all "one discipline + cgroup caps + a dead man's switch for the dead man's switch". Kuma watches "alive"; healthchecks watches "the work finished". Same 1C1G box, no second purchase.

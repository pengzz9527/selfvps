---
title: "Self-Host Sentry on a VPS: Open-Source Error Tracking That Replaces the SaaS PAYG Bill ($5,852/yr → ~$370/yr, 16GB Floor, $0 License)"
date: 2026-12-15T10:20:00+08:00
lastmod: 2026-12-15T10:20:00+08:00
slug: vps-sentry-selfhosted-error-tracking-alternative
tags:
  - "sentry"
  - "error-monitoring"
  - "tracing"
  - "clickhouse"
  - "kafka"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-sentry-selfhosted-error-tracking-alternative/featured-en.png
description: "Sentry (server AGPL-3.0, all official SDKs MIT, 33k+ GitHub stars) on a 16GB VPS at $0 license, replacing Sentry SaaS Team: a 10-engineer team (5 backend + 2 mobile + 3 web, 300k errors + 200M spans + 2k session replays + 10GB logs per month) at 2026-11 list pricing pays $487.70/mo = $5,852/yr ($26 base + PAYG overage: 250k extra errors $61.89, 195M spans x $2/M $390, 1,950 replays x $0.00375 $7.31, 5GB logs x $0.50 $2.50; once the overage budget is exhausted SaaS drops new data and monitoring goes dark). Self-hosted OVH Advance VPS-4 (8C/16G) ≈ $324/yr + R2 backups ≈ $370/yr, 94% off. 30-minute deploy: pin getsentry/self-hosted 26.11.0 (ClickHouse pinned to 26.8.36.3), ./install.sh + docker compose up --wait (Relay → Kafka → Snuba consumers → ClickHouse + Postgres + Redis + SeaweedFS + Symbolicator, port 9000), Caddy ACME edge. 5 pitfalls (8GB is a death sentence, 16GB is the hard floor; VPS CPUs without AVX2 cannot boot the official ClickHouse 26.6+ image — check /proc/cpuinfo before you buy; single-node has no HA, remote R2 backups + a rebuild playbook are mandatory; the 'drop data over quota' problem vanishes but retention × disk remains — SENTRY_EVENT_RETENTION_DAYS=30 cuts it in half; Seer AI is SaaS-only, SAML/SCIM is tiered, and 4-week rolling releases are an ops burden). Version note: pin 26.11.0 (2026-11 release). Boundaries: ≤5k errors/mo → Developer free tier; need Seer / 99.9 SLA / SOC2 → SaaS Team/Business; 'just want to see it' rather than 'rely on it' → VictoriaMetrics + Loki is enough."
---

# Self-Host Sentry on a VPS: Open-Source Error Tracking That Replaces the SaaS PAYG Bill ($5,852/yr → ~$370/yr, 16GB Floor, $0 License)

We've already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/) (project management), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support), [AnythingLLM](/en/post/vps-anythingllm-selfhosted-glean-alternative/) (search), [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (e-signatures), [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/) (team chat), [Appsmith](/en/post/vps-appsmith-selfhosted-retool-alternative/) (internal tools), [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/) (CRM), and [Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/) (data sync) onto our own metal. One invoice still hides inside the engineering team — the one that's "most invisible" on normal days and "most critical" when something breaks: **error monitoring and distributed tracing (APM-lite)**. And its pricing model taxes harder than per-seat billing.

That invoice has three hidden taxes:

1. **PAYG (pay-as-you-go) overage billing, where the volume growth is yours to pay for** — Team at $26/mo sounds cheap, but it only includes 50k errors + 5M spans + 50 session replays + 5GB of logs; beyond that, errors bill from $0.0003625 each and spans from $2 per million. Traffic grows, the bill grows. And on the free/low tiers the behavior when you exceed quota isn't "you pay more" — **SaaS drops your data outright**: Sentry's own docs say that once your included + reserved + PAYG budget is exhausted, new data is dropped and monitoring goes silent for the rest of the cycle;
2. **Your error payloads transit a vendor's cloud** — stacks, breadcrumbs, environment vars, replay frames: they routinely carry tokens, customer phone numbers, and internal service names. Error monitoring is the most data-sensitive category of SaaS; the sovereignty boundary lives in Sentry's rack, not yours;
3. **The free Developer tier is 1 user + 5k errors** — the moment a second engineer joins you're on Team, and Team's $2/M span overage in a growth phase costs an order of magnitude more than the VPS this whole article runs on.

Today we move error monitoring onto the VPS too: **Sentry — an open-source error monitoring + tracing + session replay platform (server AGPL-3.0, every official SDK MIT, 33k+ GitHub stars), on a 16GB box at $0 license, where the PAYG concept simply does not exist and whether data is lost depends only on your disk.**

## 1. The math: what a 10-person team pays for Sentry SaaS

First, the 2026 list prices (Sentry pricing page, read 2026-11-18): since 2025 Sentry moved from "per-seat" to **flat team pricing + PAYG overage** — Team is $26/mo billed annually ($29 monthly) with unlimited users, Business is $80/mo annual ($89 monthly). Every paid tier includes a baseline volume:

| Tier | Price (annual billing) | Included volume / month | Behavior over quota |
| --- | --- | --- | --- |
| Developer | $0 | 5k errors, 5M spans, 50 replays, 5GB logs, 1 cron + 1 uptime monitor; 30-day lookback | **No PAYG — data is dropped** |
| Team | $26/mo | 50k errors, 5M spans, 50 replays, 5GB logs, 5GB metrics, 20 metric monitors; 90-day lookback | Overage: reserved volume + PAYG budget, then **data dropped** |
| Business | $80/mo | Same as Team + unlimited dashboards, SAML + SCIM (priced separately), 1,000 metric monitors | Overage rates roughly 2-3× Team |
| Enterprise | Sales | Custom | Custom |

Team-tier PAYG overage rates (2026-11, per event): errors $0.0003625 each in the 50k-100k band, $0.0002188 in 100k-500k, $0.0001875 in 500k-10M; spans $0.000002 each (i.e. $2/million); replays $0.00375 each (50-5k band); logs & metrics $0.50/GB; Seer (AI debugging agent) is a separate $40/contributor.

A typical small/mid-size engineering team: 10 engineers, 5 backend services + 2 mobile apps + 3 web frontends, full tracing at 10% sampling, monthly volume 300k errors, 200M spans, 2k session replays, 10GB logs:

| Item | Included | Overage | Monthly cost |
| --- | --- | --- | --- |
| Base (Team annual) | — | — | $26.00 |
| Errors | 50k | 250k (50k × $0.0003625 + 200k × $0.0002188) | $61.89 |
| Spans | 5M | 195M × $2/M | $390.00 |
| Session replays | 50 | 1,950 × $0.00375 | $7.31 |
| Logs | 5GB | 5GB × $0.50 | $2.50 |
| **Total** | | | **$487.70/mo = $5,852/yr** |

Two counter-intuitive details:

- **Spans are the bill's head (80% of it)**: turn on full tracing and span volume runs three orders of magnitude above errors — the "5M spans included" is effectively a token amount. Double the traffic, double the span bill; the VPS bill doesn't move;
- **Data dropping is by design, not a bug**: the SaaS overage flow is "included + reserved + PAYG budget → exhausted → drop." Your production error monitoring goes silent in the exact month you're busiest — the precise opposite of why monitoring exists.

Self-hosted accounting:

```
OVH Advance VPS-4 (8 vCPU / 16GB / 160GB SSD, ~$27/mo) ≈ $324/yr
+ R2 backups (Postgres dump + ClickHouse parts + SeaweedFS attachments) ≈ $10/yr
+ domain amortization ≈ $10/yr
= roughly $370/yr
+ $0 license (AGPL-3.0 internal use, no metering of any kind) — PAYG and data-dropping simply don't exist
```

**Sentry SaaS Team $5,852/yr → self-hosted ~$370/yr, 94% off.** And the marginal-cost logic holds: spans at 200M/mo or 2B/mo only grow disk on the VPS (ClickHouse columnar compression, typically 10-20× on spans), not a rate card. If this 16GB VPS already runs [VictoriaMetrics](/en/post/vps-victoriametrics-selfhosted-metrics-store/) or [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/), Sentry is incremental workloads on the same metal.

## 2. What Sentry is, and can it replace your SaaS

[Sentry](https://sentry.io) positions itself as "error monitoring, performance, and user feedback":

- **Event model**: SDKs catch exceptions → stack fingerprinting → issue aggregation (alerts on new issues, counts + recent users on existing ones); SDKs cover 20+ platforms (JS/Python/Go/Java/Ruby/Rust/Flutter/React Native/.NET ...) and they're all **MIT-licensed** — you migrate by swapping the DSN, zero code changes;
- **Distributed tracing (OpenTelemetry-aligned)**: spans aggregated by trace — flame/waterfall views, slow-request distributions, release health;
- **Session replay**: web user-interaction recordings for the "user says it doesn't reproduce" bug class;
- **Self-hosted architecture**: Relay (Rust ingest gateway) → Kafka → Snuba consumers (Rust) → **ClickHouse** (columnar store for events/spans); Postgres + PgBouncer (project/org/issue metadata); Redis (caching + rate limiting); Symbolicator (symbolication); SeaweedFS (S3-compatible, attachments & profile buckets) — **all OSS, one docker compose bring-up**;
- **Retention**: `SENTRY_EVENT_RETENTION_DAYS` is yours to set (default 90 days; SaaS free tier is 30-day lookback, paid 90 days + sampled extended retention only on Business).

**The license is the part commercial readers must read**: the Sentry server is **AGPL-3.0**; the SDKs are MIT. AGPL's only constraint relevant to "hosted SaaS business" is: **you may not sell Sentry itself as a competing hosted service** (running "Sentry Cloud" for customers requires a commercial license from Sentry). Internal use on your own VPS/K8s is friction-free and non-viral — the same posture as Airbyte (ELv2) from the previous installment.

Resource requirements (official self-hosted docs, 2026): minimum **4 vCPU / 16GB RAM + 16GB swap / 20GB disk**, 32GB recommended; Docker Compose v2; on x86-64 hosts the official ClickHouse 26.6+ image **must** run on CPUs with the full x86-64-v3 feature set (including AVX2). Note: this is the second-heaviest application in the whole series (after Airbyte's kind-in-Docker) — most posts here run 2C4G; Sentry needs 16GB, and the reason is in pitfall 1 below.

Version / pricing tier comparison (2026, Sentry pricing page + official self-hosted docs):

| Tier | Price | Key traits |
| --- | --- | --- |
| **Self-hosted Sentry (AGPL)** | $0 | Full OSS feature set (errors/tracing/replay/symbolication/metrics), you operate it, no PAYG, no data dropping |
| Sentry SaaS Developer | $0 | 1 user, 5k errors/mo, 30-day lookback; **over quota = drop** |
| Sentry SaaS Team | $26/mo annual | Unlimited users, 50k errors + 5M spans included, PAYG beyond; drops when budget exhausted |
| Sentry SaaS Business | $80/mo annual | SAML + SCIM, 1,000 metric monitors, overage 2-3× Team |
| Sentry SaaS Enterprise | Sales | Custom volume, TAM |

One-line judgment: **standard error + tracing scenarios (dozens of projects, millions-to-hundreds-of-millions of spans) are fully covered by self-hosting at zero marginal cost; if you need Seer's AI auto-triage (SaaS-only), a 99.9 SLA, SOC2 reports, or vendor on-call, take SaaS Team/Business — instead of being taxed by PAYG rate cards.**

## 3. 30-minute deploy: 16GB VPS + self-hosted 26.11.0

### 3.1 Machine prep

OVH Advance VPS-4 (8 vCPU / 16GB / 160GB, ~$27/mo) or any 16GB-class box (Hetzner CCX13 etc.). **One command before you buy: `grep -o avx2 /proc/cpuinfo | head -1`** — CPUs without AVX2 (older Xeon E5-26xx v1/v2, some shared-vCPU plans) cannot boot the official ClickHouse image (pitfall 2). Directory `/opt/self-hosted`; 20GB disk at minimum for images + data (90-day retention at high volume needs 100GB+, see pitfall 3). **Do not co-locate other big workloads** — 16GB is the hard floor for the whole series, with zero headroom.

### 3.2 Install (pin version 26.11.0)

```bash
git clone --depth 1 --branch 26.11.0 https://github.com/getsentry/self-hosted /opt/self-hosted
cd /opt/self-hosted
./install.sh                        # generates .env (random secret key + superuser credentials); image build ~15-30 min
docker compose up --wait            # returns only after all service healthchecks pass
# open http://127.0.0.1:9000 in a browser
```

First login → create organization → add project (pick platform: JavaScript / Python / Android / iOS …) → grab the project DSN.

### 3.3 Loopback reverse proxy (Caddy edge, the series standard)

The frontend serves on the internal nginx **9000**. Production posture: bind loopback + Caddy ACME auto-certs:

```
sentry.example.com {
    reverse_proxy 127.0.0.1:9000
}
```

Zero SDK changes: `SENTRY_DSN=https://<public key>@sentry.example.com/<project-id>` — the wire protocol is identical to SaaS (Relay is the same ingest layer SaaS runs). Mobile symbolication (DSYM / proguard maps) still uploads through the SDK endpoints; symbols land in SeaweedFS.

### 3.4 16GB tuning (two mandatory moves)

**16GB of swap** (the official minimum is explicitly 16GB RAM + 16GB swap — Kafka/ClickHouse spikes are better served by swap than by OOM):

```bash
fallocate -l 16G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

**Halve retention** (20GB of disk fits the install but not 90 days of high volume): set `SENTRY_EVENT_RETENTION_DAYS=30` in `.env` — 30 days buys back 2/3 of the disk, events are physically purged after the window; for 90 days, go 100GB+ disk or tier cold data to [R2](/en/post/cloudflare-r2-zero-egress/).

## 4. Monitoring + backup, the three-piece set

Watch the watchers (series posture: liveness of the monitoring system itself goes to Uptime Kuma, not Sentry monitoring Sentry in a loop):

**Three alerts**:

| Alert | Rule |
| --- | --- |
| Kuma HTTP | `https://sentry.example.com/` == 200, alert after 2 consecutive failures (9000 nginx up ≠ whole stack up — `/api/health` is sharper) |
| Disk | `/opt/self-hosted/data` (ClickHouse parts + SeaweedFS) > 80% critical (retention × span volume is the dominant variable; it grows faster than intuition) |
| Healthchecks dead-letter | nightly backup job pings when done; no ping for 26h = alert (backup failure ≠ platform failure; the dead-letter must be independent) |

**Nightly backups** (restic → R2, $0 egress. Postgres is the crown jewels: projects, DSNs, issue metadata. ClickHouse is the event body. SeaweedFS holds attachments & symbols):

```bash
# Postgres (metadata)
docker compose -f /opt/self-hosted/docker-compose.yml exec postgres \
  pg_dump -Fc -U postgres sentry > /opt/self-hosted-backup/pg_$(date +%Y%m%d).dump
# ClickHouse data dir + SeaweedFS (parts are append-only; file-level backup is safe in practice — use the clickhouse-backup tool for strict logical snapshots)
restic backup /opt/self-hosted-backup /opt/self-hosted/data/clickhouse /opt/self-hosted/data/seaweedfs
```

**Monthly restore drill** (clean 16GB box): `./install.sh` → `pg_restore` metadata → restic-restore CH/SeaweedFS → `docker compose up` → send a test event → confirm aggregation and DSN in the UI. Single-node means no HA (pitfall 4); this playbook *is* your HA.

## 5. Five pitfalls

1. **8GB is a death sentence; 16GB is the hard floor; 32GB is the comfort zone.** Relay + Kafka + ClickHouse + Snuba + Postgres + Redis + Memcached + Symbolicator + SeaweedFS all resident — 6-8GB at idle, and a release-day error spike makes Kafka/CH eat memory together. On an 8GB box the symptom is "stable until the first incident, then OOM kill → consumer gap → silent error loss." This is the second-heaviest app in the series — read this before you pick a tier; if budget allows, 32GB makes ClickHouse query latency a class better.
2. **A VPS without AVX2 cannot boot ClickHouse.** The official ClickHouse 26.6+ image hard-requires the x86-64-v3 instruction set (incl. AVX2); older Xeon E5-26xx v1/v2 and some shared-vCPU SKUs are v2 — the container crashes on start. `grep -o avx2 /proc/cpuinfo` in one second before buying/migrating. On ARM64 (Ryzen embedded, Apple Silicon) set `DOCKER_PLATFORM=linux/arm64` and rebuild.
3. **The "drop data over quota" problem is gone; retention × disk is not.** Self-hosting kills the rate card, not the physics: 200M spans/mo × 90 days ≈ 50-100GB compressed in ClickHouse (10-20× compression, floating with span attribute cardinality). The 20GB base disk only covers "installed + low-volume × 90 days." Countermeasures: `SENTRY_EVENT_RETENTION_DAYS=30`, drop tracing sampling from 10% to 2%, and plan disk as `daily spans × retention days`; the official disk check is `iowait` above 10% of CPU time = the disk can't keep up.
4. **Single-node = no HA; remote backups + a rebuild playbook are mandatory.** Kafka/ClickHouse/Postgres are all single-node; the docs explicitly decline to advise on cluster scaling. VPS down = the whole team blind for hours. The only correct answer: R2 offsite (section 4) + a 30-minute rebuild (install.sh is idempotent + pg_restore + restic restore). External liveness via [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) and dead-letters via [Healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/) cover "the monitor itself is down."
5. **Feature gaps + release cadence.** Seer, the AI debugging agent (reads stacks and proposes fixes, $40/contributor), is SaaS-only. SAML/SCIM sits in the Business tier (self-hosted SAML works; SCIM doesn't). 4-week rolling releases mean upgrades are `git` to a new tag + `./upgrade.sh` + a migration window — don't do it before a holiday. If the team leans on AI triage hard, keep a free Developer-tier SaaS account as a fallback and split DSNS across both.

## 6. Version note

Pin **26.11.0** (2026-11 release; ClickHouse base pinned to 26.8.36.3; requires Docker Compose v2 + x86-64-v3 CPU). Upgrade = back up PG/CH → `git fetch --tags` to the new tag → `./upgrade.sh`; keep the previous tag for 7 days for rollback. Releases land roughly every 4 weeks — read the GitHub changelog before upgrading (Snuba/ClickHouse schema changes are the main risk) and skip a cycle if you see breaking changes.

## 7. Boundaries: when to stay on SaaS

- **≤5k errors/mo, 1-2 developers** → the free Developer tier covers it (5M spans, 30-day lookback), and a 16GB VPS costs more than the SaaS — same logic as Fivetran Free: don't move until the volume justifies it;
- **Need Seer AI triage / 99.9 SLA / SOC2 / vendor on-call** → SaaS Team/Business, or self-host + SaaS dual-rail with a fallback account — self-hosting buys back PAYG and data sovereignty, not an SLA;
- **High volume but <3 people to operate it, and the VPS can't be watched 7×24** → the savings are half money and half ops burden (upgrades, CH tuning, single-node failures) — compute the total cost before deciding;
- **"Just want to see it" rather than "rely on it"** (no alerting, no release health, no on-call integration) → a lighter stack suffices: [VictoriaMetrics](/en/post/vps-victoriametrics-selfhosted-metrics-store/) (metrics) + [Loki](/en/post/loki-promtail-grafana-log-aggregation/) (logs) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) (liveness) all on 2C4G; move to Sentry when error monitoring becomes something you actually depend on.

Error monitoring is the "most data-sensitive, fastest-growing bill" category of SaaS — every tightening of the PAYG rate card is proof it taxes harder than per-seat. Moving it home gives you $5,852 → $370, plus stacks, breadcrumbs, and replay frames that never live in someone else's rack again.

---
title: "$3,240/yr → ~$480/yr: Self-Host PostHog on a VPS — Open-Source Product Analytics That Replaces Mixpanel/Amplitude Per-Event Billing, Event Streams + Session Replay + Feature Flags + A/B Tests All Yours"
date: 2026-12-21T10:20:00+08:00
lastmod: 2026-12-21T10:20:00+08:00
slug: vps-posthog-selfhosted-product-analytics-alternative
tags:
  - "posthog"
  - "product-analytics"
  - "session-replay"
  - "feature-flags"
  - "ab-testing"
  - "selfhosted"
  - "docker"
  - "clickhouse"
draft: false
image: /images/posts/vps-posthog-selfhosted-product-analytics-alternative/featured-en.png
description: "PostHog (PostHog/posthog, core MIT-licensed, ~35-container 'hobby' stack, deployed 2026-12-21 via the official deploy-hobby script + latest image, no tagged releases and no CVEs) is an open-source product-analytics suite: event funnels / retention / paths / cohorts (event streams on ClickHouse, raw SQL over events) + session replay + feature flags + A/B experiments + surveys (Formbricks-based) + error tracking + a data warehouse. On a 4C16G VPS at ~$40/mo ($480/yr) it replaces Mixpanel Growth (3M events/mo, $270/mo annual = $3,240/yr), Amplitude Plus (3M events/mo ~= $900/yr) and PostHog Cloud with identified events (~$4,224/yr), saving 47-89%, with cost fully decoupled from event volume. Official hobby guidance is ~100k events/month; a 16GB box idles at 15GB+, so size 32GB for 1M+ events/month. Five pitfalls (no version numbers / no CVEs - back up Postgres + ClickHouse before upgrades; memory is the hard constraint, OOM takes ClickHouse down first; the 100k-events/month guidance is a ceiling, don't promise SLAs; replay makes you the data controller - mask sensitive inputs; two data stores - backing up only one loses half the system). Boundaries: <=1M events/month -> Mixpanel/PostHog Free (Amplitude Free covers 2M), skip the service; need DPA/SSO/SLA -> stay on SaaS; >20M events/month -> Mixpanel Enterprise / Amplitude Growth quotes."
---

# $3,240/yr → ~$480/yr: Self-Host PostHog on a VPS — Open-Source Product Analytics That Replaces Mixpanel/Amplitude Per-Event Billing, Event Streams + Session Replay + Feature Flags + A/B Tests All Yours

This series has already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/)'s meeting scheduling, [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/)'s team wiki, [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/)'s project management, [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/)'s local inference, [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/)'s customer support, [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/)'s e-signatures, [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/)'s team IM, [Appsmith](/en/post/vps-appsmith-selfhosted-retool-alternative/)'s internal tooling, [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/)'s CRM, [Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/)'s data sync, [Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/)'s error tracking, [Postiz](/en/post/vps-postiz-selfhosted-social-scheduler-alternative/)'s social scheduling, [Lago](/en/post/vps-lago-selfhosted-usage-billing-alternative/)'s usage billing, and [Fider](/en/post/vps-fider-selfhosted-feedback-roadmap-alternative/)'s user feedback and roadmap voting into our own rack. One bill still hides inside the growth team, taxed in the cleanest way possible — **per event**: every pageview, click, signup and payment is metered. Mixpanel's free tier covers 1M events/month, then Growth pricing kicks in ($100/mo at 1.5M, $270/mo at 3M, annual billing); Amplitude's free tier covers 2M events/month, with 10M events/month at $576/mo annual; even PostHog's own cloud bills per-event tiers. This post does the math first, then puts the entire "event streams + replay + flags + experiments" capability on your own 4C16G VPS for $0 license cost with open-source PostHog.

## 1. The math: a 5-person team + 3M events/month on SaaS

Scenario: a 5-person product team running one SaaS, **3M events/month (~100k events/day), 20k MAU**. December 2026 list prices:

| Option | List price | Annualized |
|------|------|------|
| Mixpanel Growth | 3M events/mo tier, $270/mo annual | **$3,240** |
| Mixpanel Free | $0 (cap of 1M events/mo) | >1M forces Growth |
| Amplitude Plus | 3M events/mo ≈ $900/yr (vendor annual chart) | **$900** |
| PostHog Cloud (identified events) | 3M ≈ $352/mo (1M free + 1M×$198 + 1M×$69.7) | **$4,224** (anonymous-event basis ≈ $1,012/yr) |
| PostHog self-hosted | 4C16G VPS ≈ $40/mo + domain/SSL $0 | **~$480** |

Key numbers:

- **Mixpanel tiers by event volume**: 1M/mo free → Growth $100/mo @1.5M → $185/mo @2M → $270/mo @3M → $438/mo @5M → $840/mo @10M → $1,635/mo @20M (all annual-billing prices; monthly billing costs ~40% more; above 20M is Enterprise, quote-only). The more events you send, the pricier the tier. No "buyout" exists.
- **Amplitude's free tier is the most generous (2M events/mo)**, but Plus is a stepped, quasi-quoted ladder: 10M events/mo at $576/mo annual ($720/mo monthly billing); above 70M events/mo or 700k MTUs it becomes Growth, custom-priced — small and mid-size teams essentially never see a price.
- **PostHog Cloud is also per-event (but no seat fees)**: first 1M/mo free; then $50/M (1–2M) and $34.3/M (2–15M) for anonymous events; enabling "identified events" (person profiles) adds $198/M (1–2M) and $69.7/M (2–15M). Product analytics practically always identifies users, so at 3M events/mo that's ≈ $352/mo.
- **PostHog self-hosted**: VPS $480/yr, license permanently $0 (core is MIT). **85% saving vs Mixpanel**, **47% vs Amplitude Plus**, **89% vs PostHog Cloud (identified basis)** — and cost is **fully decoupled** from event volume: 3M events/mo and 5M events/mo, same bill.

## 2. What PostHog is, and whether it can replace

PostHog ([PostHog/posthog](https://github.com/PostHog/posthog), YC S20, open-sourced 2020, core **MIT**-licensed, `ee/` enterprise directory separately licensed) is a "product analytics all-in-one":

- **Event analytics**: funnels / retention / paths / cohorts / dashboards; event streams live in ClickHouse, and you can run raw SQL against events
- **Session replay**: web + mobile recording of what users actually did, indexed for search with Elasticsearch
- **Feature flags**: percentage rollouts, remote config — no hard request cap when self-hosted
- **Experiments (A/B tests)**: hypothesis setup + automatic significance, wired into flags
- **Surveys**: in-product surveys (Formbricks-based, acquired by PostHog in 2023)
- **Error tracking + logs**: exception capture, correlated with session replays
- **Data warehouse**: SQL over your event data, exports, REST API + webhooks

Mixpanel's core (events / funnels / retention / flags / replay) and Amplitude's core (events / cohorts / behavior analysis) are fully covered by self-hosted PostHog; what SaaS adds on top — vendor DPAs, SSO, SLAs, AI agents, data-pipeline add-ons — is not needed in a self-hosted setup. The part worth calling out: **session replay is the most valuable piece** — Mixpanel/Amplitude meter replay tightly (free tiers are in the ~10k recordings/month range), while self-hosted PostHog has no hard cap on replays: you record as many events as you send.

## 3. 30-minute deploy: 4C16G VPS + the official deploy-hobby script

### 3.1 Machine prep

- 4 vCPU / 16 GB / 30GB+ disk VPS (the official docs size: 4C16G; go 32GB for 1M+ events/month), **Ubuntu 24.04/26.04** (the installer is Ubuntu-only)
- Docker Engine + Compose v2 plugin
- DNS A record `analytics.yourdomain.com` → VPS IP, ports 80/443 open (the stack bundles Caddy with automatic ACME — zero certificate management)

### 3.2 Install (pin the commit)

PostHog **publishes no tags**: everything ships continuously from `master` into the `latest` image — no version numbers, no CVE bulletins, and the official disclaimer reads "no customer support, no guarantees". Production deployments must pin a specific commit:

```bash
# 1. Official one-liner (interactive: version + domain)
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/posthog/posthog/HEAD/bin/deploy-hobby)"

# 2. Production-recommended: pin the commit, non-interactive
curl -fsSL https://raw.githubusercontent.com/posthog/posthog/HEAD/bin/deploy-hobby -o deploy-hobby
git clone https://github.com/PostHog/posthog /tmp/ph && cd /tmp/ph
SHA=$(git rev-parse HEAD)   # record this SHA in your deploy notes
bash deploy-hobby $SHA analytics.yourdomain.com
# Also record the image digest: docker image inspect posthog/posthog:latest
```

The script writes a ~35-service compose stack to `~/posthog-hobby/` and boots it in one go: Django web/worker, ClickHouse (event streams), PostgreSQL (accounts / flags / dashboard definitions), Redis, Redpanda (Kafka-compatible queue), Elasticsearch (replay search), Temporal (job orchestration), MinIO/SeaweedFS (recording storage), headless Chromium (chart export), Caddy (80/443 edge). Measured on a 16GB box: **15GB+ RAM used at idle** — 8GB is only the installer's floor, never a production size.

### 3.3 Edge and verification

The hobby stack ships its own Caddy edge (80/443 direct, automatic ACME), so no extra reverse proxy is required; if the machine already has a shared Caddy/ACME entrypoint, disable the bundled one and hand 80/443 to the outer layer.

Four-step verification:

1. `curl -I https://analytics.yourdomain.com` → 200
2. First visit → create the organization and account (**the first registered account is the admin**)
3. New project → copy the snippet onto a test page → live events show up under `/-/events`
4. Create a flag under `/flags`, run an A/B under `/experiments`, open a recording under `/replay`

Product-side snippet (self-hosted: your own domain, not app.posthog.com):

```html
<script src="https://analytics.yourdomain.com/static/dist/array.js" defer></script>
<script>
  arrayJs.init('phc_<your-project-api-key>', {
    apiHost: 'https://analytics.yourdomain.com',
    personProfileFromId: true,   // attach events to identified users
  });
</script>
```

## 4. Monitoring + backup three-piece set (series standard)

```bash
# 1. Uptime Kuma external probe: target https://analytics.yourdomain.com, expect 200, 60s interval, alert after 3 consecutive failures
# 2. Container health: the web service exposes /healthz (hobby compose wires a healthcheck)
# 3. Data-plane health: pg_isready + clickhouse-client ping (ClickHouse is the only store for events)
```

Backup (**two data stores, the big one is ClickHouse**):

```bash
# /etc/cron.daily/posthog-backup
# Postgres: accounts / flags / dashboard definitions (tens to hundreds of MB)
pg_dumpall -Fc -U postgres -f /var/backups/posthog/pg-$(date +%F).dump
# ClickHouse: all event streams (hundreds of MB to TB-scale, the big one; confirm volume names with docker volume ls)
docker run --rm -v posthog_clickhouse-backup:/backups \
  clickhouse-community/clickhouse-backup create daily --clean
# Recordings (SeaweedFS/MinIO volume) + config dirs go to rclone as well
rclone copy /var/backups/posthog/ r2:backups/posthog/
# Keep 4 weekly + 12 monthly generations locally; R2 lifecycle rules delete the rest
```

Restore drill: fresh machine with the same layout → `clickhouse-backup restore` + `pg_restore` → verify dashboard definitions / total event counts / flag states match production. **Quarterly**, not "when it breaks".

## 5. Five pitfalls

1. **No version numbers, no CVEs, no SLA.** The official position: self-hosting is "for hobbyists". Upgrades = pull the new image + auto-migrations, some of which are irreversible. Upgrade flow: full `pg_dumpall` + ClickHouse backup → read the changelog → verify on a test instance → roll production to the new commit. Record the commit SHA + image digest at deploy time so you can roll back; never run bare `latest` in production.
2. **Memory is the first hard constraint.** 35+ containers share one machine: Redpanda alone reserves ~3GB, Elasticsearch sits at a fixed 256–512MB, and a 16GB box measures 15GB+ at idle. Under load, an 8GB machine OOMs fast, and **the first thing that dies is ClickHouse** (every event query times out = analytics stops). 16GB is the floor; size 32GB at 1M+ events/month; cap individual containers with `deploy.resources.limits.memory` where needed.
3. **The official guidance is ~100k events/month.** The hobby single-node stack "is unlikely to scale past a couple of 100ks events without significant effort"; beyond that means splitting ClickHouse / Redpanda into separate clusters — a scaling project, not a checkbox. So the honest use case is "1M–3M events/month, no per-event metering, data on your own machines" — not "self-hosted handles more traffic". Don't promise SLAs to customers; oncall is you.
4. **The moment replay is on, you are the data controller.** Session replay records URLs + keystrokes; with SaaS that compliance burden sat under the vendor's DPA, but self-hosted, GDPR / local data-residency rules are fully on you. Set replay retention (not unlimited by default); mask sensitive inputs in the SDK (`maskTextFields`), ignore sensitive selectors in the capture config, and disable capture entirely on password / payment / health-data pages.
5. **Two data stores — miss one and you lose half.** Postgres holds application state (accounts / flags / dashboards), ClickHouse holds event state (the entire analytics history). Backing up only Postgres means the app boots but the history is gone; only ClickHouse means events exist but accounts and dashboards don't. Check `docker volume ls` for the exact volume names and ship Postgres + ClickHouse + recordings all to R2 — the last mile of data sovereignty is "the data is really on your machines, and restorable".

## 6. Version note

Pinned `deploy-hobby` + commit $SHA (recorded 2026-12-21) + the `posthog/posthog:latest` image; 4C16G Ubuntu 24.04 measured: ~15GB RAM idle, ~30GB disk. Licensing: core **MIT** (the `ee/` directory is separately licensed; enterprise features live under `ee/`); want 100% FOSS? Use [PostHog/posthog-foss](https://github.com/PostHog/posthog-foss), the stripped-down mirror. The official disclaimer verbatim: self-hosted is "made for hobbyists, MIT licensed, provided without guarantee, no customer support" — upgrades always track `latest`, and the first place you look when something breaks is your own backup.

## 7. Boundaries: when to stay on SaaS

- **≤1M events/month** → Mixpanel Free / PostHog Cloud Free (both cap at 1M/mo); **Amplitude Free covers 2M/mo** → $0, no need to boot a 35-container stack.
- **Need vendor DPA / SSO(SAML) / SLA / audit logs** → Amplitude Plus / Mixpanel Enterprise / PostHog Cloud; the self-hosted version has no SLA, oncall is you.
- **>3–5M events/month** → beyond the hobby single-node ceiling: either split ClickHouse + Redpanda into a scaling architecture, or stay on SaaS (Mixpanel Growth annual, Amplitude Plus tiers, or PostHog Cloud — ~$12,960/yr at 10M identified events/mo).
- **Want AI agents / data pipelines / multi-touch attribution add-ons** → SaaS add-ons; the self-hosted capability set ends at events / replay / flags / experiments / surveys / SQL.

Next post: the series keeps moving "per-event metering" SaaS bills into the self-hosted rack.

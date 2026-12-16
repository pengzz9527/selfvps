---
title: "Self-Host Postiz on a VPS: Open-Source Social Scheduler That Replaces Buffer/Hootsuite/Later ($2,160/yr → ~$70/yr, $0 Per-Channel, $0 Approval Workflows)"
date: 2026-12-16T10:20:00+08:00
lastmod: 2026-12-16T10:20:00+08:00
slug: vps-postiz-selfhosted-social-scheduler-alternative
tags:
  - "postiz"
  - "social-media"
  - "scheduler"
  - "selfhosted"
  - "docker"
  - "temporal"
draft: false
image: /images/posts/vps-postiz-selfhosted-social-scheduler-alternative/featured-en.png
description: "Postiz (Gitroom's AGPL-3.0 open-source social-media scheduler; the self-hosted build has no feature limitations compared to cloud — official docs wording) on a 2C4G VPS at $0 license, replacing Buffer/Hootsuite/Later: a 1-brand operator + 2 collaborators, 18 social accounts (3 brands x 6 platforms), 200 posts/month at 2026-11 list prices = Buffer Team 18 channels x $10 = $2,160/yr; Hootsuite Standard 3 seats x $99 = $3,564/yr (the 19th account forces Professional at $199/seat); Later annual billing $52.50/mo = $630/yr. Self-hosted 2C4G VPS ~ $70/yr, 93-98% off. 30-minute deploy: pin gitroomhq/postiz-docker-compose + postiz-app v2.25.3 (Temporal 1.28.1 + ES 7.17.27 + dual Postgres, port 4007 loopback + Caddy ACME edge). 5 pitfalls (stock compose ships port 4007 public + open registration = free multi-tenant SaaS; Temporal is the heartbeat of the schedule queue, miss the second Postgres in backups and the pending queue goes amnesia; RUN_CRON lives inside the container, stop it and posting silently pauses; :latest couples with Temporal/UI/ES versions; unbounded local media growth wedges a 20GB disk). Version note: pin postiz-app v2.25.3 (2026-10-24). Boundaries: <=3 channels + 10 queued posts -> Buffer Free; need SSO/SLA/audit -> Hootsuite Advanced/Enterprise; >50-brand agency -> commercial Postiz or managed. Ad buying is native-console only, anywhere."
---

# Self-Host Postiz on a VPS: Open-Source Social Scheduler That Replaces Buffer/Hootsuite/Later ($2,160/yr → ~$70/yr, $0 Per-Channel, $0 Approval Workflows)

We've already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/) (project management), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support), [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (e-signatures), [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/) (team chat), [Appsmith](/en/post/vps-appsmith-selfhosted-retool-alternative/) (internal tools), [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/) (CRM), [Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/) (data sync), and [Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/) (error tracking) onto our own metal. One invoice still hides inside the marketing/growth team — the one that's "most unremarkable" on normal days and "most painful" when you try to cut it: **social media scheduling and multi-platform distribution (the social-media scheduler)**. And its pricing model taxes harder than per-seat billing.

That invoice has three hidden taxes:

1. **Per-channel / per-set / per-seat billing: add one platform, the bill grows** — Buffer bills per channel ($5–10/channel/mo, annual prices), Later bills per social set (an 8-platform bundle, $18.75–82.50/mo), Hootsuite bills per user seat ($99–399/seat/mo, annual prices). 18 accounts on Buffer Team = 18 × $10 = $180/mo; add one TikTok account and it's +$10/mo, forever;
2. **Approval workflows and permissions are a paywall behind a paywall** — Buffer's approval workflows need the Team tier ($10/channel floor), Hootsuite's post approvals need Advanced ($399/seat/mo), Later's approvals start at Growth. A third teammate costs money, and getting approval on content costs more money — **the feature doesn't change, the bill does**;
3. **Your all-platform OAuth tokens and audience data live in a vendor's rack** — long-lived tokens for X/LinkedIn/Facebook/Instagram, follower lists, engagement data, link clicks all transit the vendor's cloud. A scheduler looks lightweight, but it's actually the central custodian of your company's entire social footprint; the sovereignty boundary lives in their rack, not yours.

Today we move social scheduling onto the VPS too: **Postiz — an open-source social-media scheduling + multi-platform distribution platform from Gitroom (AGPL-3.0, the self-hosted build has no feature limitations compared to the cloud version — the official docs' own words), on a 2C4G box at $0 license, where the per-channel and per-seat concepts simply do not exist, and whether a scheduled post actually fires depends only on your own Temporal queue.**

## 1. The math: 18 accounts × 3 people on SaaS

First, the 2026 list prices (vendor pricing pages, read 2026-11-25, USD, annual billing):

| Tool | Billing unit | Price | 18 accounts + 3 people, per year |
| --- | --- | --- | --- |
| Buffer Essentials | Per channel | $5/channel/mo | 18 × $5 = $90/mo = **$1,080/yr** (no approval workflows) |
| Buffer Team | Per channel | $10/channel/mo | 18 × $10 = $180/mo = **$2,160/yr** (unlimited users + approvals) |
| Later Growth | Per set (8 platforms) | $37.50 + $11.25/set + $3.75/user | 3 sets + 3 users = **$630/yr** (annual billing; 30/180 posts-per-platform caps) |
| Hootsuite Standard | Per seat | $99/user/mo | 3 × $99 = $356/mo = **$3,564/yr** (10 accounts per seat; approvals need Advanced $399/seat = **$4,788/yr**) |

Note Hootsuite's "11th-account cliff": Standard covers 10 social accounts per seat, so one person managing 11 accounts jumps from $99 to $299/mo (Professional). Split 18 accounts across three seats and it just fits — but every added brand or account means either splitting seats or upgrading to Professional across the board.

The self-hosted ledger (same 2C4G spec): a Hetzner CX22 (~$5/mo) ≈ **$60/yr** + ~$10/yr of R2 backups ≈ **$70/yr**; riding on an existing 4C8G box costs **$0 marginal**. Against the table above: **93% off** Buffer Team, **97% off** Hootsuite Standard, **89% off** Later — with no caps on account count, post volume, or approval nodes.

## 2. What Postiz is, and whether it substitutes

Postiz is Gitroom's open-source social-media scheduler; the core is a **Next.js frontend + NestJS backend + Temporal workflow engine**: content calendar, scheduled publishing, and cross-platform distribution all running on your own hardware. The official self-host docs state plainly that the self-hosted build has **no feature limitations** — the per-channel / per-seat tiers that define the cloud version simply don't exist in self-hosted mode.

Networks it covers (from the compose env-var list): X, LinkedIn, Facebook/Instagram, YouTube, TikTok, Pinterest, Reddit, GitHub, Discord, Slack, Mastodon, Threads, Beehiiv, Dribbble — **14+ native integrations, plus REST API + webhooks + Zapier** for private channels.

Team-side features: brand/group multi-account management, roles and approval workflows (manager approves → publish; the most expensive feature in the SaaS world, free here), a visual calendar (weekly/monthly view across all platforms), optional AI copy (bring your own OpenAI key, or skip it), and a media library.

**What it does NOT replace**: ad buying (Meta/TikTok Ads Manager budget bidding is excluded from every scheduler, self-hosted or SaaS); deep attribution reporting (Hootsuite-Advanced-grade cross-channel ROI reports and audience insights — Postiz has basic engagement stats only); and platform-review capabilities (TikTok API applications and Meta app review are on you). The one-line positioning: **scheduling, distribution, and team workflows self-hosted; ad buying stays in the native consoles.**

## 3. 30-minute deploy: 2C4G VPS + postiz-docker-compose (pinned v2.25.3)

### 3.1 Machine prep

- **2C4G with 20GB disk as the floor** (official minimum 2C4G/20GB; multiple users + active scheduled workflows want 4GB+, our series rule: RAM before cores);
- Docker + Compose v2; the official compose was tested on a 2GB/2vCPU Ubuntu VM (single user, occasional posting), 4C8G for comfortable production.

### 3.2 Install (pinned to v2.25.3)

```bash
# Official repo (do NOT copy a snapshot from a blog — the service list drifts between releases)
git clone https://github.com/gitroomhq/postiz-docker-compose && cd postiz-docker-compose

# 1) Pin the app image: latest -> v2.25.3
sed -i 's|ghcr.io/gitroomhq/postiz-app:latest|ghcr.io/gitroomhq/postiz-app:v2.25.3|' docker-compose.yaml

# 2) Edit env (postiz service environment in docker-compose.yaml):
#    MAIN_URL/FRONTEND_URL = https://postiz.yourdomain.com
#    NEXT_PUBLIC_BACKEND_URL = https://postiz.yourdomain.com/api
#    JWT_SECRET = $(openssl rand -hex 32)   # treat it like a private key, not the example "random string"
#    RUN_CRON stays "true" (the posting cron runs inside this container)
# 3) Port lockdown: ports "4007:5000" -> "127.0.0.1:4007:5000"
# 4) Leave DISABLE_REGISTRATION "false" for now, flip to "true" after your first user (pitfall 1)

docker compose up -d
# Browser: http://127.0.0.1:4007 -> register first user -> Settings -> connect X/LinkedIn/Facebook OAuth
```

Boot order is enforced by compose healthchecks: postiz only starts after postiz-postgres / postiz-redis / temporal are all healthy; the first `up` takes 2–3 minutes (Temporal initializes).

### 3.3 Loopback reverse proxy (Caddy edge, our series standard)

```
postiz.yourdomain.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:4007
}
```

ACME certs are automatic. Only Caddy faces the internet; temporal-ui (127.0.0.1:8080) and Temporal itself (127.0.0.1:7233) are already loopback-bound in the official compose — **leave them that way, don't "conveniently" add public mappings.**

### 3.4 2C4G tuning (two things, mandatory)

1. **Elasticsearch is capped at 256MB heap** in the compose (`ES_JAVA_OPTS=-Xms256m -Xmx256m`; Temporal uses ES for history search) — don't "helpfully" raise it; on 4GB of RAM, 256MB leaves headroom for PG + Redis + Next.js;
2. **`RUN_CRON: "true"` + `restart: always` is the heartbeat of the schedule system**: scheduled publishing is not a database alarm — it's an in-container cron firing Temporal workflows. If the container is gone, the schedule silently stops (pitfall 3). Neither setting is optional.

## 4. Monitoring + backup trio

1. **Kuma, two probes**: `https://postiz.yourdomain.com/` (HTTP 200) + on-host `http://127.0.0.1:8080/healthz` (temporal-ui health = a health check on the scheduling engine itself);
2. **Disk**: the five volumes under `/opt/postiz` (postgres, redis, temporal-postgres, temporal-elasticsearch, uploads) alert at >80% combined — uploads' video assets are the main growth driver (pitfall 5);
3. **Healthchecks dead-man 26h**: the backup cron pings `https://hc-ping.com/check/<uuid>` after every success.

Nightly backup (restic → R2, $0 egress):

```bash
# Both Postgres instances (app metadata + Temporal workflow history — neither is optional, pitfall 2)
docker compose exec postiz-postgres  pg_dumpall -Fc -U postiz-user  > /opt/backup/postiz-all.dump
docker compose exec temporal-postgresql pg_dumpall -Fc -U temporal > /opt/backup/temporal-all.dump
# Media + config (uploads is a named volume; tar it out from inside the container)
docker compose exec postiz tar czf - -C /uploads . > /opt/backup/uploads.tgz
docker save ghcr.io/gitroomhq/postiz-app:v2.25.3 -o /opt/backup/postiz-app.tar
# restic everything to R2; monthly 5433 clean-restore drill: pg_restore both + start containers + verify one pending task is visible in the calendar
```

## 5. Five pitfalls

1. **The stock compose ships public + open registration**: port `4007` maps to the world by default and `DISABLE_REGISTRATION: "false"` lets strangers sign up. Skip the lockdown and the flip, and your scheduler is a free multi-tenant SaaS plus a spam farm on day two (the Nth variant of this series' classic pitfall — except Postiz sits next to 14 platforms' OAuth grants: a stranger registers, connects their X account, and your token pool is compromised). Lockdown: loopback + Caddy + `DISABLE_REGISTRATION: "true"` the moment your first user exists.
2. **Temporal is the heartbeat; miss the second Postgres in backups and the pending queue goes amnesia**: scheduled posts run as Temporal workflows, and their history + pending queue live in **temporal-postgres — a second, separate Postgres instance**. Backing up only `postiz-postgres` means that after a restore your calendar is blank and hundreds of pending posts simply vanished, while your Kuma web probe still shows green. Nightly `pg_dumpall` of *both* Postgres instances belongs in the restic job.
3. **`RUN_CRON` lives inside the container — stop it, and posting silently pauses**: during an OOM or restart window, nothing anywhere fires your posts. Worse, **per-platform OAuth long-lived tokens have refresh cycles (Meta/LinkedIn are on the order of 60 days)** — let the app sit down across a refresh window and tokens expire outright; everyone re-scans a QR code. `restart: always` is mandatory, dead-man 26h is mandatory, and "shut the VPS off over the weekend to save $3" is not a thing here.
4. **`:latest` + Temporal/UI/ES version coupling**: the app, Temporal (1.28.1), temporal-ui (2.34.0), and ES (7.17.27) are one strongly-coupled set. A single `:latest` pull on any of them can change workflow-replay semantics — old tasks that "remain scheduled but never fire." Pin every tag (§3.2), keep previous images for 7 days, and read release notes before upgrading (network-provider APIs drift; provider integrations do ship breaking changes).
5. **Unbounded local media growth**: video posts (100MB+ singles are common) fill `/uploads`, and a full 20GB disk cascades into ES write failures, degraded Temporal search, and a scheduler that slows to a halt. Countermeasures: a team convention capping media size per account, or `STORAGE_PROVIDER: cloudflare` to push assets straight into R2 ($0.015/GB/mo storage, $0 egress — the compose has ready-made env slots).

## 6. Version note

- **Pin `ghcr.io/gitroomhq/postiz-app:v2.25.3` (released 2026-10-24, amd64 + arm64)**, with `temporalio/auto-setup:1.28.1` / `temporalio/ui:2.34.0` / `elasticsearch:7.17.27` / `postgres:17-alpine` (app) / `postgres:16` (Temporal);
- Keep previous images 7 days; read release notes before upgrading — Postiz's network-provider integrations follow platform API drift (TikTok/Threads authorization scopes have changed more than once); check changelogs for provider-related changes before you touch the pin.

## 7. Boundaries: when to stay on SaaS

1. **≤3 channels + ≤10 queued posts each → Buffer Free ($0)** covers it, 30-day insights included; only 2–3 platforms with <20 posts/month → native schedulers (Meta Business Suite / X / LinkedIn built-in), $0, no VPS needed at all;
2. **Need SSO/SAML + 99.9 SLA + compliance audit → Hootsuite Advanced/Enterprise or Buffer Enterprise**: self-hosted "SLA" is your own disk, and "audit" is your restic logs;
3. **Heavy attribution reporting (cross-channel ROI, audience personas, merged ad spend) → Sprout Social / Rite Report**: Postiz analytics are basic engagement stats — don't take them to the board;
4. **>50 brands / agency multi-tenancy → commercial Postiz or a managed scheduler**: cross-brand isolation and SCIM sync outside the single-tenant boundary belong to the vendor;
5. **Ad buying itself** (Meta/TikTok/Google Ads budgets and bidding) is excluded from every scheduler and is always done in the native consoles — self-hosting removes the "scheduling + distribution + approval" seat tax, not your ad spend.

**Bottom line**: a social operation of 18 accounts, 3 people, and 200 posts/month costs $630–3,564/yr at SaaS list (with approvals), and the full-featured self-hosted Postiz runs for **~$70/yr ($0 marginal)** — 89–97% off, approval nodes cost nothing extra, and whether a post fires depends only on your own Temporal queue.

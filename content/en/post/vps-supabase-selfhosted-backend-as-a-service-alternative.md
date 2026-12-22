---
title: "$360–8,160/yr → ~$135/yr: Self-Host Supabase on a VPS — Open-Source BaaS That Replaces Supabase Cloud's Per-MAU + Hourly-Compute Billing, Zeroing Out the $650/mo Tax at 300K MAU"
date: 2026-12-22T10:20:00+08:00
lastmod: 2026-12-22T10:20:00+08:00
slug: vps-supabase-selfhosted-backend-as-a-service-alternative
tags:
  - "supabase"
  - "postgres"
  - "baas"
  - "selfhosted"
  - "docker"
  - "caddy"
  - "auth"
  - "database"
draft: false
image: /images/posts/vps-supabase-selfhosted-backend-as-a-service-alternative/featured-en.png
description: "Supabase (supabase/supabase, all core components open source, $0 license self-hosted, ~12-container full stack: Postgres + GoTrue Auth + PostgREST + Realtime + Storage + Edge Runtime + Kong gateway + Studio dashboard) on a 2C8G VPS replaces Supabase Cloud: Pro solo plan $30/mo = $360/yr ($25 platform fee + Small compute $15 - $10 credit), 300K-MAU consumer tier $650/mo MAU overage = ~$8,160/yr (2026-12 list pricing, MAU $0.00325/user). Self-hosted = Hetzner CX32 (2vCPU/8GB NVMe, EUR 8.70/mo ~ $110/yr) + R2 backups (~$8/yr) + domain (~$15/yr) = ~$135/yr, saving 62-98%. 30-minute deploy: official Docker quickstart (main-branch compose pinned to supabase/postgres:17.6.1.136 PG17 line + .supabase-version pinning) + Caddy loopback reverse proxy on Kong 8000. Five pitfalls (4GB = OOM death line: 12-container cold boot 2.9-3.6GB, official recommendation is 8GB; the Logflare+Vector log-analytics overlay costs 1.8GB, skip it on small VPS; do not swap the supabase/postgres image for vanilla postgres (missing Supabase roles/extensions); the service_role key bypasses RLS = root privilege, .env must never hit git; the local storage backend ties capacity/IO to the VPS disk - big media libraries need R2/MinIO). Version note: pin 17.6.1.136 (verified on main 2026-12-22); the 15.8.1.x line is still widely deployed, 15-17 upgrade via official upgrade-pg17.sh. Boundaries: <=100K MAU single project -> Pro $360/yr is fine; 300K+ MAU / multi-project matrix / data sovereignty -> self-host."
---

# $360–8,160/yr → ~$135/yr: Self-Host Supabase on a VPS — Open-Source BaaS That Replaces Supabase Cloud's Per-MAU + Hourly-Compute Billing, Zeroing Out the $650/mo Tax at 300K MAU

This series has already emptied out the tooling-side SaaS bills: [Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/) for error tracking, [Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/) for data sync, [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/) for CRM, [Postiz](/en/post/vps-postiz-selfhosted-social-scheduler-alternative/) for social scheduling, [n8n](/en/post/vps-n8n-selfhosted-workflow-automation-alternative/) for workflows, [Lago](/en/post/vps-lago-selfhosted-usage-billing-alternative/) for usage billing, [Fider](/en/post/vps-fider-selfhosted-feedback-roadmap-alternative/) for feedback voting, [PostHog](/en/post/vps-posthog-selfhosted-product-analytics-alternative/) for product analytics. One bottom-layer bill remains untouched: **the BaaS your own app runs on**. Supabase Cloud (or Firebase, AWS Amplify, and that whole class) bills you in two taxes at once: **per-MAU head tax + per-hour compute tax** — the more users, the pricier; the more projects, the pricier; and your data, keys, and extension strategy all live in someone else's rack. Supabase's core is fully open source (Apache/MIT-lineage licenses), so the exact same component set — Postgres + GoTrue Auth + PostgREST + Realtime + Storage + Edge Functions — runs on your own VPS, and the head tax drops to zero.

## 1. The math: how Supabase Cloud bills in 2026-12

Scenario: an indie developer's SaaS with one production + one staging project, Small compute (1 vCPU / 4GB tier), users in three tiers. Supabase Cloud 2026-12 list prices (supabase.com/pricing, cross-checked against third-party 2026-10/12 snapshots):

- Platform fee (Pro and up, per organization): **$25/mo**, includes the first project; additional projects from $10/mo
- Compute (hourly, per project): Micro $10/mo, Small $15/mo, Medium $60/mo, Large $110+/mo; Pro includes $10/mo of compute credits (only covers one Micro)
- MAU: Pro includes 100,000, then **$0.00325/user**; disk 8GB/project included, then $0.125/GB; egress 250GB + 250GB cached, then $0.09/GB ($0.03 cached); file storage 100GB, then $0.0213/GB
- Team: **from $599/mo** (14-day backup retention, SSO and other enterprise items)
- Free: $0 (500MB DB, 1GB files, 5GB egress, 50K MAU) but **pauses after 1 week of inactivity, no backups** — not for production

| Scenario | 2026-12 list price | Annualized |
|---|---|---|
| Pro solo (production only, Small compute) | $25 + $15 − $10 credit = **$30/mo** | **$360** |
| Pro + staging (both projects Small) | $25 + $10 add-on + $15×2 − $10 = **$55/mo** | **$660** |
| Pro at 300K MAU (consumer app) | $25 + 200K×$0.00325 ($650) + $15 − $10 = **~$680/mo** | **~$8,160** |
| Team (multi-seat + SSO + 14-day backups) | **from $599/mo** | **$7,188+** |
| Supabase self-hosted | 2C8G VPS ≈ $110/yr + R2 backups ~$8/yr + domain ~$15/yr | **~$135** |

The structural points:

- **The head tax scales linearly with your user base**: at 300K MAU the MAU overage alone is $650/mo — 96% of the bill. Self-hosted, that line item is $0 whether you have 300K or 3M MAU (§4 boundaries).
- **Multi-project matrices are a hidden tax**: staging, per-tenant, per-feature — every extra project is another compute bill ($10-15/mo up + add-on fee).
- **Save 62-98%**: solo tier $360 → $135 (62%); 300K-MAU tier $8,160 → $135 (98%). Note the self-hosted on-call cost of 12 containers is ~$15/mo cash-equivalent, so **the math only pencils out at scale, with multiple projects, or with data-sovereignty needs** — §4 spells out when to stay on Cloud.

Self-hosted cost (Hetzner 2026-12 pricing):

| Item | Annual |
|---|---|
| Hetzner CX32 (2vCPU/8GB NVMe, €8.70/mo) | ≈ $110 |
| Cloudflare R2 (pg_dumpall + base backups + storage bucket, ~10GB) | ~$8 |
| Domain (api/studio subdomains, Caddy ACME $0) | ~$15 |
| **Total** | **~$135** |

## 2. What the 12 self-hosted containers are

Official Docker deployment (main branch, 2026-12) and each component's job:

| Component | Runtime | Idle RAM | Production RAM | Job |
|---|---|---|---|---|
| db (supabase/postgres) | C | 420MB | 2,400MB (2GB shared_buffers) | Postgres 15.8/17.x + bundled extensions + Supabase roles |
| supavisor + realtime | Elixir/BEAM | 680MB | 1,350MB | Connection pooler (default Supavisor) + WebSocket subscriptions + Postgres CDC |
| kong + gotrue + postgrest | Lua/C++ / Go / Haskell | 490MB | 820MB | API gateway (routes /rest, /auth, /storage, /realtime) + Auth (15+ mainstream OAuth providers) + REST layer |
| storage + imgproxy + edge-runtime | Node / Go / Deno | 460MB | 950MB | S3-compatible file storage + image transforms + Deno edge functions |
| studio + postgres-meta | Next.js / Node | 380MB | 580MB | Web dashboard + database-management REST API |

Cold-boot total **~2.9–3.6GB** (third-party 2026-12 load test, 12-container Netcup measurement) — which is exactly why the official guidance is "minimum 4GB, recommended 8GB+" (§3 pitfall 1). Optional overlays: `docker-compose.logs.yml` (Logflare + Vector log analytics, +1.8GB) and imgproxy (drop it if you don't need image transforms).

What you get = Supabase Cloud's full capability set minus managed operations: Postgres 17 (pg_graphql, pg_net, pg_cron etc. pre-installed), Auth (email OTP / passwords / 15+ OAuth providers), PostgREST auto-generated REST API (RLS row-level security enforced), Realtime (Postgres changes → WebSocket push), Storage (S3 protocol + signed URLs + image transforms), Edge Functions (Deno runtime), Studio dashboard, Supavisor pooler. **What you don't get**: Cloud's PITR, multi-region replicas, Smart CDN, $0 daily 7-day backups — all of it becomes your own plumbing (§4 backup trio).

## 3. 30-minute deploy: 2C8G VPS + official Docker + Caddy loopback

### 3.1 Machine prep

- 2C8G / 80GB SSD VPS (Hetzner CX32 floor; the official 4GB minimum is a "dev + small production" death line — 8GB for production, 4C16G for heavy edge-function / Realtime loads)
- Docker Engine 28 + Compose v2
- DNS A records: `api.yourdomain.com`, `studio.yourdomain.com` → VPS IP, 80/443 open

### 3.2 Official quickstart (pinned)

```bash
# Official manual install (Linux):
git clone --depth 1 https://github.com/supabase/supabase
cd supabase/docker

# Generate keys (asymmetric JWT keypair + per-component secrets) into .env:
./new-project.sh   # interactive: fill SUPABASE_PUBLIC_URL / API_EXTERNAL_URL / SITE_URL, auto-generates all secrets
# or manually: ./generate-keys.sh + fill .env by hand (POSTGRES_PASSWORD / DASHBOARD_PASSWORD / each *_KEY)

# Pin the release (.supabase-version anchors which compose release you're on; update.sh handles upgrades):
docker compose up -d
```

The main-branch compose (verified 2026-12-22) pins `supabase/postgres:17.6.1.136` (PG17 line) + `supabase/postgres-meta:v0.100.1`. If your existing project is still on the 15.8.1.x line (PG15), upgrade in place with the official `utils/upgrade-pg17.sh` — **always back up first**.

### 3.3 Loopback reverse proxy (Caddy edge, this series' standard)

```
# /etc/caddy/Caddyfile
api.yourdomain.com {
    reverse_proxy 127.0.0.1:8000     # Kong gateway: REST/Auth/Storage/Realtime all enter here
}
studio.yourdomain.com {
    reverse_proxy 127.0.0.1:3000     # Studio (admin_access=true, DASHBOARD_PASSWORD at the door)
}
```

Every service port in the compose binds to 127.0.0.1 (Kong 8000, db 5432, Studio 3000); the public attack surface = two 443 endpoints on Caddy. Studio is a read/write admin UI (create tables / drop databases / read keys) — **never expose it naked to the public internet**: weak password + public net = dashboard access = database access.

### 3.4 Verification

1. `curl -I https://api.yourdomain.com/rest/v1/` → 401 (wants a JWT, so PostgREST is alive)
2. Log into Studio (DASHBOARD_PASSWORD) → create a table + RLS policy → the matching REST endpoint appears in PostgREST instantly
3. Register a user via Auth email (needs SMTP, see §3 pitfall 4) → subscribe to Realtime on that table → client receives the change
4. `psql` to `localhost:5432` (Supavisor pooler on 6543) confirms pooled connections work

## 4. Monitoring + backup trio (this series' standard)

```bash
# 1. Uptime Kuma external probing: api /rest/v1 (401 = alive), studio (200), port 5432, 60s interval
# 2. Compose healthchecks: db pg_isready (10s), kong /health
# 3. Disk watermark alerts: storage bucket + pg data dir >80% (local backend = disk full = service down)
```

Backups (data lives in two places: Postgres + the storage bucket; Cloud's automatic daily backups cost $0 there but simply don't exist self-hosted — you build them):

```bash
# /etc/cron.daily/supabase-backup (this series' standard: logical full + physical base + WAL -> R2)
# 1. Daily full logical backup (pg_dumpall includes ALL Supabase roles; per-DB pg_dump would miss them)
pg_dumpall -U postgres -f /var/backups/supabase/$(date +%F).all.sql
# 2. Weekly physical base backup (crash recovery / PITR base, run Sundays)
pg_basebackup -U postgres -D /var/backups/supabase/base/ -F tar -z -X stream
# 3. (optional) continuous WAL archiving for real PITR:
#    postgres.conf: archive_command = 'test ! -f /var/lib/postgresql/wal/%f && cp %p /var/lib/postgresql/wal/%f'
# 4. Storage bucket (the local backend's file data, the only second data source)
rclone copy /var/backups/supabase/ r2:backups/supabase/
rclone copy /var/lib/supabase/storage/ r2:backups/supabase/storage/
# Keep 4 weeks daily + 12 months monthly locally; quarterly restore drill (fresh instance, verify table counts / user counts / buckets)
```

## 5. Five pitfalls

1. **4GB is an OOM death line — don't take "minimum 4GB" literally.** The 12-container cold boot is 2.9–3.6GB; on a 4GB VPS, concurrent edge-function load + Realtime BEAM VM allocations + imgproxy WebP resizing pushes the kernel past 95% and the OOM-killer picks on postgres (third-party 2026-12 measurement: 4GB box crosses 95% then crashes). Production starts at 8GB (CX32); heavy edge functions / big Realtime connection counts go to 4C16G. 4GB is for dev only.
2. **The Logflare + Vector log-analytics stack = 1.8GB — skip it on small VPS.** The official split it into an optional overlay (`docker-compose.logs.yml`), not part of the standard compose — don't accidentally enable the whole analytics stack. Ship logs to Loki instead ([this series' Loki post](/en/post/vps-loki-selfhosted-log-aggregation/)); that one decision drops your RAM requirement back to the 4GB class.
3. **supabase/postgres ≠ vanilla postgres — don't swap the image.** The image ships Supabase-specific roles (anon / authenticated / service_role / supabase_storage_admin / supabase_realtime / supabase_replication…) + extensions (pg_graphql, pg_net) + tuned postgres.conf (shared_buffers presets). Hand-swap to `postgres:17` and the stack dies on "role does not exist" at boot. PG15→17 in-place upgrades go through the official `utils/upgrade-pg17.sh` (back up first); pin the compose tag, no floating.
4. **`service_role` key bypasses RLS = database root.** The service_role JWT skips every row-level-security policy; `.env` (asymmetric JWT keypair, DASHBOARD_PASSWORD, ANON_KEY/SERVICE_ROLE_KEY) stays on the server and **never in git** (.env is the first line of .gitignore); suspected leak = re-run `./generate-keys.sh` + rotate every endpoint key. Auth email OTP / password reset go through SMTP — no SMTP configured means users can register but never verify = half-broken auth.
5. **The local storage backend ties capacity and IO to the VPS disk.** Default `STORAGE_BACKEND=local` writes files to the ext4 system disk: capacity = VPS disk (CX32's 80GB), IOPS = VPS tier. Fine for a small app; a UGC photo/video library past the terabyte scale won't survive locally → mount [MinIO](/en/post/vps-minio-object-storage-cost-saving/) as an S3 backend, or point files at R2 directly ([this series' R2 zero-egress post](/en/post/cloudflare-r2-zero-egress/)) — separating file storage from compute is the correct self-hosted BaaS shape.

## 6. Version notes

Pin `supabase/postgres:17.6.1.136` (main-branch docker-compose, verified 2026-12-22) + `supabase/postgres-meta:v0.100.1` + the `.supabase-version` anchoring mechanism; upgrades go through the official `update.sh`, always back up first. The 15.8.1.x line (PG15) is still widely deployed on existing projects; in-place upgrade via `utils/upgrade-pg17.sh`. Licensing: all core components are open source (GoTrue / PostgREST / Realtime / Storage / Edge Runtime under open licenses) — **$0 license cost to self-host, no AGPL contagion** (unlike Fider's AGPL; even modifying the source and running it as SaaS triggers no open-sourcing duty — though the Supabase trademark and platform code are a separate matter, so don't market your offering as "Supabase").

## 7. Boundaries: when to stay on Supabase Cloud

- **≤100K MAU, single project, $360/yr doesn't hurt** → Supabase Pro. Self-hosting 12 containers costs ~$15/mo in on-call cash-equivalent; at small scale Cloud's $30/mo (Pro solo) is actually cheaper than self-host + your on-call time — **factor human cost into the savings math**.
- **Need PITR / multi-region replicas / Smart CDN / SSO / enterprise audit** → Team ($599/mo up) or Enterprise; the self-hosted equivalents mean building your own DR ([this series' multi-region DR post](/en/post/high-availability-multi-region-vps-dr/)).
- **300K+ MAU** (overage $650+/mo) / multi-project matrix (staging + per-tenant, each with its own compute bill) / data-sovereignty and residency compliance → self-host; the head tax going to zero is an order-of-magnitude difference.
- **Heavy media libraries >1TB** → stay on Cloud (100GB included + $0.0213/GB overage + Smart CDN) or self-host with the storage backend on R2/MinIO — don't push UGC video through a VPS system disk.

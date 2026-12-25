---
title: "$468-1,092/yr → ~$100/yr: Self-Host Formbricks on a VPS — Open-Source Survey/Feedback Tool That Replaces Typeform/Jotform's Per-Response + Per-Seat Billing, Unlimited Responses & Seats on One 4C8G Box, 78-91% Cheaper"
date: 2026-12-25T10:20:00+08:00
lastmod: 2026-12-25T10:20:00+08:00
slug: vps-formbricks-selfhosted-survey-feedback-alternative
tags:
  - "formbricks"
  - "survey"
  - "nps"
  - "feedback"
  - "typeform-alternative"
  - "jotform"
  - "selfhosted"
  - "docker"
  - "caddy"
draft: false
image: /images/posts/vps-formbricks-selfhosted-survey-feedback-alternative/featured-en.png
description: "Formbricks (formbricks/formbricks, AGPLv3, Next.js web + PostgreSQL + Redis + worker, pin 6.3.2 as of 2026-12) on a 4C8G VPS at $0 license replaces Typeform Business ($91/mo billed yearly = $1,092/yr: 10,000 responses/mo + 5 seats) and Jotform Silver ($39/mo yearly = $468/yr: 2,500 submissions/mo but only 1 user), plus Formbricks' own SaaS Pro ($74/mo yearly = $888/yr: 2,000 responses/mo), saving 78-91%; self-hosted = Hetzner CX32 (~$80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) = ~$103/yr with unlimited responses and seats. 30-minute deploy: docker compose pinning 6.3.2 dual images (web + worker) + Caddy loopback reverse proxy on 3000 + R2 for file uploads + SMTP for transactional email. Five pitfalls (no worker = email and automations die silently; local-disk uploads = redeploy amnesia; public NPS link without CAPTCHA = bot flood skews your NPS score within 48h; self-hosting moves GDPR/DPA liability onto you; AGPLv3 boundary = internal self-hosting free even commercially, reselling triggers obligations). Version note: pin 6.3.2 (2026-12-23; 6.3.1 fixed a high-severity crash where an unauthenticated request could take down the web server + Node 26.15.1 fixes CVE-2026-143945; 6.3.2 adds Sentry token redaction + SSO invite fix, needs PG 13+). Boundaries: <=250 responses/mo -> Formbricks Cloud Hobby free, don't keep a VPS alive; 2,000+/mo with data-sovereignty needs (GDPR/healthcare/customer research) -> self-host; HIPAA/SLA/audit -> Formbricks Enterprise or Jotform Gold HIPAA tier."
---

# $468-1,092/yr → ~$100/yr: Self-Host Formbricks on a VPS — Open-Source Survey/Feedback Tool That Replaces Typeform/Jotform's Per-Response + Per-Seat Billing, Unlimited Responses & Seats on One 4C8G Box, 78-91% Cheaper

This series has already killed a lot of SaaS line items: [Listmonk](/en/post/vps-listmonk-selfhosted-email-marketing/) for email marketing, [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) for the helpdesk, [Lago](/en/post/vps-lago-selfhosted-usage-billing-alternative/) for metering and billing. One bill has stayed untouched — **surveys / feedback / NPS**. Most teams run NPS loops, in-app feedback widgets, and customer research on Typeform / Jotform / SurveyMonkey, and these tools stack **two taxes at once**: a **per-response tax** (monthly response/submission caps — hit the cap and the form goes private or you upgrade) **and a per-seat tax** (Jotform locks every self-serve plan to a single user). Formbricks (formbricks/formbricks, AGPLv3, 16k+ stars) is the open-source implementation of the same capability set — NPS/CSAT templates, conditional logic, in-app overlays, API + webhooks + MCP — running as a Next.js web container plus PostgreSQL, Redis, and a BullMQ worker. One 4C8G box holds all of it, and both taxes drop to zero.

## 1. The math: how Typeform / Jotform / Formbricks Cloud bill in 2026-12

Scenario: a 5-person SaaS team generating 2,000 responses a month (in-app NPS + feedback + customer research), needing 5 seats. Published list prices, Dec 2026 (vendor pricing pages, cross-checked against third-party 2026-11/12 snapshots):

- **Typeform** (typeform.com/pricing, annual view): **Basic $28/mo** (100 responses/mo, 1 user, Typeform branding), **Plus $56/mo** (1,000 responses/mo, 3 users), **Business $91/mo** (10,000 responses/mo, 5 users), Growth Flow $266/mo. 2,000 responses/mo overflows Plus (1,000 cap) → **Business $91/mo = $1,092/yr**; hitting the monthly cap flips forms to private
- **Jotform** (jotform.com/pricing): **Bronze $34/mo billed yearly** (1,000 submissions/mo, 25 forms, **1 user**), **Silver $39/mo** (2,500 submissions/mo, 1 user), **Gold $99/mo** (10,000 submissions/mo, 100 forms, HIPAA). 2,500 submissions covers the 2,000/mo volume, but **every self-serve plan is single-user** — 5-person collaboration forces Enterprise (5-user minimum, upfront annual contract, quote-only). Single-user floor: **Silver $39/mo = $468/yr**
- **Formbricks' own SaaS** (formbricks.com/pricing, 2026-12-08): Hobby free (250 responses/mo, 1 workspace), **Pro $74/mo billed yearly** ($89 monthly; 2,000 responses/mo, 3 workspaces, unlimited seats) = $888/yr, Scale $325/mo (5,000 responses/mo)
- Google Forms is free but has no advanced branching logic, no in-app scenarios, and your data lives on Google's side — it can't carry an NPS program

Self-hosted = **Hetzner CX32 (4C/8G, ~€6.50/mo ≈ $80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $103/yr**. Against the 2,000 responses/mo scenario: Typeform Business $1,092/yr, Jotform Silver $468/yr (one seat only), Formbricks Cloud Pro $888/yr — **self-hosting saves 78%-91%**, and responses, seats, and workspaces are all unbounded: your bill doesn't grow when your user base does.

## 2. Why self-host: data + double tax + one license boundary

- **Responses are verbatim user voice**: NPS comments and research answers routinely contain product details and PII. On a third-party SaaS the DPA is signed to the vendor, retention is set by the vendor, exports are bound to your subscription; self-hosted means the data never leaves this VPS and you define retention and encryption
- **Per-response tax scales with traffic**: response/submission caps are **usage-based billing** — the better your product does, the bigger the bill; self-hosting flattens that curve
- **Per-seat tax**: Jotform's self-serve plans are single-user; adding a colleague means an Enterprise minimum contract. Formbricks self-hosted has no seat concept — add admins and editors freely
- **AGPLv3 boundary**: internal self-hosting is free, including commercial use (community edition includes all survey features); the AGPL source-distribution obligation only triggers if you resell Formbricks as a service to others (pitfall #5 below)
- **Low volume? Don't self-host**: ≤250 responses/mo → Formbricks Cloud Hobby is free; don't keep a VPS alive for it

## 3. Architecture: one 4C8G box, five containers

```
Browser / in-app SDK
   │
   ▼
Caddy (80/443, Let's Encrypt auto-renewal)
   │ loopback reverse proxy
   ▼
formbricks web (Next.js, :3000)  ←→  PostgreSQL 17   ← all data: projects/forms/responses/contacts
   │  BullMQ jobs enqueued        ←→  Redis 7        ← queue + sessions
   ▼
formbricks worker (BullMQ consumer: SMTP transactional mail / workflow triggers / exports)
   ├→ S3 (R2 or MinIO) ← file uploads, shared bucket for web + worker
   └→ SMTP / SES
```

Measured footprint: web + worker + PG + Redis idle at **~1.2-1.8G RAM**; at 2,000 responses/mo the CPU peak stays under 15%. 4C8G leaves headroom — add [MinIO](/en/post/vps-minio-object-storage-cost-saving/) on the same box for the upload bucket, or skip that container and point at R2 directly (~$0.015/GB/mo storage).

## 4. 30-minute deploy (docker compose + Caddy)

```yaml
# formbricks/docker-compose.yml
services:
  db:
    image: postgres:17
    environment:
      POSTGRES_DB: formbricks
      POSTGRES_USER: formbricks
      POSTGRES_PASSWORD: ${PG_PASS}
    volumes: [ "db-data:/var/lib/postgresql/data" ]
  redis:
    image: redis:7
  web:
    image: ghcr.io/formbricks/formbricks:6.3.2      # pin 6.3.2 (2026-12-23)
    environment:
      FORMBRICKS_SECRET_KEY: ${FB_SECRET}
      FORMBRICKS_DATABASE_URL: postgresql://formbricks:${PG_PASS}@db:5432/formbricks
      FORMBRICKS_REDIS_URL: redis://redis:6379
      # file uploads via R2 (shared by web + worker):
      FORMBRICKS_S3_ENDPOINT: https://<account>.r2.cloudflarestorage.com
      FORMBRICKS_S3_ACCESS_KEY_ID: ${R2_KEY}
      FORMBRICKS_S3_SECRET_ACCESS_KEY: ${R2_SECRET}
      FORMBRICKS_S3_BUCKET_NAME: formbricks-uploads
    ports: [ "127.0.0.1:3000:3000" ]
    depends_on: [ db, redis ]
  worker:
    image: ghcr.io/formbricks/formbricks-worker:6.3.2   # same tag as web
    environment:
      FORMBRICKS_DATABASE_URL: postgresql://formbricks:${PG_PASS}@db:5432/formbricks
      FORMBRICKS_REDIS_URL: redis://redis:6379
      FORMBRICKS_S3_ENDPOINT: https://<account>.r2.cloudflarestorage.com
      FORMBRICKS_S3_ACCESS_KEY_ID: ${R2_KEY}
      FORMBRICKS_S3_SECRET_ACCESS_KEY: ${R2_SECRET}
      FORMBRICKS_S3_BUCKET_NAME: formbricks-uploads
      # transactional email (invites, submit confirmations, automations):
      FORMBRICKS_SMTP_HOST: smtp.eu.mailgun.org
      FORMBRICKS_SMTP_USER: postmaster@formbricks.example.com
      FORMBRICKS_SMTP_PASSWORD: ${SMTP_PASS}
volumes:
  db-data:
```

Caddy reverse proxy (auto-HTTPS, 90-day renewals handled for you):

```
# /etc/caddy/Caddyfile
forms.example.com {
    reverse_proxy 127.0.0.1:3000
}
```

```bash
cd formbricks && docker compose up -d && caddy reload
# three-step verification:
curl -fsS https://forms.example.com/api/health        # 200 = web up
docker compose logs worker | grep -m1 "listening"     # worker consuming BullMQ
# browser: /admin -> create workspace -> new NPS form -> submit one response -> count +1
```

## 5. Three ways to use it: public links / in-app overlays / API + MCP

1. **Public links**: send the URL for NPS or customer research; reCAPTCHA/hCaptcha, single-use links (one code per person, anti-fraud), conditional logic and branching, multi-language
2. **In-app overlays** (Typeform's most valuable capability): embed `<script src="https://forms.example.com/js/bricks.umd.min.js">` and trigger on **page / view / time-on-page**, dedupe per visitor (no re-prompt within N days), A/B splits; React apps use the official SDK package (name per docs). In-app responses carry app context (URL, dwell time) that Google Forms-class tools can't capture
3. **API / Webhooks / MCP**: REST API (Bearer token) to pull responses, manage contacts, export CSV/Postgres; webhooks push responses to Slack or your DB in real time; since 6.3.0, MCP scoped access gives AI agents least-privilege read of survey results — wire it into your [AI ops stack](/en/post/ai-vps-operations/) for "user complaint → auto-filed issue"

## 6. Five pitfalls

1. **No worker = email and automations die silently**: form collection itself works fine, but invite emails, submit confirmations, workflow triggers, and export jobs are all consumed by the worker — without it **nothing errors out**, you just "stop getting email." Pin web and worker to the **same tag** (6.3.2 here); mixing minors breaks queue protocol compatibility
2. **Local-disk uploads = redeploy amnesia**: the default upload directory is a container writable layer — `docker compose up -d --force-recreate` or a new image tag and every uploaded file is gone. Use S3 (R2 is cheapest at ~$0.015/GB/mo) and share the **same bucket + same credentials** between web and worker, or you get "can upload but can't fetch"
3. **Public NPS link without CAPTCHA = bot flood within 48h**: the moment the link hits a public channel, bots start submitting — and bot scores cluster at 0-1, **skewing your NPS score**, which is worse than having no data. Enable reCAPTCHA or hCaptcha in form settings, plus single-use links
4. **Self-hosting moves GDPR/DPA liability onto you**: response text may contain PII; the vendor DPA outsourced that duty, now you own retention policy, backup encryption, and erasure requests: enable SSE on the R2 bucket + scheduled deletion, keep SMTP credentials in `.env`, and don't send transactional email to personal mailboxes (leak surface + spam reputation)
5. **Understand the AGPLv3 boundary before commercial use**: internal self-hosting (team or collecting feedback from your own product's users) is **free**, and the community edition ships all survey features; but wrapping Formbricks as a survey SaaS to resell triggers the AGPL source-distribution duty (you must open-source the service-side code you provide). Enterprise features (SSO, audit logs, custom branding) need an enterprise license key; the community edition has no SSO — a 5-person team can manage access with email invites

## 7. Version note: pin 6.3.2 (2026-12-23)

- **6.3.1 (2026-12-18) fixed a high-severity availability issue**: an unauthenticated request could crash the web server (#10749); the image moved to Node.js 26.15.1, which fixes the `JSON.parse()` memory corruption (CVE-2026-143945, introduced in Node 26.15.0) — **6.2.x on Node 24 is unaffected**, but the 6.3 line requires ≥ 6.3.1
- **6.3.2 (2026-12-23) is the security patch + fixes**: redacts link tokens and request credentials in Sentry events, stops Session Replay recording credential-bearing pages, and fixes SSO invite state (requires PostgreSQL 13+; fine with PG 17); before upgrading, clean up open invites addressed to removed members per the release notes
- Upgrade channel: follow the minor (6.3.x), never pin forever; read the "Upgrade impact" section of each release first

## 8. Boundaries

- **≤250 responses/mo, internal volume** → Formbricks Cloud Hobby is free (hosted in Frankfurt, full API including MCP); don't keep a VPS alive for it
- **2,000+/mo, 3+ seats, data sovereignty** (GDPR customer research / healthcare / financial NPS) → this self-hosted setup
- **HIPAA / vendor SLA / customer-facing audit requirements** → Formbricks Scale/Enterprise ($325/mo+) or the Jotform Gold HIPAA tier ($99/mo yearly)
- **Heavy offline paper forms + signatures** → Jotform Gold/Platinum's payments/signatures/offline ecosystem is still more practical

## 9. References

- Formbricks repo (AGPLv3): https://github.com/formbricks/formbricks
- 6.3.2 release notes (upgrade impact): https://github.com/formbricks/formbricks/releases
- Self-hosting docs & compose: https://formbricks.com/docs/platform/self-hosting
- Formbricks Cloud pricing (2026-12-08): https://formbricks.com/pricing
- Typeform pricing (2026-11 annual view): https://www.typeform.com/pricing
- Jotform pricing (2026-12): https://www.jotform.com/pricing/
- Related on this site: [Listmonk email marketing](/en/post/vps-listmonk-selfhosted-email-marketing/) · [Chatwoot helpdesk](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) · [MinIO object storage](/en/post/vps-minio-object-storage-cost-saving/) · [Caddy reverse proxy](/en/post/caddy-docker-reverse-proxy/)
---
title: "$456-4,080/yr → ~$100-180/yr: Self-Host Invoice Ninja Invoicing & Light Bookkeeping on a VPS — the Free Alternative to QuickBooks Online's Per-Month Subscription + Per-Seat Tiers + Feature Add-On Fees (post-2026-08 hike: Simple Start $38 / Plus $140 / Advanced $340), One 2C4G Box with Full Features, Saving 78-96%"
date: 2026-12-29T10:20:00+08:00
lastmod: 2026-12-29T10:20:00+08:00
slug: vps-invoiceninja-selfhosted-quickbooks-alternative
tags:
  - "invoiceninja"
  - "quickbooks-alternative"
  - "xero-alternative"
  - "invoicing"
  - "bookkeeping"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-invoiceninja-selfhosted-quickbooks-alternative/featured-en.png
description: "Invoice Ninja (invoiceninja/invoiceninja, source-available under Elastic License v2, v5.14.1 2026-11-27, 9,660+ stars, maintained since 2008, PHP/Laravel monolith + MySQL + Redis, official debian Docker image ships Chrome PDF generation + Saxon XSLT e-invoice validation, runs in 1GB RAM, 2C4G with headroom) is the self-hosted replacement for QuickBooks Online / Xero / FreshBooks. QBO 2026-08 official list prices (quickbooks.intuit.com, checked 2026-12-29): Free $0 (2 clients), Simple Start $38/mo (1 user + 2 accountants, was $30 in 2023), Essentials $85/mo (3 users), Plus $140/mo (5 users, was $90), Advanced $340/mo (25 users, was $200), feature add-ons (Bill Pay Elite $45/mo, Enhanced Inventory $40/mo), new-customer 3-month half-price promo ($19/$42.50/$70/$170) — $456/yr for 1 person, $1,020/yr for 3, $1,680/yr for 5, $4,080/yr for 25, with Intuit raising prices every 1-2 years. Self-hosted = Hetzner 2C4G (~$80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $100/yr all-in (4C8G full-stack ~$180/yr), saving 78-96%, and QBO caps users per tier while IN has no client/user cap on a single instance. 30-minute deploy: official dockerfiles repo debian branch, 4 containers (invoiceninja/invoiceninja-debian:5.14 image pushed 2026-12-23 + mysql:8 + redis:alpine + nginx:alpine, six key .env vars, IN_USER_EMAIL/IN_PASSWORD bootstrap the first admin, Caddy edge TLS, pinned 5.14; daily mysqldump + storage-volume R2 backup; Laravel scheduler crontab fallback). Four honest limits (Elastic License v2 is not OSI open source — self-hosting and commercial internal use is free but you may not resell it as a managed SaaS; no QBO-grade bank feeds — CSV/OFX import + manual matching; payment gateways require your own merchant keys with ~2.9%+30¢ fees still passing through; light-bookkeeping scope, not audit-grade double-entry, and v4 cannot upgrade in place to v5). Four routes (QBO migration via Settings→Advanced→Export CSV + the official invoiceninja-import tool, accountant opening-balance check, 2-4 week parallel run; Xero/FreshBooks refugees — note Xero CSV export only covers the last 12 months; solo developers — client list + Stripe payment links, $0 license + ~$100/yr infra; 4C8G full back office: IN + Twenty + Docmost + Uptime Kuma ~$180/yr). Boundaries: 25+ people + Intuit accountant network + bank feeds + workflow automation + 24/7 support -> QBO Advanced; audit-grade books -> CPA + proper accounting system; zero ops -> IN's official cloud (free tier caps clients, 2026-12 pricing)."
---

# $456-4,080/yr → ~$100-180/yr: Self-Host Invoice Ninja Invoicing & Light Bookkeeping on a VPS — the Free Alternative to QuickBooks Online's Per-Month Subscription + Per-Seat Tiers + Feature Add-On Fees (post-2026-08 hike: Simple Start $38 / Plus $140 / Advanced $340), One 2C4G Box with Full Features, Saving 78-96%

This series has been dismantling the SaaS per-seat tax piece by piece; now it's the most stubborn line item on a small business's software bill — **invoicing & light bookkeeping**. [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/) replaced Okta, [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/) replaced HubSpot, but the pipeline of "send the invoice, collect the payment, log the expense, see the profit" still runs on Intuit's QuickBooks Online for most teams: a full price hike landed in 2026-08 (Simple Start $30→$38, Plus $90→$140, Advanced $200→$340 vs 2023 list prices), a 5-person team on Plus pays $140/mo = **$1,680/yr**, and Intuit's playbook is **per-seat tiers + features-as-add-ons** (Bill Pay Elite $45/mo, Enhanced Inventory $40/mo), with another round of price increases every 1-2 years. The self-hosted replacement is [Invoice Ninja](https://github.com/invoiceninja/invoiceninja) (invoiceninja/invoiceninja, 9,660+ stars, maintained since 2008, PHP/Laravel monolith) — $0 license, all-in ~$100/yr on a 2C4G VPS, no client cap on a single instance.

## 1. The math: how QuickBooks Online charges in 2026

Scenario: a small business / studio / solo freelancer with 1-25 people, currently paying QBO (or comparable Xero / FreshBooks):

- **QBO 2026-08 official list prices** (quickbooks.intuit.com/pricing, checked 2026-12-29):
  - **Free $0**: 2 clients, invoicing + basic reports — enough to trial it
  - **Simple Start $38/mo**: 1 user + 2 accountants; invoicing / payments / bank feeds / basic reports (was $30 in 2023 — three consecutive raises to $38)
  - **Essentials $85/mo**: 3 users; adds multi-currency, appointment scheduling, time-on-invoices
  - **Plus $140/mo**: 5 users; adds project profitability, budgeting, **inventory tracking** (was $90 in 2023 — a 55% raise to unlock this)
  - **Advanced $340/mo (25 users)**: 25 users + 3 accountants; workflow automation, Excel sync, construction financials (was $200 in 2023 — up 70%)
  - **3-month half-price for new customers**: $19 / $42.50 / $70 / $170 per tier — full price resumes in year two
  - **Feature add-ons**: Bill Pay Elite $45/mo (waived only on Advanced), Enhanced Inventory $40/mo (buyable add-on on Simple Start/Essentials) — basic accounts-payable functionality sold as a paid plugin is the signature SaaS move
- **Xero / FreshBooks at the same tier**: ~$27-97/mo (2026 third-party snapshot); Xero also caps users per tier, with paid "extra user" add-ons

Math (list price × 12 vs self-hosted; QBO year one includes the 3-month promo):

| Team size | QBO tier (2026-08 list) | Annual cost | QBO year one (w/ promo) | Self-hosted IN (all-in) | Saved |
|---|---|---|---|---|---|
| 1 person (+2 accountants) | Simple Start $38/mo | **$456/yr** | ~$399/yr | **~$100/yr** | 78% |
| 3 people | Essentials $85/mo | $1,020/yr | ~$914/yr | **~$100/yr** | 90% |
| 5 people (with inventory) | Plus $140/mo | **$1,680/yr** | ~$1,470/yr | **~$180/yr** | 89% |
| 25 people | Advanced $340/mo | **$4,080/yr** | ~$3,570/yr | **~$180/yr** | 96% |

Two things to notice: first, **the "savings" on the QBO side are an illusion** — once the promo expires the full price comes back, and Intuit's price hikes are one-directional (2023→2026: +8-19% across all tiers), while the self-hosted bill stays fixed at ~$100-180/yr. Second, QBO caps users per tier (a 6th person on Plus means a tier jump or paid extra users); IN is a single instance with **no client or internal-user cap** — QBO's "extra user fee" has no counterpart at all.

Self-hosted all-in cost (Hetzner, 2026-12 list):

- **Hetzner 2C4G VPS (~$80/yr)**: official minimum is 1GB RAM / 1 vCPU (2GB recommended); the PHP + MySQL + Redis trio is comfortable on 2C4G, and 1 vs 25 users makes no difference; 4C8G (~$170/yr) is for the "full back office" that also runs CRM / docs
- **R2 backups ~$8/yr**: daily `mysqldump` + attachment-volume uploads, encrypted
- **Domain ~$15/yr**: one A record for in.example.com
- **$0 license**: Elastic License v2 — free for commercial self-hosting (caveat in limit #1 below)

**Total ≈ $100/yr (2C4G) → 78% saved for 1 person, 89% for 5, 96% for 25.** Team grows from 1 to 25 people: the QBO bill goes $456 → $4,080, the self-hosted bill goes up only 80% (bumping to 4C8G).

## 2. What Invoice Ninja is: a 9-year veteran + the Elastic License v2 accounting stack

- **invoiceninja/invoiceninja, Elastic License v2** (source-available, not OSI open source — see limit 1; invoiceninja.org's own tagline: "Free to self-host · Elastic License v2"). Latest release **v5.14.1 (2026-11-27, GitHub v5-stable branch)**; the official download page still showed v5.13.19 — for versioning, GitHub releases is the source of truth; cadence = monthly minor releases with detail fixes (the 2026-11-29 commit was "Fixes for stripe currency precision")
- **Monolithic PHP/Laravel + MySQL + Redis**: no microservices, no message queue; the official debian Docker image bundles Chrome (PDF generation) + the Saxon XSLT engine (e-invoice schema validation); a 4-container compose does everything; 1-2GB RAM in use — the lightest of this whole SaaS-replacement series
- **Full invoicing chain**: unlimited quotes / invoices / receipts / credit notes, **recurring invoices**, multi-currency with automatic Open Exchange rate updates (free tier is fine for daily updates), VAT/GST/sales tax setup, e-invoicing (Saxon validation, European B2B scenarios), **payment links + gateways**: Stripe / PayPal / Authorize.net / 2Checkout / GoCardless and more — clients pay from the customer portal
- **Light bookkeeping**: expenses + vendors + bill pay + project/time tracking (project billing flows straight into invoices) + reports (P&L / balance sheet / A-R & A-P / cash flow / A-R aging) — light-bookkeeping scope, not a double-entry general ledger (limit 4)
- **Customer portal + mobile**: web portal for clients (view invoices, pay, download) + official iOS/Android apps with an **offline mode** (invoice without a connection, syncs later) — something the QBO mobile apps can't do
- **Ecosystem hooks**: REST API + webhooks + **MCP support (new in v5-stable, 2026-11)** — AI coding/ops agents can query invoices and create quotes over the MCP protocol; email delivery/bounce/spam status callbacks (Mailgun webhooks + SES SNS); data import (QBO / Xero CSV)
- **Ops surface**: `docker compose pull && up -d` upgrades, the official INmanage CLI (one tool for updates / backups / monitoring), active community forum + Slack

**Niche note**: the 2026-12 landscape of this category — TabbyML's Tabby (self-hosted Copilot alternative) was archived by its owner on 2026-12-09 (last release v0.32.0), Intuit keeps raising list prices on the SaaS side, and on the self-hosted side IN is the **only mainstay with 9+ years of maintenance history + official Docker images + 9,600+ stars**. Picking it isn't the result of a "best-of" shootout — it's the one that's "alive and the smoothest to run," the same logic as the GoAlert article.

## 3. 30-minute deploy: one 2C4G box + the official debian image

Prereqs: Hetzner 2C4G (or equivalent), Docker + docker compose, Caddy (system service), domain in.example.com.

**1. Get the official compose (debian branch — the actively maintained line)**

```bash
cd /opt
git clone -b debian https://github.com/invoiceninja/dockerfiles.git invoiceninja
cd invoiceninja/debian
```

The official compose has four containers: `app` (invoiceninja-debian) + `nginx` (nginx:alpine front) + `mysql:8` + `redis:alpine`; the DB host service name is `mysql`.

**2. .env (fill only these; everything else stays at the repo template defaults)**

```bash
cat > .env <<EOF
APP_NAME=InvoiceNinja
APP_ENV=production
APP_DEBUG=false
APP_URL=https://in.example.com
APP_KEY=$(docker run --rm invoiceninja/invoiceninja-debian:5.14 php artisan key:generate --show)
DB_CONNECTION=mysql
DB_HOST=mysql
DB_DATABASE=invoiceninja
DB_USERNAME=invoiceninja
DB_PASSWORD=<32-char random string>
DB_ROOT_PASSWORD=<another 32-char random string>
IN_USER_EMAIL=admin@example.com
IN_PASSWORD=<change immediately after first login>
MAIL_HOST=smtp.example.com
MAIL_PORT=587
MAIL_USERNAME=you@example.com
MAIL_PASSWORD=<SMTP password>
EOF
```

> `IN_USER_EMAIL` / `IN_PASSWORD` is the official first-boot bootstrap: the container auto-creates the admin account on first start; delete these two lines afterwards (if left unset the default is admin@example.com / changeme! — absolutely change it).

**3. Pin the version + localize the port (two edits to the compose)**

```yaml
services:
  app:
    image: invoiceninja/invoiceninja-debian:5.14   # pin 5.14 (pushed 2026-12-23), never latest
    # rest per the official template (env_file, volumes, depends_on)
  nginx:
    ports:
      - "127.0.0.1:8080:80"      # bind to loopback; Caddy owns port 80
```

**4. TLS (Caddyfile, edge termination)**

```
in.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

`docker compose up -d`, then open https://in.example.com and finish initialization. TLS is enforced at the Caddy edge (HTTP auto-301s); IN stays http internally — **leave `REQUIRE_HTTPS` at its default**. Turning it on makes IN misclassify the Caddy→nginx http hop as non-https and creates a redirect loop.

**5. Daily backups (mysqldump + attachment volumes → R2)**

```bash
# /etc/cron.d/invoiceninja-backup
0 3 * * * root cd /opt/invoiceninja/debian && \
  docker compose exec -T mysql mysqldump -u${DB_USERNAME} -p${DB_PASSWORD} invoiceninja \
  | gzip | rclone rcat r2:backup/invoiceninja/in-$(date +\%F).sql.gz
30 3 * * * root docker run --rm -v invoiceninja_app_storage:/s -v invoiceninja_app_public:/p \
  alpine tar -czf - /s /p | rclone rcat r2:backup/invoiceninja/media-$(date +\%F).tar.gz
```

**6. Scheduler fallback**: recurring invoices / payment reminders / auto-archiving run on the Laravel scheduler. The official image's entrypoint ships background workers; if you notice recurring invoices not firing on time, add `* * * * * cd /opt/invoiceninja/debian && docker compose exec -T app php artisan schedule:run >> /dev/null 2>&1` to crontab (idempotent, harmless if the in-image scheduler already runs it).

Total memory footprint ~1-1.5GB; `curl https://in.example.com` returning 200 means you're done.

## 4. Migrating from QBO / Xero: one CSV pipeline

**QBO route (the standard one)**:

1. QBO: Settings → Advanced → Export Data, export each CSV: Customers, Invoices, Products & Services, Purchases & Expenses, Chart of Accounts
2. The official import tool [`invoiceninja/invoiceninja-import`](https://github.com/invoiceninja/invoiceninja-import) (reads QBO/Xero CSVs, generates the mapping config) or the built-in v5 Data → Import (field-mapping UI)
3. **The accountant step (don't skip it)**: after import, reconcile **opening A/R and A/P balances** (every outstanding QBO invoice must land in IN, none missing), map expense categories to IN's expense + vendor entities
4. **Run in parallel for 2-4 weeks**: keep QBO read-only; let IN complete one full billing cycle (a recurring invoice + a collection), reconcile, then cancel the QBO subscription (monthly tiers cancel at month-end; refund policy per Intuit's terms at cancellation time)

**Xero / FreshBooks refugees**: same CSV pipeline; note **Xero's CSV export covers only the last 12 months** — older history comes via the Xero API (the free quota is enough to pull it all) or paid export tooling; FreshBooks has no such limit. Bank statements require manual/OFX import on all three (no QBO-grade bank feed — see limit 2); after migration, make "bank → IN manual matching" a fixed 30-minute weekly ritual. It's actually *more* controllable than QBO's "auto-reconciliation black box" — you see every match.

**Solo developers / freelancers**: zero migration cost — build the client list, a Stripe payment link, a recurring-invoice template; 10 minutes to live, $0 license + ~$100/yr infrastructure, replacing the QBO Free (2-client cap) + Simple Start combo.

## 5. Four honest limits

1. **Elastic License v2 ≠ open source (not OSI)**: self-hosting, commercial use, and internal use are all free, but two red lines — **you may not resell IN itself as a managed SaaS to others** (the Extended Use clause) and you may not strip license/copyright notices. Compare this series: GoAlert is Apache-2.0 (fork/close-source integration with no copyleft duty), Plane is AGPL (fine internally, SaaS-ifying forces open-sourcing) — IN sits in between: **fine to use, not fine to resell**. The 9-year maintenance history + official Docker + active forum are what you get in return
2. **No QBO-grade bank feeds**: QBO Essentials+' bank direct connection (Intuit's bank partner network, auto-pull + auto-categorization) is a core selling point; IN does CSV / OFX import + manual matching. If your cash flow genuinely depends on automated statement matching, that's QBO's most compelling reason to stay — the pragmatic move for most small businesses: one bulk import per week, 15 minutes, done
3. **Payment gateways need your own merchant keys + fees pass through**: Stripe (~2.9%+30¢ per transaction), PayPal, etc. all require your own merchant account; multi-currency rates go through Open Exchange (free tier has call caps, fine for daily use). Note this fee applies on QBO too — and QBO's own payment processing is more expensive (~2.9%+30¢ while locking you into Intuit's channels). IN simply adds nothing on top; it doesn't make payments free
4. **Light-bookkeeping scope, not audit-grade accounting**: IN's reports (P&L / balance sheet / A-R & A-P / cash flow) cover 95% of small-business management accounting, but there's **no full double-entry audit trail** — statutory financial statements, tax filing, and external audit still need a CPA. Also **v4 → v5 is not an in-place upgrade** (explicit warning in the official docs): v4 installs need a clean install + import, with `mysqldump` before any upgrade

## 6. Four team routes

1. **Active QBO teams (the mainstream case)**: run the CSV pipeline from section 4, 2-4 week parallel run; afterwards the bill drops from $456-4,080/yr to ~$100-180/yr, and two QBO money faucets — the "extra user fee" and the "feature add-on fees" — close at once
2. **Xero / FreshBooks refugees**: CSV pipeline + Xero API for history; 30 minutes of weekly bank-statement manual matching in exchange for a 90% bill cut
3. **Solo developers' all-free route**: IN ($0) + Stripe collections (per-transaction, cheaper than QBO's payment channels) + [healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/) watching the IN instance (third container on the same 2C4G) — ~$100/yr total, zero platform fees on your billing
4. **4C8G full back office (lowest total bill)**: one 4C8G, four apps — IN (invoicing/bookkeeping) + [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/) (CRM, replaces HubSpot) + [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (docs, replaces Confluence/Notion) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring-status-page/) (status page) — all $0 license, bill is just VPS + R2 + domain ≈ $180-200/yr: a small company's entire "back-office bundle"

## Boundaries

- **25+ people + the Intuit accountant network (find-an-accountant / tax-filing ecosystem) + bank feeds + workflow automation + 24/7 official support** → QBO Advanced; the self-hosted ops cost + capability gaps outweigh the savings
- **Audit-grade books / statutory financials (external audit, public-company scope, complex multi-entity consolidation)** → CPA + a proper accounting system (IN reports can feed management accounts); for personal finance, [Firefly III](/en/post/firefly-iii-self-hosted-vps/) is the better fit
- **Zero-ops (no desire to run MySQL/certs/instances, even for ~$80/yr)** → IN's official cloud at invoiceninja.com (free tier caps clients, paid tiers are subscription, 2026-12 pricing), or just accept the QBO bill
- **Fewer than 3 clients and you only need an invoice tool** → QBO Free / a template service is fine; don't spin up a VPS for it

**In one line**: invoicing & bookkeeping is a quadruple-stacked SaaS — per-month subscription + per-seat tiers + feature add-ons + periodic price hikes; Invoice Ninja takes it back to ~$100/yr on one 2C4G box, at the cost of manual bank-feed work, light-bookkeeping scope, and a non-OSI Elastic license. For 1-25 person businesses, freelancers, and anyone without hard compliance requirements, that's the clean 78-96% bill reduction.

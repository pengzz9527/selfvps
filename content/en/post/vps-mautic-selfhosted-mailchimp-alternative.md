---
title: "$1,620-4,200/yr → ~$155-180/yr: Self-Host Mautic Open-Source Marketing Automation on a VPS — Retire the Mailchimp Per-Contact Tier Bill & the $350/mo Premium Floor (2027-01 US list cross-check: 10k contacts Standard $135/mo = $1,620/yr, Premium $350/mo = $4,200/yr; 50k Standard $450/mo; 100k = $800/mo = $9,600/yr; send caps 10x/12x/15x, unsubscribed contacts billable), One 2C4G/4C8G Box Fully Inclusive, Saving 89-96%"
date: 2027-01-01T10:20:00+08:00
lastmod: 2027-01-01T10:20:00+08:00
slug: vps-mautic-selfhosted-mailchimp-alternative
tags:
  - "mautic"
  - "marketing-automation"
  - "email-marketing"
  - "mailchimp-alternative"
  - "selfhosted"
draft: false
image: /images/posts/vps-mautic-selfhosted-mailchimp-alternative/featured-en.png
description: "Mautic (mautic/mautic, GPLv3, maintained since 2014, ~11,000 stars (2026-11 multi-source snapshot 10,951-11,015); 7.2.4 is current stable — 7.x series first released 2026-01, 7.2 = LTS line, requires PHP 8.2-8.5 + MySQL 8.4 / MariaDB 10.11+; 7.2.2 security release 2026-10-26 fixed campaign-import RCE + Twig sandbox escape + contact-lookup SQLi, CVE-2026-115190/191) is the self-hosted alternative to Mailchimp / Klaviyo-class marketing-automation SaaS. Marketing bills are the one SaaS line that scales linearly with your list size: Mailchimp 2027-01 verified list prices (mailchimp.com/pricing/marketing, cross-checked against four public reads 2026-11/12, USD monthly) — Free 0-250 contacts (500 sends/mo, 250/day), Essentials $13/mo (0-500) → $110/mo (5,001-10,000) → $385/mo (50k cap), Standard $20/mo (0-500) → $135/mo (10k) → $450/mo (50k) → $800/mo (100k cap), Premium from $350/mo (0-10k floor) → $620/mo regular at 25k (15% first-12-mo offer = $527) → 200k+ sales only; send caps = 10x/12x/15x contact tier; unsubscribed and non-subscribed contacts are billable; SMS is a paid add-on. Self-hosted fully inclusive = Hetzner 2C4G (~$80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $103/yr (4C8G full stack ~$180/yr); sending separate on Amazon SES us-east-1 $0.10/1,000 emails: 10k contacts × weekly newsletter ≈ 520k emails/yr ≈ $52/yr — total ~$155/yr, saving 90% of the Standard bill and 96% of Premium at 10k contacts, 93% at 50k, 93% at 100k. 30-minute deploy: official Docker image + MariaDB 2-container compose + SMTP (SES) + 4 cron jobs; contacts imported straight from the Mailchimp API/CSV. 4 honest limits (7.x is under a year old and the Marketplace installs plugins without validating version compatibility — official docs say test every plugin on staging; the PHP+MySQL stack is heavier than single-binary tools; no built-in high-deliverability mail infrastructure — SPF/DKIM/DMARC + domain warm-up are on you; GPLv3 with no vendor SLA, official managed hosting from ~€247.50/mo, ELTS from $2,000/yr non-member). 4 routes (Mailchimp 10k+ renewing within 90 days: stand up Mautic + SES, run 2 weeks in parallel, cancel before renewal; <1k contacts pure newsletter: use Listmonk single Go binary instead; e-commerce purchase attribution: Klaviyo's data model still wins; multi-channel SMS: Mautic SMS channel + Twilio instead of Mailchimp's paid add-on). Boundary: >200k contacts wanting sales pricing + dedicated sending IP, 24/7 vendor support / SSO / compliance reports → stay SaaS; <1k contacts → savings are marginal, Listmonk fits better."
---

# $1,620-4,200/yr → ~$155-180/yr: Self-Host Mautic Open-Source Marketing Automation on a VPS — Retire the Mailchimp Per-Contact Tier Bill & the $350/mo Premium Floor (2027-01 US list cross-check: 10k contacts Standard $135/mo = $1,620/yr, Premium $350/mo = $4,200/yr; 50k Standard $450/mo; 100k = $800/mo = $9,600/yr; send caps 10x/12x/15x, unsubscribed contacts billable), One 2C4G/4C8G Box Fully Inclusive, Saving 89-96%

This series has been working through SaaS bills line by line; up next is marketing — **marketing automation**. Almost every team running a newsletter, an online store, or a lead-gen funnel has a per-contact Mailchimp line: the list grows, the tier jumps, **unsubscribed contacts still bill**, and real automation flows mean either Essentials' 4-step cap or a hard leap to Premium at a $350/mo entry. The self-hosted alternative is [Mautic](https://github.com/mautic/mautic) (GPLv3, maintained since 2014, ~11,000 stars, 7.2.4 current stable) — $0 license, one 2C4G VPS at ~$103/yr all-inclusive for infrastructure, and a bill that **scales with actual send volume, not list size** (SES at $0.10/1,000 emails). [Listmonk](/en/post/vps-listmonk-selfhosted-email-marketing/) solves plain newsletter delivery; Mautic solves the layer above it — campaign orchestration, welcome flows, abandoned-cart flows, lead scoring, segments, multi-channel: what Mailchimp Standard/Premium actually sell.

## 1. The math: how Mailchimp's 2026/2027 list price works

Verified 2027-01 (mailchimp.com/pricing/marketing list prices, USD monthly, cross-checked against four public reads dated 2026-11-20 / 11-24 / 12-06 / 12-16):

- **Free: $0** — 0-250 contacts, 500 sends/mo (250/day), 1 audience, 1 seat; exceed a limit and sending pauses
- **Essentials** (3 seats, 10x send cap): 0-500 = **$13/mo**; 1,501-2,500 = $45/mo; 5,001-10,000 = **$110/mo**; caps at 50k = $385/mo
- **Standard** (5 seats, 12x send cap): 0-500 = **$20/mo**; 2,501-5,000 = $100/mo; 5,001-10,000 = **$135/mo**; 10,001-15,000 = $230/mo; 50k = $450/mo; caps at 100k = **$800/mo**
- **Premium** (unlimited seats, 15x send cap, SSO): **from $350/mo** (the 0-10k tier alone costs this much); 25k contacts regular price $620/mo (15% first-12-mo offer = $527/mo); 200k+ is sales-only
- **Three billing gotchas**: ① billed on **stored contacts** — unsubscribed/non-subscribed count unless you clean; ② monthly send cap = 10x/12x/15x of the contact tier, overage billed in add-on contact blocks (sending doesn't pause); ③ SMS/MMS is a paid add-on (MMS US/Canada only), transactional email is a separate add-on on Standard/Premium
- **Offers**: 15% off the first 12 months for 10k+ contacts (Essentials/Standard/Premium), regular price resumes at month 13; annual billing is sales-only for Standard/Premium at 10k+

**Scenario bills** (monthly × 12, regular price):

- 5,000 contacts, Standard = $100/mo = **$1,200/yr**
- 10,000 contacts, Standard = $135/mo = **$1,620/yr**; Premium = $350/mo = **$4,200/yr**
- 50,000 contacts, Standard = $450/mo = **$5,400/yr**
- 100,000 contacts, Standard = $800/mo = **$9,600/yr** (Standard stops at 100k; beyond is Premium sales pricing)

Counter-intuitive point: Premium's $350/mo **entry price** (0-10k contacts) is 2.6× Standard at 10k contacts ($135/mo) — you buy Premium for SSO / unlimited seats / customer success, not for volume. That is exactly the self-hosting gap.

## 2. What Mautic is: 13 years of open-source marketing automation

[Mautic](https://github.com/mautic/mautic) (mautic/mautic, **GPLv3**, first released 2014, ~11,000 stars (2026-11 snapshot 10,951-11,015), governed by the Open Source Collective) is a full marketing-automation platform that started on Drupal 8 and now runs on Symfony:

- **Campaign canvas**: drag-and-drop orchestration — triggers (segment / form / API) → decisions (opened, clicked, attribute conditions) → actions (send email, tag, score, webhook); **no step limit** (the Essentials 4-step cap doesn't exist here)
- **Segments/audiences**: dynamic segments (attributes + behavior + time windows); lead scoring/points built in
- **Forms + landing pages**: self-hosted (Mailchimp's embedded forms run its JS)
- **Multi-channel**: email core (templates + A/B); SMS/push/notifications via channel config or plugins
- **Integrations**: full REST API, outbound webhooks, CRM sync plugins (Salesforce/HubSpot class)
- **Multi-user roles** + audit; official managed hosting (Dropsolid) from ~€247.50/mo — note: **managed is not the $0 path; self-hosting is**

**Version line (2027-01)**:

| Version | Status | Requirements |
| --- | --- | --- |
| 5.2 (LTS) | security support ended 2026-06-30; ELTS paid extension from 2027 | PHP 8.1-8.3 |
| 6.0 (LTS) | security support until 2026-09-30 | PHP 8.3 |
| **7.2.4 (current stable)** | 7.x series first released 2026-01; 7.2 = LTS line | PHP 8.2-8.5 + MySQL 8.4 / MariaDB 10.11+ |
| 8.0.0-alpha | in development ("Antila Edition"), rolling releases | PHP 8.4+ |

7.2.2 (2026-10-26) was a security release: campaign-import RCE, Twig sandbox escape in theme templates, contact-lookup SQL injection (CVE-2026-115190/191) — all covered in 7.2.4. **Track the security releases**; that's limit #1 below.

## 3. Deploy: 30 minutes, two containers + four cron jobs

Sizing: **Hetzner 2C4G (~$80/yr)** covers 1-5k contacts (Mautic idle ~500MB, 1-2GB at campaign-trigger peaks); **4C8G (~$180/yr full-stack figure including R2 ~$8/yr + domain ~$15/yr)** for 10k+ or multi-channel. Official Docker image (mautic/mautic, 7.x line) + MariaDB 10.11 two-container compose behind a Caddy reverse proxy for HTTPS:

```yaml
# docker-compose.yml (sketch, see official docs for full version)
services:
  db:
    image: mariadb:10.11
    environment:
      MARIADB_ROOT_PASSWORD: <root>
      MARIADB_DATABASE: mautic
      MARIADB_USER: mautic
      MARIADB_PASSWORD: <dbpass>
    volumes: [dbdata:/var/lib/mysql]
  mautic:
    image: mautic:7.2
    depends_on: [db]
    environment:
      MAUTIC_DB_SERVER: db
      MAUTIC_DB_PORT: "3306"
      MAUTIC_DB_NAME: mautic
      MAUTIC_DB_USER: mautic
      MAUTIC_DB_PASSWORD: <dbpass>
      MAUTIC_TRUSTED_PROXIES: 172.16.0.0/12
      PHP_TIMEZONE: "America/New_York"
    ports: ["127.0.0.1:8080:80"]
volumes:
  dbdata:
```

- **Cron (4 jobs, hand-wired for bare-metal composer installs; the official image entrypoint ships them)**: `mautic:segments:update`, `mautic:campaigns:update`, `mautic:campaigns:trigger`, `mautic:messages:send`
- **SMTP / deliverability**: admin → configure → email → SMTP pointing at Amazon SES (`email-smtp.us-east-1.amazonaws.com:587`); **SPF/DKIM/DMARC on your own domain**, warm up a new sending domain for 2-4 weeks before scaling volume — deliverability is your job, see limit #3
- **Migration**: export from Mailchimp via API (`/contacts/all` + tags) or UI CSV → import into Mautic (contacts → lists, tags → tags); start with a 10% gray-scale send to validate link tracking + the unsubscribe page
- **Sending bill** (SES us-east-1 $0.10/1,000 emails, 2026-12 pricing): 10k contacts × weekly newsletter ≈ 520k emails/yr ≈ **$52/yr**; monthly ≈ $13/yr; 25k contacts weekly ≈ $130/yr. **Double the list, the sending bill doubles — still tens of dollars, while Mailchimp's bill jumps tiers**

## 4. Four honest limits

1. **7.x is under a year old and the ecosystem is catching up**: Marketplace plugins install via Composer **without version-compatibility validation — official docs say to test every plugin on staging**; back-to-back security releases (7.2.2/7.2.4: RCE / Twig sandbox / SQLi) are a real attack surface — either keep up with patches or you're running a known-vulnerable version.
2. **PHP+MySQL stack is heavier than binary tools**: 4 cron jobs + queue worker + composer/npm asset builds; 4C8G is the comfortable floor. Compare [Listmonk](/en/post/vps-listmonk-selfhosted-email-marketing/) (single Go binary, runs on 1C1G) — Mautic is the heavy rig; under 1k contacts it's overkill.
3. **No built-in high-deliverability mail infrastructure**: Mautic is an orchestrator, not an inbox. Mailchimp's sending IPs/domains carry warmed reputation; self-hosted you own SPF/DKIM/DMARC + warm-up discipline + complaint-rate monitoring. Misconfigured SPF means the junk folder — cap week-one volume.
4. **GPLv3 + no vendor SLA**: community edition is $0 but self-supported; the vendor path is Dropsolid managed hosting from ~€247.50/mo (now *more* than Mailchimp — don't go there) or ELTS extended security support from $2,000/yr (non-member) — the self-hosting value proposition assumes you are the operator.

## 5. Four routes (pick by your situation)

1. **Mailchimp 10k+, renewal inside 90 days**: stand up Mautic + SES on 2C4G/4C8G → run two weeks in parallel (same recipients on both sides, compare delivery + unsubscribe rates) → cancel before the renewal date (the 15% first-12-months offer and the month-13 price jump are the cost of dragging)
2. **<1k contacts, pure newsletter**: skip Mautic, use [Listmonk](/en/post/vps-listmonk-selfhosted-email-marketing/) (single Go binary + Postgres, 1C1G, $0-5/mo) — campaigns/subscribers/automation already covers it
3. **E-commerce purchase attribution (Shopify/WooCommerce)**: Klaviyo's data model (purchase/refund attribution, cohorts) is still the best in class; Mautic + WooCommerce plugin runs the flows but you lose attribution and prebuilt e-commerce templates — keep Klaviyo for e-commerce-heavy, move marketing-ops to Mautic
4. **Email + SMS multi-channel**: don't buy Mailchimp's opaque paid SMS add-on — Mautic SMS channel + Twilio (US outbound ~$0.0079/message, 10k messages/mo ≈ $79/mo) is transparent and per-usage

## Boundary: when to stay on SaaS

>200k contacts that want Mailchimp sales pricing + a dedicated sending IP; 24/7 vendor support / SSO / compliance reporting (Premium's actual value); or e-commerce attribution that depends on the Klaviyo ecosystem — in those cases the premium buys responsibility transfer. Everything else: the bigger and more "taken for granted" the list, the more this line belongs in a ~$155-180/yr self-hosted box.

---
title: "Self-Host Lago on a $3 VPS: A $0/Month Usage-Billing Engine That Replaces Chargebee Flow / Stripe Billing"
date: 2026-12-19T10:20:00+08:00
lastmod: 2026-12-19T10:20:00+08:00
slug: vps-lago-selfhosted-usage-billing-alternative
tags:
  - "lago"
  - "usage-billing"
  - "metering"
  - "invoicing"
  - "stripe-billing"
  - "chargebee"
  - "self-hosted"
  - "云省钱"
draft: false
image: /images/posts/vps-lago-selfhosted-usage-billing-alternative/featured-en.png
description: "Usage-based SaaS pricing became the default in 2026 — meter tokens, compute, and API calls for human and AI-agent customers. The billing platforms that do this (Chargebee Flow at $0+0.80% of billings or $99+0.65%, Stripe Billing at 0.7% PAYG, Recurly at $249+0.9% after $40K) charge you a cut of your own revenue. The open-source engine behind several of them, Lago (AGPLv3, getlago/lago, ~11k stars), self-hosts on a 2C4G VPS: api+worker+clock+front, Postgres, Valkey, gotenberg for invoice PDFs, and R2 for files. Flat ~$5-15/month infra vs 0.65-0.9% of invoiced revenue (at $100K/month billings that is $700-750/month of platform fees you delete, ~$8.5K/year). One-time secret generation (never regenerate on upgrades — keys make old encrypted data unreadable), pinned release tags, events with a mismatched external_subscription_id get ingested but silently not post-processed, AGPLv3 fine if you run Lago unmodified, and treat it as the financial system it is: nightly Postgres dumps + R2 invoice bucket. Card-processor fees (Stripe 2.9%+30c) remain — you save the platform fee, not the interchange. Self-host wins at ~$50K+/month billings or for data-residency/lock-in reasons; below that, the SaaS fee is small enough to skip."
---

# Self-Host Lago on a $3 VPS: A $0/Month Usage-Billing Engine That Replaces Chargebee Flow / Stripe Billing

**TL;DR — the one-paragraph version.** Lago is the open-source (AGPLv3) metering → pricing → invoicing engine that runs on top of your payment processor: you emit usage events, it computes invoices, and Stripe/Adyen/GoCardless actually move the money. It self-hosts on a 2C4G VPS for a flat **~$5–15/month**, independent of how much you bill. The SaaS billing platforms priced in December 2026 all scale with *your* revenue: **Chargebee Flow: $0 + 0.80%** of monthly invoicing (or **$99 + 0.65%**, breakeven at $66K), **Stripe Billing: 0.7%** pay-as-you-go (or $620/mo annual up to $100K then 0.67%), **Recurly Starter: $249 + 0.9%** after the first $40K each month. At **$100K/month of billings the platform fee alone is $700–750/month** — self-hosting deletes it. One honest caveat up front: **your card-processor fee (e.g. Stripe 2.9% + 30¢) is not part of this** — you save the *billing platform* fee, not interchange. The full walkthrough: cost math → architecture → 15-minute deploy on a VPS + R2 → wiring money in → 5 pitfalls.

## 1. Why 2026 is the year to self-host your billing engine

Three things converged this year:

- **Usage-based billing became the default.** Not just SaaS seats — you're metering tokens, GPU-seconds, API calls, and *AI-agent* customers that bill themselves. Lago's 2026 positioning is explicitly "agentic-first monetization infrastructure," and it ships per-token templates that replicate OpenAI-style pricing, plus MIT-licensed Agent SDKs and an MCP server.
- **The SaaS pricing pages got aggressive.** Chargebee killed its free Starter in August 2026 and replaced everything with "Flow": $0 + 0.80% or $99 + 0.65% of your *invoicing volume* — i.e. the bigger you win, the more the platform taxes you.
- **The engine is genuinely open source.** `getlago/lago` is AGPLv3, ~11k GitHub stars, a deployable Rails app (api + worker + clock + front) that runs in one Docker Compose file. It keeps metering, price catalog, credits/wallets, and invoicing *out of Stripe* — Stripe stays the payment processor, which is the right decoupling: your pricing model is yours, not a SaaS vendor's.

## 2. The math: platform fee % of revenue vs. a flat VPS bill

Prices below are the **published Dec-2026 rates** (checked 2026-11/12 from Chargebee's and Lago's pricing pages; Stripe/Recurly from the same Dec-2026 comparison tables).

| Platform | Published price (Dec 2026) | Cost @ $25K/mo billings | Cost @ $100K/mo | Cost @ $500K/mo |
|---|---|---|---|---|
| Chargebee Flow | $0 + 0.80%, or $99 + 0.65% (breakeven $66K) | $200 | $749 | $3,349 |
| Stripe Billing | 0.7% PAYG, or $620/mo (annual, up to $100K) then 0.67% | $175 | $620–700 | ~$3,500 |
| Recurly Starter | $249/mo + 0.9% after first $40K/mo | $249 | $789 | $4,389 |
| Lago Cloud (Launch) | First $100K billings free *once*, then 0.7%; first 5M events free *once*, then $20/M | ~$175 | ~$700 | ~$3,500 |
| **Self-hosted Lago (this post)** | AGPLv3, $0 license; 2C4G VPS + R2 | **~$5–15** | **~$5–15** | **~$5–15** |

The structural point: **billing platforms are priced as a percentage of your success.** At $25K/month the bill is trivial and SaaS is fine; at $100K+/month you are paying $700–790/month to a vendor to keep *your own pricing model*. Self-hosting turns that into a VPS + object-storage bill that does not grow with revenue. At $100K/month: **~$8.5K/year saved**, and the price catalog lives on your infrastructure.

Note the last column: even at $500K/month of billings, self-hosted infra is still under $15/month. The scaling ceiling you actually hit is events/sec, not dollars (§6).

## 3. Architecture on a 2C4G VPS

Lago's Compose stack:

| Component | Role | Notes |
|---|---|---|
| `api` | REST + GraphQL on :3000 | event ingestion, all reads |
| `worker` | Sidekiq background jobs | invoice generation, webhooks, PDF |
| `clock` | periodic billing runs | scheduled meter aggregation |
| `front` | UI on :80 | signup, plans, invoices, API keys |
| `postgres` | primary store + **default event store** | validated up to **~10K events/sec** |
| `valkey` | queue + cache | run separate instances for cache vs. queue in production |
| `gotenberg` | invoice PDF generation | reached via `LAGO_PDF_URL` (default `http://pdf:3000`) |
| S3-compatible (R2) | invoice PDFs, exports | `LAGO_AWS_S3_*` env vars; R2 egress is $0 |

**RAM: 4 GB is comfortable; 2 GB works with 2–4 GB swap.** Everything except the event store is small and boring — this is not a stateful-distributed-system project. High-volume path: per-organization opt-in to a **ClickHouse event store** fed by a Kafka/Redpanda pipeline, for billions of events and sub-second aggregation — you do *not* need it at the VPS scale this post targets.

## 4. Deploy in ~15 minutes

Provision a 2C4G VPS (Hetzner/DO/Lightsail, 20–40 GB disk), install Docker + Compose, then:

```bash
# 1. Code at the latest *release tag* — never :latest, never main
git clone https://github.com/getlago/lago.git && cd lago
git fetch --tags
git checkout $(git describe --tags --abbrev=0)

# 2. Generate secrets ONCE (re-running keeps existing values)
touch .env && chmod 600 .env
[ -n "$(tail -c1 .env)" ] && echo >> .env
grep -q '^LAGO_RSA_PRIVATE_KEY=*** .env || echo "LAGO_RSA_PRIVATE_KEY=*** genrsa 2048 | openssl base64 -A)\"" >> .env
grep -q '^SECRET_KEY_BASE=*** .env || echo "SECRET_KEY_BASE=$(openssl rand -hex 64)" >> .env
for key in LAGO_ENCRYPTION_PRIMARY_KEY LAGO_ENCRYPTION_DETERMINISTIC_KEY LAGO_ENCRYPTION_KEY_DERIVATION_SALT; do
  grep -q "^${key}=." .env || echo "${key}=$(openssl rand -hex 32)" >> .env
done
```

Then add to `.env` (or the compose env block):

```bash
# Object storage for invoices/exports — R2 works as S3-compatible
LAGO_AWS_S3_ENDPOINT=https://<ACCOUNT>.r2.cloudflarestorage.com
LAGO_AWS_S3_REGION=auto
LAGO_AWS_S3_BUCKET=lago-invoices
LAGO_AWS_S3_ACCESS_KEY_ID=***
LAGO_AWS_S3_SECRET_ACCESS_KEY=***

# Outbound email (SES / SendGrid / Mailgun; auth=login + STARTTLS are the defaults)
LAGO_FROM_EMAIL=billing@yourdomain.com
LAGO_SMTP_ADDRESS=... LAGO_SMTP_PORT=587 LAGO_SMTP_USERNAME=*** LAGO_SMTP_PASSWORD=***

# URLs behind your TLS proxy
LAGO_API_URL=https://billing.yourdomain.com
LAGO_FRONT_URL=https://billing.yourdomain.com
```

```bash
docker compose up -d
# open https://billing.yourdomain.com, sign up (org name / email / password)
# grab the API key from the UI: Developer → API keys
```

Putting Caddy/Traefik in front is the usual move from this site's [Caddy](/en/post/caddy-docker-reverse-proxy/) posts — one `tls yourdomain.com` line and you're done. For a **throwaway staging instance**, the docs ship a one-liner: `docker run -d --name lago --stop-timeout 40 -v lago_data:/data -p 80:80 -p 3000:3000 getlago/lago:latest` (all-in-one image, test/staging only; `--stop-timeout 40` lets queued jobs drain instead of being killed mid-invoice).

## 5. Wire the money in

1. **Payment provider:** UI → Settings → connect Stripe (test mode first, then production keys). Adyen and GoCardless are also supported — that's the point of the decoupling.
2. **Billable metrics + plan:** define a metric (e.g. `ai_inference`, per-event with filters on `model`/`type` — the docs ship a "replicate OpenAI pricing" template) and a plan combining a subscription component with usage components.
3. **Emit events** from your application:

```python
import requests, time, uuid

LAGO = "https://billing.yourdomain.com"
KEY  = "lago_api_key_..."

def emit(code: str, sub_id: str, props: dict, txn: str | None = None) -> None:
    r = requests.post(
        f"{LAGO}/api/v1/events",
        headers={"Authorization": f"Bearer {KEY}"},
        json={"event": {
            "transaction_id": txn or str(uuid.uuid4()),  # dedupe key — replay-safe
            "external_subscription_id": sub_id,
            "code": code,
            "timestamp": int(time.time()),
            "properties": props,          # e.g. {"model": "8k", "type": "input", "tokens": 820}
        }},
        timeout=10,
    )
    r.raise_for_status()

emit("ai_inference", "sub_8832", {"model": "8k", "type": "input", "tokens": 820})
```

The equivalent `curl` is `POST $LAGO_URL/api/v1/events` with the same `event` object. `transaction_id` gives you idempotency — retries won't double-bill. Guard backfill floods with `LAGO_EVENTS_MAX_PAST_DAYS` / `LAGO_EVENTS_MAX_FUTURE_HOURS`.

4. **Webhooks back to your app** for invoice/payment lifecycle events: `LAGO_WEBHOOK_ATTEMPTS` is 3 by default; signatures are verified with your `LAGO_RSA_PRIVATE_KEY`.

## 6. The 5 pitfalls (read before your first invoice)

1. **Never regenerate the secrets on an upgrade.** The docs' key-generation block writes *new* encryption keys — re-running it after install makes previously encrypted data unreadable (the v1.58.0 migration note calls this out explicitly). Generate once at install; on upgrades just `docker compose pull && docker compose up -d` with the *same* `.env`.
2. **Pin release tags.** The Compose files track `latest` by convention, but the docs say don't use it in production — checkout a release tag (§4 step 1) and re-checkout before every upgrade.
3. **Orphaned events fail silently.** An event whose `external_subscription_id` matches no *active* Lago subscription is ingested but **not post-processed** — no error, it just never lands on an invoice. Verify the subscription exists and is active before you ship events in bulk.
4. **AGPLv3 is fine — if unmodified.** Running Lago as-is to bill your own customers is the normal case and carries no obligation. If you *modify* Lago and offer it as a network service, AGPLv3 requires publishing your modifications. (The Agent SDKs and MCP server ship under MIT, so your integration code is unaffected.)
5. **This is your financial system — back it up like one.** Nightly Postgres dumps (or PITR) **plus** the R2 invoice bucket; test restores quarterly. The [restic → S3/R2 pipeline](/en/post/vps-restic-automated-backup-s3/) post on this site is the pattern, and [R2](/en/post/cloudflare-r2-zero-egress/) keeps egress at $0.

**Scaling headroom:** the default Postgres event store is validated to ~10K events/sec — that's 864M events/day, which is more than enough for a long time. Past that, the per-organization ClickHouse store (Kafka/Redpanda pipeline) is the documented path; don't flip it after events already exist without running the provided migration recipe.

## 7. When to stay on SaaS

Lago Cloud's Launch plan is 0.7% after a one-time first-$100K free — same rate as Stripe Billing PAYG. If you bill **under ~$50K/month**, that's a $14–350/month line item, and owning Postgres + R2 + TLS + on-call is not worth it. Self-hosting wins when: (a) you bill **$50K+/month** and the 0.65–0.9% is eating $350–900+/month, (b) billing data must stay in your jurisdiction/infra (data residency), or (c) you refuse vendor lock-in on the one system that defines your pricing. Below those thresholds, pay the SaaS and spend the saved hours on product.

*Related:* [self-hosted Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/) (the same "delete the SaaS bill" pattern, applied to error tracking), [restic automated backups to S3/R2](/en/post/vps-restic-automated-backup-s3/), [Cloudflare R2 zero-egress](/en/post/cloudflare-r2-zero-egress/).

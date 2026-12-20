---
title: "$3,348/yr → ~$70/yr: Self-Host Fider on a VPS — Open-Source Feedback & Roadmap Voting That Replaces Canny/UserVoice/Productboard Per-User and Per-Seat Billing, Public Roadmap + Email Inbox + API All Yours"
date: 2026-12-20T10:20:00+08:00
lastmod: 2026-12-20T10:20:00+08:00
slug: vps-fider-selfhosted-feedback-roadmap-alternative
tags:
  - "fider"
  - "feedback"
  - "roadmap"
  - "selfhosted"
  - "docker"
  - "postgres"
  - "caddy"
  - "product-management"
draft: false
image: /images/posts/vps-fider-selfhosted-feedback-roadmap-alternative/featured.png
description: "Fider (getfider/fider, AGPL-3.0, single Go container, 4,690 stars, pinned v0.42.0 released 2026-12-04) is an open-source feedback collection + roadmap voting platform: public roadmap + user voting + email/Slack/Discord inboxes + Jira/Linear/Trello/ClickUp integrations + REST API + built-in analytics. On a 2C4G VPS it replaces Canny Pro (500 tracked users, $279/mo annual = $3,348/yr), UserVoice Launch ($1,000/mo = $12,000/yr), and Productboard (5 makers x $19 = $1,140/yr) for $0 license cost, saving 94-99%. 20-minute deploy: getfider/fider:stable + postgres:17-alpine, port 3000 loopback + Caddy ACME edge, first /admin visit creates the admin. Five pitfalls (:stable is a floating tag with 50 releases of migration history, back up before upgrades; feedback@ without SPF/DKIM lands in spam; Postgres is the only data source, skip the backup and you lose roadmap history; weak JWT_SECRET allows forged logins; public board anonymous voting invites vote-padding bots). Boundaries: <=25 tracked users -> Canny Free; need SSO/SLA/audit -> Canny Business/UserVoice; need HubSpot/Salesforce deep integration -> Productboard Enterprise."
---

# $3,348/yr → ~$70/yr: Self-Host Fider on a VPS — Open-Source Feedback & Roadmap Voting That Replaces Canny/UserVoice/Productboard Per-User and Per-Seat Billing, Public Roadmap + Email Inbox + API All Yours

This series has already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/)'s meeting scheduling, [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/)'s team wiki, [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/)'s project management, [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/)'s local inference, [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/)'s customer support, [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/)'s e-signatures, [Mattermost](/en/post/vps-mattermost-selfhosted-slack-alternative/)'s team IM, [Appsmith](/en/post/vps-appsmith-selfhosted-retool-alternative/)'s internal tooling, [Twenty](/en/post/vps-twenty-selfhosted-crm-alternative/)'s CRM, [Airbyte](/en/post/vps-airbyte-selfhosted-fivetran-alternative/)'s data sync, [Sentry](/en/post/vps-sentry-selfhosted-error-tracking-alternative/)'s error tracking, [Postiz](/en/post/vps-postiz-selfhosted-social-scheduler-alternative/)'s social scheduling, and [Lago](/en/post/vps-lago-selfhosted-usage-billing-alternative/)'s usage billing into our own rack. One bill still hides inside product/growth teams — the one that sounds "unimportant" but hurts the most when you try to cut it: **user feedback and roadmap voting**. These tools tax you in two ways: Canny bills by "tracked users" (customers who vote or comment) — the more active your audience, the pricier it gets; UserVoice doesn't even publish pricing and starts at $1,000/month. This post does the math first, then puts the whole capability on your own 2C4G VPS for $0 with Fider.

## 1. The math: a 5-person team + 500 tracked users on SaaS

Scenario: a 5-person product team maintaining one public roadmap, with 500 "tracked users" (registered users who have voted, commented, or submitted ideas). December 2026 list prices:

| Option | List price | Annualized |
|------|------|------|
| Canny Pro | $279/mo (annual billing, 500 tracked-user tier) | **$3,348** |
| Canny Free | $0 (cap of 25 tracked users) | >25 forces Pro |
| UserVoice Launch | $1,000/mo (annual billing) | **$12,000** |
| Productboard Plus | 5 makers × $19/mo (annual) | **$1,140** (no customer metering, per-internal-seat) |
| Fider self-hosted | 2C4G VPS ≈ $70/yr + domain/SSL $0 | **~$70** |

Key numbers:

- **Canny tiers by tracked users**: $79/mo @100 → $279/mo @500 → $529/mo @1,000 → $1,079/mo @5,000 (all annual-billing prices). Your audience gets more active, your bill goes up. Fider has no such metering at all.
- **UserVoice is quote-only, "talk to sales"**: entry Launch is $12,000/yr annual (monthly billing costs 20% more), Business is $22,000/yr. Aimed at large customer bases; small teams are out of reach.
- **Productboard bills per "maker"** (internal operators): 5 PMs = $1,140/yr, customers aren't metered — so if you have many PMs but few active customers, Productboard can be cheaper than Canny. But it's a seat tax: every extra PM adds another bill.
- **Fider self-hosted**: $70/yr for the VPS, permanently $0 in license fees. Saves **97.9%** vs Canny, **99.4%** vs UserVoice, **93.9%** vs Productboard — and cost is **fully decoupled from user activity**: 1,000 tracked users or 50,000, the bill is the same.

## 2. What Fider is, and whether it substitutes

Fider ([getfider/fider](https://github.com/getfider/fider), created 2017, single Go container, AGPL-3.0, 4,690★ / 885 forks, last push 2026-12-14) is a "feedback collection + priority voting" platform:

- **Public roadmap board**: a public page where users submit ideas, vote, and comment; the board *is* your product roadmap
- **Email inbox**: forward a dedicated mailbox (e.g. feedback@yourdomain.com) to Fider — emails automatically become roadmap items
- **Slack/Discord inbox**: forward team channels, and discussions aggregate into ideas
- **Integrations**: two-way sync with Jira / Linear / Trello / ClickUp / Notion, Zapier/Make, REST API + Webhooks
- **Built-in analytics**: user engagement, votes, comment funnels
- **Zero seat tax**: unlimited users, unlimited ideas, unlimited votes — the fundamental difference from Canny (per tracked user) and Productboard (per seat)

Everything Canny offers at the core (boards, voting, integrations, API) is covered by Fider; what Canny adds on top is SSO, SaaS SLA, and commercial support — none of which matter in a self-hosted setup. UserVoice's "customer account linkage / revenue data" is an enterprise feature, out of range for small teams.

## 3. 20-minute deploy: 2C4G VPS + getfider/fider:stable (pinned v0.42.0)

### 3.1 Machine prep

- 2C4G / 20GB VPS (Fider itself is ~50MB RAM — 1C2G works — headroom is for Postgres + Caddy)
- Docker Engine 28 + Compose v2 plugin
- Domain A record `feedback.yourdomain.com` → VPS IP, 80/443 open (Caddy auto-cert)

### 3.2 Install (pinned v0.42.0)

`/var/fider/docker-compose.yml`:

```yaml
services:
  db:
    restart: always
    image: postgres:17-alpine
    environment:
      POSTGRES_USER: fider
      POSTGRES_PASSWORD: <strong-password>
    volumes:
      - /var/fider/pg_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U fider"]
      interval: 10s
      timeout: 5s
      retries: 5
  app:
    restart: always
    image: getfider/fider:stable    # = v0.42.0 as of 2026-12-04; pin an explicit tag in production
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:3000:3000"       # loopback only, Caddy edge in front
    environment:
      BASE_URL: https://feedback.yourdomain.com
      DATABASE_URL: postgres://fider:<strong-password>@db:5432/fider?sslmode=disable
      JWT_SECRET: <64-hex from openssl rand -hex 32>
      # Email notifications + inbox (Fider sends mail with this; feedback@ forwarding depends on it too)
      EMAIL_NOREPLY: no-reply@yourdomain.com
      EMAIL_SMTP_HOST: smtp.yourdomain.com
      EMAIL_SMTP_PORT: "587"
      EMAIL_SMTP_USERNAME: no-reply@yourdomain.com
      EMAIL_SMTP_PASSWORD: <smtp-password>
      EMAIL_SMTP_ENABLE_STARTTLS: "true"
```

```bash
cd /var/fider && docker compose pull && docker compose up -d
```

First visit to `https://feedback.yourdomain.com`: **the first registered account becomes the site owner**, and `/admin` unlocks administration (boards, integrations, vote limits, email inbox binding).

### 3.3 Loopback reverse proxy (Caddy edge, series standard)

`/etc/caddy/Caddyfile`:

```
feedback.yourdomain.com {
    reverse_proxy 127.0.0.1:3000
}
```

Caddy does ACME automatically — zero cert management; 3000 is loopback-only, external attack surface = 0.

### 3.4 Verification

1. `curl -I https://feedback.yourdomain.com` → 200
2. Create a board in /admin, submit 1 idea + 2 votes → visible on the public page
3. Forward an email into Fider's email inbox → it becomes a roadmap item automatically (tagged "via email")

## 4. Monitoring + backup trio (series standard)

```bash
# 1. Uptime Kuma external ping (series standard):
#    target https://feedback.yourdomain.com, expect 200, 60s interval, alert after 3 fails
# 2. In-container health check (already in compose): wget -qO- http://localhost:3000/ (30s)
# 3. Postgres health check: pg_isready -U fider (10s)
```

Backups (all data lives in Postgres, tens of MB total — daily fulls are enough):

```bash
# /etc/cron.daily/fider-backup (series-standard tar pipeline, ship to R2)
pg_dump -Fc -U fider fider -f /var/backups/fider/$(date +%F).dump
rclone copy /var/backups/fider/ r2:backups/fider/
# Keep 4 weeks of dailies + 12 months of monthlies locally; R2 lifecycle prunes the rest
```

Restore drill: point a fresh instance's DATABASE_URL at a `pg_restore`d database and verify board/vote/idea counts match production. **Do it quarterly**, not "when it breaks."

## 5. Five pitfalls

1. **`:stable` is a floating tag, with 50 releases of migration history**. Fider runs DB migrations automatically at startup; some are irreversible. Upgrade procedure: full `pg_dump` → read the changelog → verify on a test instance → swap the tag in production. In production compose, pin an explicit tag (e.g. `:v0.42.0`) instead of bare `:stable`.
2. **feedback@ email inbox without SPF/DKIM = straight to spam**. Fider's email inbox is a "dedicated mailbox forwarding" mechanism; without a proper SPF record (`v=spf1 ...`) for your domain, Fider's verification emails and admin reminders get classified as spam and users never see them. Verify once with a third-party inbox tester after deploy.
3. **Postgres is the single source of truth**. The Fider container is stateless — votes, comments, users, boards all live in Postgres. Skip pg_dump in the backup trio and you can relaunch the app but lose the roadmap history. Silver lining: the data is tiny, daily backups cost ~nothing.
4. **Weak `JWT_SECRET` = anyone can forge a login**. Fider sessions are JWTs; a weak or empty secret ("123456", "secret") lets anyone craft a valid admin token. Generate once with `openssl rand -hex 32`, store it in a secrets file; on leak, rotate and force re-login.
5. **Public board + anonymous voting = an open door for vote-padding bots**. The public roadmap gets crawled by SEO bots; with anonymous voting enabled, padding scripts show up. In /admin disable "allow anonymous voting" or cap votes per user; once the public page gets traffic, add a Cloudflare layer for rate limiting (the Fider container ships without IP rate limiting by default).

## 6. Version note

Pinned `getfider/fider:stable` (= v0.42.0, released 2026-12-04) + `postgres:17-alpine`, verified 2026-12-20. Repo last pushed 2026-12-14, 4,690 stars. License is AGPL-3.0: **internal use or serving an unmodified build is fine; only modified code exposed as a SaaS triggers the copyleft obligation**. Before upgrading, read the release changelog (50 releases, frequent migrations) — and always back up first.

## 7. Boundaries: when to stay on SaaS

- **Tracked users ≤ 25** → Canny Free ($0, 25 tracked users + unlimited ideas) is enough; don't stand up a service.
- **Need SSO/SAML/SLA/compliance audit** → Canny Business (from $1,079/mo at 5,000+ users) or UserVoice; the self-hosted version has no SLA, and you are the oncall.
- **Need deep HubSpot/Salesforce integration (revenue attribution)** → Productboard Enterprise; Fider's integration ecosystem stops at Jira/Linear/Trello/ClickUp/Zapier.
- **Just want to record feedback, no public voting page** → a Notion/Airtable template is enough — no service at all.
- **Want managed hosting but hate the metering** → Fider Cloud (has a free tier): not metered by tracked users, more generous than Canny Free — a fine transition option.

Next in the series: more "per-seat taxation" SaaS moved into the home rack.

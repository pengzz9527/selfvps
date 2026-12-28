---
title: "$2,520-12,600/yr → ~$100/yr: Self-Host GoAlert On-Call Paging on a VPS — the Open-Source PagerDuty Alternative That Kills Per-Seat Tax + Event Quotas + Annual-Prepay Platform Tiers, One 2C4G Box Covers 10-50-Person Rotations & Escalations, Saving 96-99%"
date: 2026-12-28T10:20:00+08:00
lastmod: 2026-12-28T10:20:00+08:00
slug: vps-goalert-selfhosted-pagerduty-alternative
tags:
  - "goalert"
  - "pagerduty-alternative"
  - "opsgenie-alternative"
  - "on-call"
  - "alerting"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-goalert-selfhosted-pagerduty-alternative/featured-en.png
description: "GoAlert (target/goalert, Apache-2.0, single Go binary + Postgres: on-call rotations + automated escalations + SMS/voice/push notifications) is the only actively maintained mainstream open-source pager left after Grafana OnCall OSS was archived in 2026-03 — a $0-license PagerDuty/Opsgenie replacement on a 2C4G VPS. PagerDuty 2026-12 list prices (pagerduty.com/pricing, third-party 2026-12-09 snapshot; the page changed twice since 2026-11-03, check dates before quoting any PagerDuty number: Free $0 capped at 5 users / 100 SMS per month, Professional $21/user/mo annual — $2,520/yr for 10 users, $12,600/yr for 50 — with no published prices for the AIOps noise-reduction or AI add-ons; the PD Reliability Platform above Professional is annual-prepay only: Starter $2,800/yr (5 seats, limited-time 10, 5,000 events), Essential $12,000/yr (25 seats), Plus $48,000/yr (50 seats); event billing counts every accepted trigger/resolve including duplicate re-sends, with overage on unpublished credits that expire annually; Opsgenie ended sales 2025-06-04 — legacy Standard $19.95/user/mo annual, and Atlassian is pushing JSM Premium at ~$53.30/agent/mo). Self-hosted = Hetzner 2C4G (~$80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $100/yr all-in, saving 96-99%. 30-minute deploy: two-container docker compose (postgres:17 + goalert/goalert:v0.35.0, official PG 17+ recommendation, pgcrypto extension, three env vars GOALERT_DB_URL / GOALERT_DATA_ENCRYPTION_KEY / GOALERT_PUBLIC_URL, first admin via goalert add-user --admin, Caddy auto-TLS, pinned to v0.35.0 released 2026-09 with multi-ack escalation steps, private contact methods, and a database-driven job queue). Four honest limits (SMS/voice require your own Twilio account — no free channel, and Twilio-routed SMS to Chinese mobile numbers needs verification with unreliable delivery, so lead with email + mobile push + Slack; no native SAML/SCIM — enterprise IdP via OIDC/Dex bridge, no user directory sync; slow release cadence, roughly one major per year, and a thinning OSS pager ecosystem (OnCall archived) — pin the version, Apache-2.0 makes forking painless; no built-in public status page or AIOps — do noise reduction in the Alertmanager layer (group_by/inhibit/silence) and pair Uptime Kuma for the status page). Four team paths (point Prometheus Alertmanager webhooks at GoAlert service endpoints, zero monitoring-stack changes; Opsgenie refugees rebuild rotations/escalations in 1-2 hours; PagerDuty users stop shipping events to PD, repoint monitoring, move the status page to Kuma; GoAlert + Uptime Kuma + healthchecks all on one 2C4G box for ~$100/yr all-in). Boundaries: <10 people / no 24/7 on-call -> PagerDuty Free (5 users, 100 SMS/mo) is enough, don't self-host; >50 people or SAML SSO + SCIM + audit compliance (SOC2/HIPAA) + contractual SLA -> PagerDuty Reliability Platform; want AIOps noise reduction + AI incident management -> stay on PagerDuty; zero-ops (no desire to run PG/certs) -> Grafana Cloud IRM / Better Stack."
---

# $2,520-12,600/yr → ~$100/yr: Self-Host GoAlert On-Call Paging on a VPS — the Open-Source PagerDuty Alternative That Kills Per-Seat Tax + Event Quotas + Annual-Prepay Platform Tiers, One 2C4G Box Covers 10-50-Person Rotations & Escalations, Saving 96-99%

This series has been dismantling the per-seat tax on SaaS piece by piece; now it's the most painful and most overlooked line in ops — **on-call paging**. [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/) replaced Okta, [PostHog](/en/post/vps-posthog-selfhosted-product-analytics-alternative/) replaced Mixpanel, but the 24/7 pipeline of "who gets paged when the alarm fires" still runs on PagerDuty for most teams: $2,520/yr for 10 people, $12,600/yr for 50 — and since October 2026 PagerDuty sells everything above the per-user tier as **annual-prepay-only** Reliability Platform tiers ($2,800-$48,000/yr) with events billed per "accepted trigger/resolve" — duplicate alerts and events inside maintenance windows all count. Meanwhile the open-source camp lost two players: Atlassian ended Opsgenie sales on 2025-06-04, and the self-hostable version of Grafana OnCall was archived in 2026-03. The active mainstream option left is GoAlert (target/goalert, Apache-2.0) — one Go binary + Postgres, $0 license, all-in ~$100/yr on a 2C4G VPS.

## 1. The math: how PagerDuty / Opsgenie charge in 2026-12

Scenario: a 10-50 person product/infra team with 24/7 on-call rotations, currently paying:

- **PagerDuty 2026-12 list prices** (pagerduty.com/pricing, third-party 2026-12-09 snapshot; **the pricing page changed twice since 2026-11-03 — check the date on any PagerDuty number you quote**):
  - **Free $0**: 5 users cap, 1 on-call schedule, 1 escalation policy, **100 SMS/voice notifications per month**, 3 months of history
  - **Professional $21/user/mo (annual) / $25 (monthly)**: unlimited schedules, SSO, one external status page (250 subscribers), 1 year of history; **but AIOps noise reduction and AI (Advance) are add-ons with no published price** (listed at $699/mo and $415/mo in Oct 2026, since unpriced). 10 users = **$2,520/yr**, 50 users = **$12,600/yr**
  - **PD Reliability Platform (replaces the old Business/Enterprise tiers from 2026-10, annual-prepay only, no monthly option)**:
    - Starter **$2,800/yr**: 5 seats (limited-time 10), 5,000 events/yr, 1,000 AI actions
    - Essential **$12,000/yr**: 25 seats, 25,000 events/yr, 5,000 AI actions, Expert Services required from this tier
    - Plus **$48,000/yr**: 50 seats, 150,000 events/yr, 16,000 AI actions
    - Ultimate: custom pricing (500 seats)
  - **Event billing basis** (per the product terms): every accepted event counts — repeated triggers, resolves for already-resolved alerts, events dropped by dedup/suppression/rules, and events sent during maintenance windows. One alert firing and later resolving = at least 2 events; every re-send while it stays open = 1 more. Overage is paid in "credits" (unpublished, volume-tiered), and **unused annual allowances expire**
- **Opsgenie 2026-12 status**: Atlassian **ended sales 2025-06-04** (existing customers in a migration window), pushing Jira Service Management (Premium from ~$53.30/agent/mo, 2026 third-party snapshot); legacy list prices (1-25 user band) were Essentials $9.45 / Standard **$19.95** / Enterprise $31.90 per user/mo annual (+$2-2.25 monthly) — 10 users on Standard = $2,394/yr, and "migrating" now usually means JSM or PagerDuty at roughly double the per-seat price

The math (Professional annual / Opsgenie legacy annual × headcount × 12 vs self-hosted):

| Team size | PagerDuty Professional | PagerDuty Platform (matching tier) | Opsgenie Standard (legacy) | Self-hosted GoAlert (all-in) |
|---|---|---|---|---|
| 10 people | **$2,520/yr** | Starter $2,800/yr (5 seats, limited-time 10) | $2,394/yr | **~$100/yr** |
| 20 people | $5,040/yr | Essential $12,000/yr (25 seats) | $4,788/yr | **~$100/yr** |
| 50 people | **$12,600/yr** | Plus $48,000/yr (50 seats) | $11,970/yr | **~$100/yr** |

Self-hosted all-in costs (Hetzner 2026-12 list):

- **Hetzner 2C4G VPS (~$80/yr)**: GoAlert's only hard dependency is Postgres. One Go binary runs the engine + web + API; 2C4G is comfortable for 10-50 person scale (it starts on 1C2G). Postgres on the same box or same VPS
- **R2 backups ~$8/yr**: daily encrypted `pg_dump`
- **Domain ~$15/yr**: one A record for oncall.example.com
- **Optional Twilio** (SMS/voice): US SMS ~$0.008/message, voice ~$0.01/min (2026 list prices, international destinations cost more; Twilio-routed SMS to Chinese mobile numbers needs carrier verification and delivery quality is unreliable) — a small team using SMS/voice heavily is typically <$200/yr; email + mobile push + Slack only costs $0 in channel fees

**Total ≈ $100/yr → 96% saved at 10 people ($2,520→$100), 99% at 50 ($12,600→$100)**. Headcount 10→50 multiplies the PagerDuty bill 5× while the self-hosted bill doesn't move — on-call paging is pure per-head linear pricing, and the tier-contract + event-quota double charge is least justified here.

## 2. What GoAlert is: an Apache-2.0 open-source paging system

- **target/goalert, Apache-2.0** (originally a HashiCorp project, now maintained by Target's engineering team; latest release **v0.35.0, September 2026**: multi-ack escalation steps, private contact methods, an alerts view on escalation policies, richer webhook payloads, database-driven job queue; building from source needs Go 1.26). Apache-2.0 means no copyleft obligations for forking, commercial use, or closed integration — friendlier than Plane's AGPL for "internal tooling"
- **Single Go binary + Postgres**: official Docker Hub image `goalert/goalert` (plus a `goalert/demo` image you can boot with admin/admin123 for integration testing); the only hard dependency is PG (official recommendation: PG 17+, `pgcrypto` extension); optional `--api-only` multi-instance mode (1 engine + N API instances across availability zones) and native DB switchover with an official DR guide
- **Rotations**: custom periods (hourly/daily/weekly/arbitrary length), overrides, **temporary schedules with coverage-gap detection (v0.35: gaps raise an error you can explicitly bypass)**, iCal subscription feeds (Google/Outlook calendar sync), one-tap shift swap in the app
- **Escalation policies**: multi-level chains (service → rotation → individual/team), per-level escalation and acknowledgement windows; **new in v0.35: multi-ack steps** — every person activated at that level must individually acknowledge before notifications stop (primary/secondary pairs, onboarding shadows, "whole team on call" for major incidents; off by default, opt-in per step)
- **Notification channels**: email (SMTP), SMS + voice calls (**your own Twilio account**, Messaging Service SID supported, voice menu can ack/transfer), **official mobile apps (iOS/Android) with push** (point the app at your instance), Slack interactive messages (ack/escalate/close buttons on alert posts), webhooks
- **Alert ingress**: one webhook endpoint per service (`/api/v2/integrations/webhook/<ServiceKey>`), built-in SMTP ingress (`--smtp-listen` on port 9025 + MX record — email `oncall@alerts.example.com` to create an alert), Mailgun webhooks; **message bundling is on by default** (multiple alerts on one service in a short window collapse into one message)
- **Heartbeats**: dead-man's switches — watch your monitor itself (the "Prometheus is down and nobody knows" case) with periodic pings; timeout pages
- **SLA**: per-service target response/resolution SLAs + monthly SLA reports for on-call retros
- **Admin surface**: REST + GraphQL admin API (script users/services/policies), audit log, basic auth + TOTP 2FA, GitHub OAuth / OIDC (Dex bridges SAML/LDAP or any IdP)

**Ecosystem note**: with Opsgenie's sales ended 2025-06 and Grafana OnCall OSS archived 2026-03 (Grafana IRM now pure commercial), the mainstream open-source pager field is basically just GoAlert (plus community editions like OneUptime that skew incident-management). Picking GoAlert isn't "the winner of a comparison" — it's "the active major option that's still alive," which is itself one of the four honest limits below.

## 3. 30-minute deploy: one 2C4G box + Postgres

Prereqs: Hetzner 2C4G (or equivalent), Docker + docker compose, Caddy (or Nginx), a domain like oncall.example.com.

**1. Directory and env vars**

```bash
mkdir -p /opt/goalert && cd /opt/goalert
cat > .env <<EOF
GOALERT_PG_PASS=<32 random chars>
GOALERT_ENC_KEY=<32 random chars>
EOF
```

**2. Compose file (two containers, pinned to v0.35.0)**

```yaml
# /opt/goalert/docker-compose.yml
services:
  postgres:
    image: postgres:17
    restart: unless-stopped
    environment:
      POSTGRES_DB: goalert
      POSTGRES_USER: goalert
      POSTGRES_PASSWORD: ${GOALERT_PG_PASS}
    volumes:
      - pgdata:/var/lib/postgresql/data
  goalert:
    image: goalert/goalert:v0.35.0   # pin the version, don't use latest
    restart: unless-stopped
    depends_on: [postgres]
    environment:
      GOALERT_DB_URL: postgres://goalert:***@postgres:5432/goalert
      GOALERT_PUBLIC_URL: https://oncall.example.com
      GOALERT_DATA_ENCRYPTION_KEY: ${GOALERT_ENC_KEY}
    ports:
      - "127.0.0.1:8081:8081"        # bind locally, TLS via Caddy
volumes:
  pgdata:
```

> After first Postgres init, enable `pgcrypto` (GoAlert tries to create the extension itself on first start, but that needs elevated privileges; a superuser-initialized DB usually succeeds automatically):
> `docker compose exec postgres psql -U goalert -d goalert -c "CREATE EXTENSION IF NOT EXISTS pgcrypto;"`

**3. First admin** (run once, from inside the container; afterwards enable SSO/OIDC in the UI and turn off basic login)

```bash
docker compose exec goalert goalert add-user \
  --db-url "postgres://goalert:***@postgres:5432/goalert" \
  --admin --user admin --email admin@example.com
# prompts for a password
```

**4. TLS (Caddyfile)**

```
oncall.example.com {
    reverse_proxy 127.0.0.1:8081
}
```

`curl https://oncall.example.com/healthz` returning 200 means done. Whole box uses ~300-500MB RAM.

**5. Daily backup (pg_dump → R2)**

```bash
# /etc/cron.d/goalert-backup
0 3 * * * root cd /opt/goalert && docker compose exec -T postgres \
  pg_dump -Fc goalert | rclone rcat r2:backup/goalert/goalert-$(date +\%F).pgdump
```

**6. SMS/voice (optional, Admin → Twilio section)**: enter your own Twilio Account SID/Token (optionally a Messaging Service SID), then add SMS/Voice contact methods in each user's profile. Not touching Twilio? Email + mobile app push + Slack costs $0 in channel fees.

## 4. Wire it into monitoring: one Alertmanager webhook away

**Prometheus Alertmanager** (the official docs ship a template):

```yaml
# /etc/prometheus/alertmanager.yml
route:
  group_by: [service, alertname]
  group_wait: 60s
  group_interval: 5m
  repeat_interval: 4h
  receiver: goalert
receivers:
  - name: goalert
    webhook_configs:
      - url: https://oncall.example.com/api/v2/integrations/webhook/<ServiceKey>
        send_resolved: true
inhibit_rules:
  - source_matchers: [severity="critical"]
    target_matchers: [severity="warning"]
    equal: [service]
```

- **Do noise reduction in Alertmanager, not in the pager**: `group_by` (same service + alertname collapses), `inhibit` (critical suppresses warning), `silence` (maintenance windows) — this is exactly the "noise reduction" PagerDuty sells as a paid AIOps add-on; in the self-hosted stack it's monitoring-layer config, $0
- **Email ingress**: for teams that don't want to touch monitoring, GoAlert's built-in SMTP ingress — add `--smtp-listen=0.0.0.0:9025 --email-integration-domain=alerts.example.com` plus an MX record, and `oncall@alerts.example.com` creates alerts from email; or use the Mailgun webhook endpoint (`/api/v2/mailgun/incoming`)
- **Heartbeat backstop**: Prometheus itself dies → Uptime Kuma / healthchecks pings GoAlert's heartbeat endpoint from the outside; the pager has its own dead-man's switch
- **SLA retro**: set target response/resolution SLAs per service; the monthly report shows which service missed and which escalation level sat longest

## 5. Four honest limits

1. **No free SMS/voice channel**: GoAlert's SMS/voice go through **your own Twilio account** (the software is free, the carrier minutes aren't). US-numbered SMS at ~$0.008/message is fine; **Twilio-routed SMS to Chinese mobile numbers requires carrier verification and delivery is unreliable** — the pragmatic setup for CN-based teams = email + mobile app push (official iOS/Android apps) + Slack/DingTalk (webhook relay) as the primary channels, reserving SMS/voice for P0 escalations of core on-call
2. **No native SAML/SCIM, no user directory sync**: enterprise IdP goes through OIDC (GitHub OAuth/OIDC are first-class; SAML/LDAP via a Dex bridge); users are created by an admin's `add-user` or self-service registration — no directory sync. Acceptable for a 10-50 person internal team; not for 50+ with hard compliance (see boundaries)
3. **Slow release cadence + a thinning OSS pager ecosystem**: v0.34.1 → v0.35.0 took about a year (2026-09), maintained by a small Target engineering team; with OnCall OSS archived and Opsgenie gone, open-source pager options are narrow. **Mitigations**: pin v0.35.0, `pg_dump` + staging drill before upgrades (7 new migrations auto-apply, including new DB triggers), and Apache-2.0 means forking and continuing development is always legal
4. **No built-in public status page, no AIOps**: PagerDuty Professional ships one status page (250 subscribers); the Platform ships private pages + AIOps noise reduction — GoAlert has neither. Pair [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring-status-page/) for the status page (third container on the same VPS) and Alertmanager for noise reduction — equivalent functionality at $0

## 6. Four team paths

1. **Prometheus/Alertmanager shops (smoothest)**: zero monitoring-stack changes — point Alertmanager's `webhook_configs` from the PagerDuty endpoint to GoAlert service webhooks (3 lines of config). No historical events to migrate: a pager stores current/recent state; the history value lives on the Prometheus side. Rebuild rotations and escalation policies in the UI (~1-2 hours at 10-50 person scale)
2. **Opsgenie refugees (post 2025-06 EOL)**: Atlassian's official path is JSM (Premium ~$53.30/agent/mo, ~2.7× legacy Standard); the self-hosted path = swap each monitoring tool's event channel from the Opsgenie API key to GoAlert service webhooks, rebuild rotations/overrides/escalations in 1-2 hours, leave historical tickets in JSM/Confluence
3. **PagerDuty migration**: stop shipping events to PD (repoint monitoring at GoAlert); move the PD status page to Uptime Kuma; export PD event-API history for archival if you want it. Don't assume GoAlert natively replaces PD's AIOps noise reduction — reproduce it at the Alertmanager rule layer (group_by/inhibit/silence + maintenance-window silences)
4. **The full stack on one box (cheapest)**: a 2C4G running three — GoAlert (paging) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring-status-page/) (status page + external heartbeats) + [healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/) (cron dead-man's) — plus this series' [VictoriaMetrics](/en/post/vps-victoriametrics-selfhosted-metrics-store/) and [SigNoz](/en/post/vps-signoz-selfhosted-apm-datadog-replacement/): the entire observability + on-call chain at $0 license, and the only line items left are VPS + R2 + domain ≈ $100/yr

## Boundaries

- **<10 people / no 24/7 on-call** → PagerDuty Free (5 users, 100 SMS/mo) is enough; don't self-host — the hidden cost of maintaining Postgres + certs + the instance exceeds the software fee
- **>50 people, or SAML SSO + SCIM + audit compliance (SOC2/HIPAA) + contractual SLA** → PagerDuty Reliability Platform (Essential/Plus); a self-hosted box can't carry that compliance surface
- **You want AIOps noise reduction + AI incident management (auto-summaries/action suggestions)** → stay on the PagerDuty Platform (AI actions are quota-metered); GoAlert is a pager, not an AIOps platform
- **Zero-ops demand (no desire to run PG/certs/instances, even at $80/yr)** → Grafana Cloud IRM / Better Stack free entry tiers, or just accept the PagerDuty bill

**Bottom line**: on-call paging is SaaS pricing triple-stacked — per-head linear + event re-billing + annual prepay. GoAlert collapses it to ~$100/yr on one 2C4G VPS, at the cost of self-providing Twilio for SMS and owning the compliance surface yourself. For a 10-50 person internal team on a Prometheus/Alertmanager stack with no hard compliance mandate, that's the most economical combination in the field.

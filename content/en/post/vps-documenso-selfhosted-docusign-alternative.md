---
title: "Self-Host Documenso on a VPS: Open-Source E-Signatures That Replace DocuSign ($4,500/yr → $360/yr)"
date: 2026-12-11T09:00:00+08:00
lastmod: 2026-12-11T09:00:00+08:00
slug: vps-documenso-selfhosted-docusign-alternative
tags:
  - "documenso"
  - "docusign"
  - "esignature"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-documenso-selfhosted-docusign-alternative/featured-en.png
description: "A 15-seat team on DocuSign Standard (prepaid) pays $4,500/year; the Personal tier is only $10/user/month but caps at 5 envelopes/month, which a shared team blows through instantly. Documenso is an open-source (AGPLv3) e-signature platform you run yourself: a Docker Compose stack of app + worker + Postgres + Redis keeps the entire signing flow on your own VPS — SMTP delivery, PKCS#12 digital signature certificates, REST API + webhooks, templates and signing order — covering 95% of what DocuSign Standard does. This post walks the full deployment on a 2C4G VPS: pin v2.22.0, Caddy ACME reverse proxy with port 3000 bound to loopback only, openssl-generated cert.p12 mounted with chown 1001 + chmod 400, and BACKGROUND_JOBS_PROVIDER=local so the stack has zero dependency on Inngest SaaS. Monitoring: Kuma HTTP probe, disk >80% alert, 26-hour Healthchecks dead-man switch. Backup: daily restic to Cloudflare R2 (per-GB pricing, $0 egress), pg_dump first, monthly restore drills on a clean machine. VPS cost ~$30/month = $360/year — 92% off DocuSign. Includes a DocuSign pricing breakdown, upgrade/rollback strategy, 5 pitfalls, and when to stay on the commercial service."
---

We already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-confluence-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-jira-alternative-selfhosted/) (project management), [vLLM](/en/post/vps-vllm-open-webui-selfhosted-llm/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-mautic-alternative/) (support) and [AnythingLLM](/en/post/vps-anythingllm-selfhosted-glean-alternative/) (search) to our own metal. One SaaS invoice still bleeds money every month without much noticing: **e-signatures**. Contracts, NDAs, onboarding docs, vendor quotes — dozens of signing envelopes a year. Today we close the last gap: **self-host Documenso to replace DocuSign.**

## 1. The math: what a 15-person team pays DocuSign

DocuSign's published pricing (2026):

| Plan | Price | Key limit |
| --- | --- | --- |
| Personal | ~$10/user/mo (annual) | **5 envelopes/month** — effectively solo-only |
| Standard, prepaid | ~$25/user/mo (annual) | 100 base envelopes/mo/user |
| Standard, monthly | ~$45/user/mo | Same, monthly premium |
| Business Pro, prepaid | ~$40/user/mo+ | Extra fields, bulk, API quotas |
| Enhanced / compliance tiers | more | Audit trails, eIDAS levels |

The binding constraint isn't price, it's **envelope quotas**. Personal gives 5 envelopes/month; one teammate sending three files in a week and you're over. Standard's 100/mo/user is fine until premium fields, API packs and bulk sends start metering separately. A 15-seat team on Standard prepaid:

```
15 users × $25/user/mo × 12 months = $4,500/year
```

On Business Pro annual: 15 × $40 × 12 = **$7,200/year** — and that's before premium fields, API packs and audit-log exports.

The self-hosted option:

```
2C4G VPS ($20–30/mo, this series' usual tier) ≈ $300/year
+ domain $10/yr + R2 backup (a few GB) ≈ $15/year
= about $360/year all-in
```

**$4,500 → $360, a 92% cut; 95% vs Business Pro.** And signed files, templates and accounts all live on your own VPS — which compliance-sensitive teams actually prefer.

## 2. What Documenso is, and whether it's enough

[Documenso](https://github.com/documenso/documenso) is an open-source (AGPLv3) e-signature platform, explicitly positioned as a self-hosted DocuSign. Capability check:

| Need | DocuSign Standard | Documenso |
| --- | --- | --- |
| Send signing envelopes (email link) | ✅ | ✅ |
| Signing order / multi-party | ✅ | ✅ |
| Drag-and-drop signature/date/text fields | ✅ | ✅ |
| Templates & bulk send | tiered | ✅ |
| Digital signature certificate (PDF) | ✅ | ✅ (self-issued PKCS#12) |
| Branding (logo/theme) | tiered | ✅ free |
| REST API + webhooks | metered | ✅ free |
| 2FA / SSO (OIDC/SAML) | tiered | 2FA ✅ / SSO limited in community |
| Multi-region compliance (eIDAS/ESIGN) | their selling point | depends on your deployment |

It's a Next.js + TypeScript app; the official images are `app` (web + API), `worker` (background jobs) and `database` (Postgres 15), with Redis for the queue and MinIO/S3 optional for file storage. Resource needs are modest — 1 vCPU + 2 GB minimum, 2 vCPU + 4 GB recommended — exactly this series' 2C4G tier.

The verdict in one line: **for standard internal use (send, sign, archive, API integrations) Documenso fully covers it; for hard regulatory compliance (banking/healthcare audit tiers) or 1,000+ envelopes/day, stay on DocuSign Enhanced.**

## 3. Deployment: 30 minutes on a 2C4G VPS + Docker Compose

### 3.1 Machine prep

Same as the series: Hetzner CX22-class (2C4G+), Ubuntu 24.04, Docker installed.

```bash
sudo apt install -y caddy openssl
sudo useradd -r -m caddy
sudo systemctl enable --now caddy
```

### 3.2 Layout

```
/opt/documenso/
├── compose.yaml
├── .env
├── cert.p12          # digital signature cert (openssl)
└── data/             # local file storage (when not using MinIO)
```

### 3.3 Docker Compose (pinned version)

**Version strategy first:** as of 2026-12-11 the stable release is **v2.22.0 (published 2026-11-13, four weeks stable)**; v2.23.0 shipped today, and per this series' rule we **don't chase day-of releases** — give it two weeks of community issue tracking before following the patch. Pin tags in compose, never `:latest`:

```yaml
services:
  app:
    image: documenso/app:v2.22.0
    pull: always
    restart: unless-stopped
    depends_on:
      - worker
      - database
      - redis
    volumes:
      - /opt/documenso:/opt/documenso   # data + signing cert + file storage
    environment:
      NEXT_PUBLIC_WEBAPP_URL: https://esign.example.com
      NEXT_PUBLIC_API_URL: https://esign.example.com
      NEXT_PRIVATE_INTERNAL_WEBAPP_URL: http://localhost:3000
      NEXT_PRIVATE_INTERNAL_API_URL: http://localhost:3000
      NEXTAUTH_URL: https://esign.example.com
      NEXTAUTH_SECRET: ${NEXTAUTH_SECRET}
      NEXT_PRIVATE_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_DIRECT_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_ENCRYPTION_KEY_SECONDARY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_REDIS_URL: redis://redis:6379
      NEXT_PRIVATE_SIGNING_LOCAL_FILE_PATH: /opt/documenso/cert.p12
      NEXT_PRIVATE_SIGNING_PASSPHRASE: ${SIGNING_PASSPHRASE}
      SMTP_CONNECTION_URL: ${SMTP_URL}
      NEXT_PUBLIC_DEFAULT_LOCALE: en
    ports:
      - "127.0.0.1:3000:3000"            # key: loopback only, Caddy proxies in
    healthcheck:
      test: curl -f http://localhost:3000/healthcheck || exit 1
      start_period: 10m
      timeout: 10s
      interval: 30s
      retries: 10

  worker:
    image: documenso/worker:v2.22.0
    pull: always
    restart: unless-stopped
    depends_on:
      - database
      - redis
    volumes:
      - /opt/documenso:/opt/documenso
    environment:
      NEXT_PRIVATE_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_DIRECT_DATABASE_URL: postgresql://postgres:${PG_PASSWORD}@database:5432/postgres
      NEXT_PRIVATE_ENCRYPTION_KEY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_ENCRYPTION_KEY_SECONDARY: ${ENCRYPTION_KEY}
      NEXT_PRIVATE_REDIS_URL: redis://redis:6379
      NEXT_PRIVATE_SIGNING_LOCAL_FILE_PATH: /opt/documenso/cert.p12
      NEXT_PRIVATE_SIGNING_PASSPHRASE: ${SIGNING_PASSPHRASE}
      BACKGROUND_JOBS_PROVIDER: local     # key: local queue, no Inngest SaaS fallback

  database:
    image: postgres:15
    restart: unless-stopped
    environment:
      POSTGRES_PASSWORD: ${PG_PASSWORD}
    volumes:
      - /opt/documenso/data/db:/var/lib/postgresql/data
    healthcheck:
      test: pg_isready -U postgres || exit 1
      interval: 10s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7
    restart: unless-stopped
    volumes:
      - /opt/documenso/data/redis:/data
```

`.env` (generate 32-char secrets):

```bash
cat > /opt/documenso/.env <<'EOF'
PG_PASSWORD=<strong-password>
NEXTAUTH_SECRET=$(openssl rand -hex 16)
ENCRYPTION_KEY=$(openssl rand -hex 16)
SIGNING_PASSPHRASE=<strong-password>
SMTP_URL=smtp://signing-mail@smtp.example.com:465
EOF
chmod 600 /opt/documenso/.env
```

> File storage defaults to the `/opt/documenso` volume (archived signed PDFs) — fine for a single node. Scale it up and point `NEXT_PRIVATE_S3_*` at R2/MinIO; the compose barely changes.

### 3.4 PKCS#12 signing certificate (the step everyone skips)

Documenso applies its digital PDF signature with a P12 cert, read from `/opt/documenso/cert.p12` by default:

```bash
cd /opt/documenso
openssl req -x509 -newkey rsa:2048 -nodes -days 3650 \
  -keyout signing.key -out signing.crt \
  -subj "/C=US/ST=CA/CN=Your Company Inc."
openssl pkcs12 -export -out cert.p12 -inkey signing.key -in signing.crt \
  -passout pass:'<value-of-SIGNING_PASSPHRASE>'
rm -f signing.key signing.crt
chown 1001:1001 cert.p12     # app user inside the official image is uid=1001
chmod 400 cert.p12
```

**Two failure modes:** cert missing or path wrong — the service boots, but signed PDFs come out without a digital signature, so anything you hand off is effectively unsigned; wrong passphrase — the worker fails at the "sign the PDF" stage, after the envelope has already gone out.

### 3.5 Caddy ACME + reverse proxy

`/etc/caddy/Caddyfile`:

```
esign.example.com {
    encode zstd gzip
    header Cache-Control "no-store"
    reverse_proxy 127.0.0.1:3000
}
```

```bash
sudo systemctl reload caddy
docker compose up -d
curl -sI https://esign.example.com/healthcheck | head -1   # expect 200
```

First boot takes up to 10 minutes to init the database; the first registered account becomes admin. After SMTP is configured, send a test envelope to yourself and verify: the link opens, fields are draggable, the PDF lands on disk, and the webhook fires.

## 4. Monitoring & backup

### 4.1 Monitoring: three probes

| Probe | Target | Cadence | On failure |
| --- | --- | --- | --- |
| Kuma HTTP (this series' home-built) | `https://esign.example.com/healthcheck` | 1/min | Telegram alert |
| Disk >80% | signed-PDF archive is the main growth source | 5 min | Telegram alert |
| Healthchecks dead-man | restic job pings daily at 03:00; **no ping within 26h = backup is dead** | daily | Telegram alert |

### 4.2 Backup: restic → R2 ($0 egress)

E-signature data has three parts, with distinct restore priorities: **database (accounts/envelopes/templates) > file volume (signed PDFs) > cert (regenerable from keys, but back it up anyway).**

```bash
#!/usr/bin/env bash
# /root/bin/documenso-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) logical pg_dump first (friendlier across PG major upgrades / clean restores)
docker compose -f /opt/documenso/compose.yaml exec -T database \
  pg_dump -U postgres postgres \
  | gzip > /opt/documenso/data/backup/documenso-$(date +%F).sql.gz

# 2) restic the whole volume
restic -r r2:bucket backup /opt/documenso/data /opt/documenso/cert.p12 \
  --tag "documenso-$(date +%F)"
restic forget --tag "documenso-*" --keep-daily 7 --keep-weekly 4 --prune
curl -s "https://hc.example.com/ping/documenso-backup"
```

```bash
mkdir -p /opt/documenso/data/backup
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/documenso-backup.sh >> /var/log/documenso-backup.log 2>&1" ) | crontab -
```

Restore drill: once a month, `restic restore` + `gunzip | psql` on a clean 2C4G instance; verify an old account logs in and a historical envelope opens.

### 4.3 Cost

```
Backup 2–5 GB/month (signed PDFs) → R2 standard $0.015/GB-mo ≈ $0.08/mo, $0 egress
```

## 5. Five pitfalls and the boundary

### Pitfall 1: exposing port 3000 = a free multi-tenant signing service for the internet

The `127.0.0.1:3000:3000` binding **is not optional**. Change it to `0.0.0.0` and your time-limited signing links become scan targets — strangers start pumping envelopes through your instance.

### Pitfall 2: default background jobs run on Inngest SaaS — "self-hosted" isn't fully self-contained

Documenso defaults to `BACKGROUND_JOBS_PROVIDER=inngest`, which dispatches queue jobs to Inngest's cloud — half your core flow still runs in someone else's datacenter. The worker must explicitly set `local` (3.3 does), with `NEXT_PRIVATE_REDIS_URL` pointing at your Redis, for a truly self-contained stack.

### Pitfall 3: upgrading without keeping the old image = no rollback path

After pinning `:v2.22.0`, before moving to `:v2.23.0` run `docker pull documenso/worker:v2.22.0` and confirm the old tag is local; then it's a one-line compose change, and you can be back in 10 minutes. DB migrations are one-way — **re-run the pg_dump from 4.2 before every upgrade**; the logical backup is your exit ramp if a migration fails.

### Pitfall 4: SMTP port 25 is blocked upstream — signing emails never leave

Many VPS providers block outbound 25. Use 465/587 + TLS or an SMTP relay; otherwise the whole flow dies silently at "recipient never got the link."

### Pitfall 5: AGPL internal-use boundary

Documenso is AGPLv3: internal use (whole company) triggers no open-sourcing duty; **but if you offer the signing service externally as a SaaS, AGPL's network-interaction clause bites** — evaluate the source-disclosure duty. For third-party webhook integrations, verify signatures and handle retries idempotently.

### When to stay on DocuSign

- Regulated industries (finance/healthcare) needing vendor-level audit & compliance backing → DocuSign Enhanced;
- 500+ envelopes/day, need multi-active/SLA → commercial is less hassle;
- Pure personal use (a file or two a year) → Personal at $10/mo is cheaper than a VPS, don't bother.

## 6. Version & upgrade path

- **Currently pinned: v2.22.0** (published 2026-11-13, four weeks stable as of publication);
- v2.23.0 (2026-12-11): read the release notes and community issues before following — this series' rule is **no day-of releases**;
- check for new tags with `docker pull` every two weeks; upgrade window Sunday 02:00, re-run pg_dump first, keep the old tag for 7 days.

## Wrap-up

One more box ticked on the self-hosting list: **Documenso replaces DocuSign, $4,500/yr → $360/yr.** Scheduling (Cal.com), wiki (Docmost), project management (OpenProject), LLM (vLLM), support (Chatwoot), search (AnythingLLM), e-signatures (Documenso) — seven SaaS blocks now live on the same 2C4G VPS, and the annual invoice dropped from five figures to three.

Next post candidate: extract the "three-probe monitoring + restic/R2 backup" pattern into a standalone repo as a reusable VPS ops baseline.

---
title: "Self-Host Mattermost on a VPS: Open-Source Team Chat That Replaces Slack ($2,700/yr → $360/yr, $0 for AI)"
date: 2026-12-11T21:00:00+08:00
lastmod: 2026-12-11T21:00:00+08:00
slug: vps-mattermost-selfhosted-slack-alternative
tags:
  - "mattermost"
  - "slack"
  - "teamchat"
  - "selfhosted"
  - "docker"
  - "llm"
draft: false
image: /images/posts/vps-mattermost-selfhosted-slack-alternative/featured-en.png
description: "A 15-seat team that wants Slack AI (daily recaps, AI summaries, advanced AI search) is stuck on Business+ at $15/user/mo annual = $2,700/yr; Pro at $7.25/user/mo strips that AI. Slack's AI is seat-priced — the bigger the team, the steeper the bill. Mattermost is an open-source (Team Edition is MIT-licensed) team chat: one Go binary + PostgreSQL + a Caddy reverse proxy keeps every message, file, and channel on your own VPS. This post walks the full deployment on a 2C4G VPS: pin mattermost-team-edition:12.1.0 + postgres:18-alpine, Caddy ACME proxy with port 8065 bound to loopback only, container uid=2000 mounting six data volumes, telemetry off. The key move is pointing the official Agents plugin (Copilot) at your existing Ollama/vLLM OpenAI-compatible endpoint via host-gateway, and turning off \"Use Responses API\" since local servers only speak Chat Completions — which grows a $0-marginal-cost LLM copilot into team chat: channel summaries, unread aggregation, semantic AI search, and MCP tool-calling, all on your own model. Monitoring: Kuma HTTP probe on /api/v4/system/ping, disk >80% alert, 26-hour Healthchecks dead-man. Backup: daily restic of pg_dump -Fc + data volumes to Cloudflare R2 (per-GB pricing, $0 egress). VPS ~$30/month = $360/year — 87% off Slack Business+. Includes a Slack pricing breakdown (with the AI tiers), Mattermost edition boundaries, upgrade/rollback strategy, 5 pitfalls, and when to stay on Slack."
---

We already moved [Cal.com](/en/post/vps-calcom-selfhosted-calendly-alternative/) (scheduling), [Docmost](/en/post/vps-docmost-selfhosted-confluence-notion-alternative/) (team wiki), [OpenProject](/en/post/vps-openproject-selfhosted-asana-monday-alternative/) (project management), [vLLM](/en/post/vps-vllm-selfhosted-llm-inference-api/) (LLM inference), [Chatwoot](/en/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) (support), [AnythingLLM](/en/post/vps-anythingllm-selfhosted-glean-alternative/) (search), and [Documenso](/en/post/vps-documenso-selfhosted-docusign-alternative/) (e-signatures) to our own metal. One SaaS invoice still bleeds money every month without much noticing: **team chat**.

The subtle part of that invoice is that **the AI is locked into the premium tiers**. Slack's daily recaps, AI conversation summaries, advanced AI search, and the tokenless Slackbot all live in Business+/Enterprise+, priced per seat. The bigger the team and the more AI you want, the steeper the bill. Today we close that gap: **self-host Mattermost to replace Slack, and wire the "AI copilot" to your own LLM at $0 marginal cost.**

## 1. The math: what a 15-person team pays Slack (including the AI)

Slack's published pricing (2026):

| Plan | Annual | Monthly | Key limit / value |
| --- | --- | --- | --- |
| Free | $0 | $0 | **90-day history**, up to 10 apps, 1:1 huddles only |
| Pro | ~$7.25/user/mo | ~$8.75/user/mo | Unlimited history/apps, group huddles, Workflow Builder; **basic AI** |
| Business+ | ~$15/user/mo | ~$18/user/mo | Advanced AI (recaps/summaries/advanced search), SAML SSO, SCIM, DLP |
| Enterprise+ | ~$45/seat/mo (public reference) | Contact sales | Enterprise search, multi-SAML, unlimited workspaces, HIPAA, unlimited Slackbot |

The real gate isn't price, it's the **AI tier**: Pro only gets the basic Slackbot; the useful AI (daily recaps, AI summaries, advanced AI search, tokenless Slackbot priced at $540/user/yr = $45/user/mo) sits in Business+/Enterprise+. A 15-seat team that wants "Slack with AI" on Business+ annual:

```
15 users × $15/user/mo × 12 months = $2,700/yr
```

Monthly billing ($18/user/mo) makes it 15 × $18 × 12 = **$3,240/yr** — and that's just chat; advanced AI search, CRM rows, and higher workflow tiers bill on top.

The self-hosted option:

```
2C4G VPS ($20~30/mo, this series' usual tier) ≈ $300/yr
+ domain $10/yr + R2 backup (a few GB, $0.01/mo tier) ≈ $15/yr
= ~$360/yr
+ AI copilot = reuse the existing Ollama/vLLM inference box from this series, $0 marginal
```

**$2,700 → $360, 87% off.** And chat data, files, and accounts all live on your own VPS. More importantly: **the AI that Slack sells per seat is $0 on Mattermost + your own LLM** (the model runs on a box already up 24/7, no extra charge). Grow the team from 15 to 150 seats and neither chat nor AI cost scales linearly with headcount.

## 2. What Mattermost is, and whether it's enough

[Mattermost](https://mattermost.com) is an open-source team chat / collaboration platform — a single Go binary, positioned as a self-hosted Slack. In 2026 it ships in a few editions; know which one you need first:

| Edition | Price | License | For | Key limits |
| --- | --- | --- | --- | --- |
| **Team Edition** | Free | MIT (compiled) | <250 active users, no SSO | **No SSO** (GitLab SSO removed in v11), single server |
| **Entry** | Free | Commercial (free EE mode, no license key) | <50 users wanting SSO, eval | Full features but rate-limited: 10,000-message history cap, no compliance/HA, community support |
| **Professional** | Paid (per-seat annual) | Commercial | ≤250 users, SSO/AD-LDAP, vendor support | Single server, ≤250 |
| **Enterprise / Advanced** | Paid | Commercial | Regulated, HA, air-gapped, >250 users | Unlimited seats, contact sales |

The tech stack is simple: **one Go binary + PostgreSQL** (v12.0+ requires PG15+; v11.7 needs PG14). The official `mattermost/docker` Compose repo runs the `mattermost-team-edition` image + Postgres, optionally with Nginx in front. Footprint is small — the vendor's own sizing says 1–1,000 users need 1 vCPU + 2 GB for Mattermost alone (add Postgres memory on top) — comfortably inside this series' usual 2C4G tier.

One-line verdict: **standard internal team use (channels, DMs, threads, huddles/Calls, files, app/bot integrations, an AI copilot) is fully covered by Team Edition; if you need SSO/compliance/audit/HA or >250 users, go Entry/Professional/Enterprise or stay on Slack.**

## 3. Deployment: 30 minutes on a 2C4G VPS + Docker Compose

### 3.1 Machine prep

Same as the series: Hetzner CX22 / equivalent (2C4G up), Ubuntu 24.04, Docker installed.

```bash
sudo apt install -y caddy
sudo systemctl enable --now caddy
```

> If you're also running Ollama/vLLM, keep it on the **inference box** ([the vLLM post](/en/post/vps-vllm-selfhosted-llm-inference-api/)) rather than cramming it into this 2C4G box — separate chat and inference, and both stay stable.

### 3.2 Layout

```
/opt/mattermost/
├── compose.yaml
├── .env
└── volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
```

### 3.3 Docker Compose (pinned version)

**Version policy first**: as of 2026-12-11 the latest stable is **v12.1 (released 2026-11-16, 4 weeks in)**; the ESR line is v11.7. Per this series' habit we **don't chase the day's release** — pin `12.1.0`, never `:latest`:

```yaml
services:
  postgres:
    image: postgres:18-alpine          # v12 wants PG15+; official compose default is PG18, clear of EOL for years
    restart: unless-stopped
    security_opt:
      - no-new-privileges:true
    environment:
      POSTGRES_USER: mmuser
      POSTGRES_PASSWORD: ${PG_PASSWORD}
      POSTGRES_DB: mattermost
      TZ: ${TZ:-UTC}
    volumes:
      - /opt/mattermost/volumes/db:/var/lib/postgresql/data
    mem_limit: 1600m                   # 2C4G: give the DB 1.5G
    cpus: 2
    healthcheck:
      test: pg_isready -U mmuser -d mattermost || exit 1
      interval: 10s
      timeout: 5s
      retries: 5

  mattermost:
    image: mattermost/mattermost-team-edition:12.1.0
    pull: always
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    security_opt:
      - no-new-privileges:true
    environment:
      MM_SQLSETTINGS_DRIVERNAME: postgres
      MM_SQLSETTINGS_DATASOURCE: postgres://mmuser:${PG_PASSWORD}@postgres:5432/mattermost?sslmode=disable&connect_timeout=10
      MM_SERVICESETTINGS_SITEURL: https://chat.example.com
      MM_SERVICESETTINGS_ENABLEOPENSERVER: "false"
      MM_TELEMETRYSETTINGS_ENABLETELEMETRY: "false"    # key: telemetry off, data stays in the room
      MM_LOGSETTINGS_ENABLECONSOLE: "true"
      MM_LOGSETTINGS_ENABLEFILE: "true"
    volumes:
      - /opt/mattermost/volumes/app/mattermost/config:/mattermost/config
      - /opt/mattermost/volumes/app/mattermost/data:/mattermost/data
      - /opt/mattermost/volumes/app/mattermost/logs:/mattermost/logs
      - /opt/mattermost/volumes/app/mattermost/plugins:/mattermost/plugins
      - /opt/mattermost/volumes/app/mattermost/client/plugins:/mattermost/client/plugins
      - /opt/mattermost/volumes/app/mattermost/bleve-indexes:/mattermost/bleve-indexes
    extra_hosts:
      - "host.docker.internal:host-gateway"   # key: reach the host's Ollama/vLLM from inside the container
    ports:
      - "127.0.0.1:8065:8065"                # key: loopback only, Caddy proxies in
    mem_limit: 2000m
    cpus: 2
    user: "2000:2000"                        # official image app user uid=2000
    healthcheck:
      test: curl -fsS http://localhost:8065/api/v4/system/ping || exit 1
      start_period: 5m
      interval: 30s
      timeout: 10s
      retries: 10
```

`.env` (strong password):

```bash
cat > /opt/mattermost/.env <<'EOF'
PG_PASSWORD=change-me-strong
TZ=Asia/Shanghai
EOF
chmod 600 /opt/mattermost/.env
mkdir -p /opt/mattermost/volumes/app/mattermost/{config,data,logs,plugins,client/plugins,bleve-indexes}
chown -R 2000:2000 /opt/mattermost/volumes/app/mattermost
```

> The six volumes are the official fixed set: `config` (config), `data` (files/attachments), `logs`, `plugins`, `client/plugins`, `bleve-indexes` (full-text search index). Back them all up — miss one and you get 404s or broken search.

### 3.4 Caddy ACME + reverse proxy

`/etc/caddy/Caddyfile`:

```
chat.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8065
}
```

```bash
sudo systemctl reload caddy
docker compose -f /opt/mattermost/compose.yaml up -d
curl -s https://chat.example.com/api/v4/system/ping          # expect {"status":"OK"}
```

First boot creates a system-admin account. Log in via browser, create the team, invite people, open channels, post a few messages, drop an attachment, start a huddle/Call — confirm send/receive works.

### 3.5 Bring your own LLM (a $0 AI copilot)

This is the "AI" part of the post, and where we pull ahead of Slack. Mattermost's official **Agents plugin** (`mattermost-ai`, called Copilot in the console) supports "Bring your own LLM" — it takes any OpenAI-compatible endpoint, and Ollama and vLLM are both on the supported list:

1. System Console → **Plugins → Agents/Copilot → Add an AI Bot**;
2. **Service = "OpenAI Compatible"**;
3. **API URL** = `http://host.docker.internal:11434/v1` (Ollama) or your vLLM's `http://host.docker.internal:8000/v1` — note the `host-gateway` added in 3.3; inside the container `localhost` points at the container itself, **not** the host model, so you must go through `host.docker.internal`;
4. **API Key** = blank (Ollama doesn't need one);
5. **Default model** = your model name (e.g. `qwen2.5:7b`);
6. **Turn "Use Responses API" off** — Ollama/vLLM local endpoints only speak Chat Completions; leaving Responses on fails the request.

Once wired, team chat grows these capabilities — **all on your own model, $0 marginal**:

- One-click **channel/thread/unread summaries** ("Ask Agents about this channel");
- **AI semantic search** (keyword + semantic, backed by the `bleve-indexes` volume);
- **MCP tool-calling**: the agent can search/post in Mattermost, call MCP tools, and work with files, acting with the invoking user's own permissions — hang [n8n](/en/post/n8n-ai-automation-workflows/) workflows off it for auto-triage and standup rollups.

> Boundary: configuring a **single** LLM on Team/Entry is fine; the console doc's "define multiple LLMs for Copilot" requires an **Enterprise** license. For multi-model switching, go Professional/Enterprise, or route it yourself in n8n.

## 4. Monitoring & backup

### 4.1 Monitoring: three probes

| Probe | Target | Cadence | On failure |
| --- | --- | --- | --- |
| Kuma HTTP (self-hosted, this series) | `https://chat.example.com/api/v4/system/ping` (expect `{"status":"OK"}`) | 1/min | Telegram alert |
| Disk >80% | `data` volume (files/attachments) + `bleve-indexes` keep filling — the main growth source | 5 min | Telegram alert |
| Healthchecks dead-man | Daily 03:00 restic run pings on success; **26h without a ping = backup broke** | daily | Telegram alert |

### 4.2 Backup: restic → R2 ($0 egress)

Mattermost's data splits in two, with different restore priority: **database (messages/users/teams/config) > data volumes (files/attachments + search index + plugins).**

```bash
#!/usr/bin/env bash
# /root/bin/mattermost-backup.sh
set -euo pipefail
source /root/.restic/env

# 1) logical pg_dump first (friendlier across PG major upgrades / clean restores)
docker compose -f /opt/mattermost/compose.yaml exec -T postgres \
  pg_dump -Fc -U mmuser mattermost \
  > /opt/mattermost/volumes/backup/mm-$(date +%F).dump

# 2) restic the whole data set (six app volumes + pg_dump + .env)
restic -r r2:bucket backup \
  /opt/mattermost/volumes/app /opt/mattermost/volumes/backup \
  /opt/mattermost/.env --tag "mattermost-$(date +%F)"
restic forget --tag "mattermost-*" --keep-daily 7 --keep-weekly 4 --prune
curl -s "https://hc.example.com/ping/mattermost-backup"
```

```bash
( crontab -l 2>/dev/null; echo "10 3 * * * /root/bin/mattermost-backup.sh >> /var/log/mattermost-backup.log 2>&1" ) | crontab -
```

Restore drill: monthly, grab a clean 2C4G, `restic restore` + `pg_restore`, verify you can log in, old channels are searchable, and attachments open.

### 4.3 Cost

```
Backup 1~4 GB/mo (attachments + index) → R2 standard storage $0.015/GB·mo ≈ $0.06/mo, $0 egress
```

## 5. Five pitfalls and the boundary

### Pitfall 1: exposing port 8065 = a free multi-tenant chat SaaS for the internet

The `127.0.0.1:8065:8065` binding in compose **is not optional**: flip it to `0.0.0.0` and, with open signup left on by default, your instance becomes a public anonymous multi-tenant chat service full of strangers. Open registration + anonymous = a free Slack for the whole internet.

### Pitfall 2: Team Edition has no SSO — don't buy it for SSO

Since v11, GitLab SSO was removed and Team Edition **offers no SSO** (SAML/OIDC/LDAP). If SSO is a hard requirement, move to **Entry** (free EE tier, <50 users, SSO included but rate-limited) or Professional/Enterprise. Forcing SSO onto Team Edition is wasted effort.

### Pitfall 3: upgrading without keeping the old image + PG major versions are one-way

After pinning `:12.1.0`, before upgrading to `:12.2.0` run `docker pull mattermost/mattermost-team-edition:12.1.0` to confirm the old tag is local; change one line in compose, restart, roll back within 10 minutes. DB migrations are one-way — **v12 needs PG15+, v11.7 needs PG14 (and PG14 hit EOL on 2026-11-12)**; re-run the `pg_dump -Fc` from 4.2 before upgrading (your logical backup is the exit ramp), and across a PG major version **upgrade Postgres before Mattermost**.

### Pitfall 4: pointing the LLM endpoint at `localhost` in the container = the model is unreachable

The most likely failure in 3.5: Mattermost runs in a container, so `localhost:11434` points at **the container** (which has no Ollama), not the host. You must use `host.docker.internal` (the `extra_hosts: host-gateway` in 3.3 is already set up). On top of that, Ollama/vLLM local endpoints only speak Chat Completions — **leave "Use Responses API" off** or the request fails outright. Two stacked gotchas = an AI copilot that "is installed but never responds."

### Pitfall 5: Entry's history cap + the "free" tiers aren't "unlimited"

If you picked **Entry** (the free EE tier), it's "full features but rate-limited": a **10,000-message channel-history cap** (older messages stay in the DB but are unviewable/unsearchable), no compliance/HA, community support. Don't buy Entry on "full features" and expect unlimited history — data quietly crosses the cap as your retention habits grow. For full history with no limits, use the MIT-licensed Team Edition (<250 users) or a paid tier.

### When to stay on Slack

- Heavy compliance/audit/HA/air-gapped, >250 users, cross-org Connect, deep mobile UX → Slack Enterprise+ / commercial;
- SSO is a hard requirement and you want vendor support with a team >50 → Mattermost Professional/Enterprise, or stay on Slack;
- Solo / <5 people ad-hoc → Slack Free or Discord is less trouble; don't spin up a VPS.

## 6. Version & upgrade path

- **Currently pinned v12.1.0** (released 2026-11-16, 4 weeks in at publication, community feedback stable);
- ESR line v11.7: conservative teams can pin this one;
- `docker pull` check for new tags every 2 weeks; upgrade window Sunday 02:00, re-run `pg_dump -Fc` before upgrading, keep the old tag for 7 days;
- Don't chase the day's release — read the release notes and community issues first, patch once it settles.

## Wrap-up

One more brick on the self-hosted wall: **Mattermost replaces Slack, $2,700/yr → $360/yr, AI copilot $0.** Scheduling (Cal.com), wiki (Docmost), project management (OpenProject), LLM (vLLM), support (Chatwoot), search (AnythingLLM), e-signatures (Documenso), and team chat + AI (Mattermost) — eight SaaS blocks now live on the same set of 2C4G VPS boxes, the annual bill dropping from six figures to three, while the AI that Slack sells per seat here **runs on your own model at no extra cost.**

Next post candidate: pull this "three-probe monitoring + restic/R2 backup + LLM copilot wiring" into a standalone repo as a reusable VPS ops baseline.

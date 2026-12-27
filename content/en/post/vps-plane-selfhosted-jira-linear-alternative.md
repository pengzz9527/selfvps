---
title: "$950-9,800/yr → ~$170/yr: Self-Host Plane on a VPS — the Open-Source Jira/Linear Alternative That Kills Per-Seat Tax + Annual Tier Contracts, One 4C8G Box Covers 10-50-Person Sprints & Boards, Saving 82-98%"
date: 2026-12-27T10:20:00+08:00
lastmod: 2026-12-27T10:20:00+08:00
slug: vps-plane-selfhosted-jira-linear-alternative
tags:
  - "plane"
  - "jira-alternative"
  - "linear-alternative"
  - "project-management"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-plane-selfhosted-jira-linear-alternative/featured-en.png
description: "Plane (makeplane/plane, AGPL-3.0, ~64k stars, open-source project-management suite: Issues + Cycles + Modules + 5 views + Pages docs, official Jira/Linear/ClickUp/Asana importers) on a 4C8G VPS at $0 license replaces the per-seat tax on project-management SaaS: Jira 2026-12 list prices (Atlassian official 2026-12-07 snapshot, after the 2026-10-13 +7.2% rise: Free $0 capped at 10 users, Standard $9.70/user/mo monthly or tiered annual $950/yr for 1-10 users / $4,850/yr at the 50-user tier, Premium $9,800/yr at 50 users, Enterprise $179,000/yr at 1,000), Linear 2026-12 (linear.app/pricing, 2026-12-26 snapshot: Free unlimited members but capped at 2 teams/250 issues, Basic $10/user/mo annual, Business $16/user/mo annual, Enterprise SAML/SCIM custom) — a 10-person team runs ~$950/yr on Jira Standard, 50 people on Premium ~$9,800/yr; self-hosted = Hetzner 4C8G (~$150/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $170/yr all-in, saving 82-98%. 30-minute deploy: the official setup.sh installer (Community Edition, 9 containers: PG + Redis + MinIO + api + worker + beat-worker + web + space + proxy, official 2C4G minimum / 8GB recommended, menu includes Upgrade/Backup Data). Four honest limits (Community = Cloud free tier: SSO/SCIM/governance/audit live in the closed Commercial Edition, AGPL is network-copyleft — modified hosted deployments must open-source; no official mobile app, the plane-mobile repo is public-archived, mobile = PWA; dead worker/beat-worker queues = page-200-but-webhooks-silently-pile-up, alerting must cover worker heartbeats; upgrades run Django DB migrations — pin versions, back up before, drill on staging first). Four team paths (one-click migration via the official Jira/Linear/ClickUp/Asana importers; GitHub/GitLab webhooks auto-closing issues; open-source MCP server wired into AI agents for auto-triage; self-host now, upgrade to the Commercial Edition in place later when SSO is required). Boundaries: <=10 people -> Jira Free / Linear Free; 11-50 internal R&D -> self-host; >50 / SAML SSO + SCIM + audit + SLA / HIPAA -> Jira Premium/Enterprise or Linear Enterprise; heavy Atlassian-ecosystem reliance (Confluence/Rovo) -> stay on Atlassian."
---

# $950-9,800/yr → ~$170/yr: Self-Host Plane on a VPS — the Open-Source Jira/Linear Alternative That Kills Per-Seat Tax + Annual Tier Contracts, One 4C8G Box Covers 10-50-Person Sprints & Boards, Saving 82-98%

This series has gutted most of the SaaS per-seat tax; the most painful remaining bill is the **project-management seat contract** — [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/) replaced Okta, [Supabase](/en/post/vps-supabase-selfhosted-backend-as-a-service-alternative/) replaced Neon, [PostHog](/en/post/vps-posthog-selfhosted-product-analytics-alternative/) replaced Mixpanel, but the Jira/Linear/ClickUp every dev team opens daily is still paying: a 10-person team starts at $950/yr (Jira Standard annual tier), 50 people on Premium is $9,800/yr — under an **annual tier contract**, where buying the 50-user tier and only using 41 of it still means paying for all 50. Plane (makeplane/plane, AGPL-3.0, ~64k stars) is the open-source implementation of the same capability: Issues + Cycles (sprints) + Modules (release tracks) as dual dimensions, 5 views, and Pages docs — plus official importers for Jira/Linear/ClickUp/Asana. $0 license; one 4C8G VPS covers everything for ~$170/yr all-in.

## 1. The Math: What Jira / Linear / ClickUp Actually Charge (2026-12)

Scenario: a 10-50 person R&D/product team currently paying:

- **Jira 2026-12 list prices** (atlassian.com/software/jira/pricing, Atlassian's own 2026-12-07 snapshot, after the 2026-10-13 +7.2% price rise):
  - **Free $0**: hard-capped at 10 users (the 11th invite flips the whole site to paid), 2GB storage, 150 automation steps/mo site-wide
  - **Standard $9.70/user/mo (monthly)**: 250GB storage, 400 automation steps/user/mo; **annual billing sells user tiers**: 1-10 users $950/yr, 16-25 $2,450/yr, 26-50 $4,850/yr, 51-100 $9,700/yr — you buy the band, and pay the full band even if you fill it only partway
  - **Premium $19.60/user/mo (monthly)**: unlimited storage, cross-team planning, 750 automation steps/user/mo; annual 1-10 users $1,950/yr, 50-user tier $9,800/yr
  - **Enterprise custom**: $179,000/yr at 1,000 users, multi-instance + Atlassian Access
  - Paid tiers include up to 5 free external guests per paid user (not on Free)
- **Linear 2026-12 list prices** (linear.app/pricing, third-party 2026-12-26 snapshot):
  - **Free $0**: unlimited members, but capped at **2 teams / 250 issues / 10MB uploads** — throttled by issue volume, not headcount
  - **Basic $10/user/mo (annual) / $12 monthly**: 5 teams, unlimited issues
  - **Business $16/user/mo (annual) / $18 monthly**: unlimited teams, private teams, Triage/Code Intelligence, 15 release pipelines
  - **Enterprise custom**: SAML/SCIM, audit logs, HIPAA
- **ClickUp / Asana / Monday**: same per-seat model in the $8-19/seat/mo band, all with annual tier contracts; not itemized here

Math (Jira annual tiers / Linear annual rate × members × 12):

| Team size | Jira Standard (annual tier) | Jira Premium (annual tier) | Linear Basic (annual) | Self-hosted Plane (all-in) |
|---|---|---|---|---|
| 10 people | **$950/yr** | $1,950/yr | $1,200/yr | **~$170/yr** |
| 25 people | $2,450/yr | $4,900/yr | $3,000/yr | **~$170/yr** |
| 50 people | $4,850/yr | **$9,800/yr** | Business $9,600/yr | **~$170/yr** |

Self-hosted all-in cost (Hetzner 2026-12 pricing):

- **Hetzner 4C8G VPS (~$12-13/mo ≈ $150/yr)**: Plane's official requirement is 2C4G minimum, 8GB recommended for production — PG + Redis + MinIO + Django api + two celery workers + frontend, all 9 containers fit on 4C8G; 2C4G (~$80/yr) runs a solo dev / 5-person light workload
- **R2 backups ~$8/yr** (pg_dump + uploads bucket replication)
- **Domain ~$15/yr** (one A record for plane.example.com)

**Total ≈ $170/yr → 82% savings at 10 people ($950→$170), 98% at 50 ($9,800→$170)**. Headcount grows 10 → 50 and Jira's tier price quadruples; your self-hosted bill doesn't move — project data is process collateral, and tier contracts are the least rational billing model in this whole category.

## 2. What Plane Is: the AGPL project-management suite

- **Cycles + Modules, dual dimension**: Cycles = time-boxed sprints (bi-weekly/monthly), Modules = release-track feature modules that span cycles (plan v2.0/v3.0 across sprints); one issue can hang off both. That dual dimension is Plane's structural difference from Linear (pure timeline + initiatives) and why it's the closer "Jira replacement"
- **5 views over one dataset**: list / board / spreadsheet / calendar / timeline (Gantt) — the same issue set, switched per meeting: Gantt for planning reviews, board for sprint rituals
- **Pages for embedded docs**: lightweight Markdown docs live inside the project — product decisions and review notes sit next to the work, one fewer Confluence/Notion tab
- **Official importers** (Workspace settings → Imports): Jira Cloud + Jira Server/Data Center, Linear, ClickUp and Asana importers move issues, states, labels, priorities, attachments, comments and people in full; the Linear importer even converts team docs into Pages. Migration is not "export CSV and hand-load"
- **Integrations**: two-way GitHub/GitLab/Bitbucket webhooks — a commit to main auto-closes the linked issue; an open-source [MCP server](https://github.com/makeplane/plane-mcp-server) (stdio) lets AI agents read the issue board and triage/assign
- **Credibility**: ~64k stars (2026-12), in development since 2022, stable release cadence at v1.4.2 (2026-09-29), actively maintained under the makeplane org

## 3. 30-Minute Deploy: Official setup.sh + Caddy

Baseline: Ubuntu 24.04, Hetzner 4C8G, domain `plane.example.com` (A record), firewall open on `80/443`, Docker + docker compose installed.

**1. Official one-line installer (verbatim from official docs, Community Edition)**

```bash
mkdir plane-selfhost && cd plane-selfhost
curl -fsSL -o setup.sh https://github.com/makeplane/plane/releases/latest/download/setup.sh
chmod +x setup.sh
./setup.sh   # pick 1) Install: generates docker-compose.yaml + plane.env
```

The install menu has 7 items: `1) Install / 2) Start / 3) Stop / 4) Restart / 5) Upgrade / 6) View Logs / 7) Backup Data` — upgrade and backup are first-class menu items, no custom scripting needed.

**2. Edit plane.env (minimum 4 keys)**

```bash
LISTEN_HTTPS_PORT=443                      # built-in proxy terminates TLS
WEB_URL=https://plane.example.com
CORS_ALLOWED_ORIGINS=https://plane.example.com
LISTEN_HTTP_PORT=8080                      # if Caddy already owns 80/443, put Plane on a side port behind it
```

**3. Start + verify**

```bash
./setup.sh   # 2) Start: 9 containers (plane-db / plane-redis / plane-minio / api / worker / beat-worker / web / space / proxy)
```

- Open `https://plane.example.com` → register a workspace → create a project → add a Cycle (bi-weekly sprint) + a Module (v2.0)
- Project settings → Integrations: connect GitHub, push a commit to main, verify the issue auto-closes
- Invite a teammate (email) → log in and drag a card; the board syncs live

Already running a Caddy/Authentik edge: put Plane on a side port (`LISTEN_HTTP_PORT=8080`), reverse-proxy through Caddy with [Authentik](/en/post/vps-authentik-selfhosted-sso-gateway/) OIDC in front for public exposure, and set `WEB_URL` to the public domain (exact port behavior follows the installer's prompts).

## 4. Four Team Paths (honest limits of the Community Edition)

Community Edition = the capability set of Plane Cloud's free tier; SSO/SCIM/governance/audit live in the closed-source Commercial Edition (self-hosted Commercial includes 12 free seats per workspace; a license key unlocks paid tiers). Four paths, increasing capability:

**Path A: one-click migration via the official importers (zero extra components, works as-is for 10-50 person teams)**
Workspace settings → Imports → pick Jira/Linear/ClickUp/Asana; connect with a PAT (or the Connect button when your instance has OAuth configured) and pull issues/states/attachments/people in full. The Jira Server/Data Center connector supports resume after a timed-out import. Migration ≈ 1-2 days of work: import, verify state mapping, rewire webhooks, post the new URL in the team chat, let the annual contract lapse.

**Path B: GitHub/GitLab webhooks + auto-close (medium complexity)**
Two-way sync: PR merge auto-closes the linked issue, issue comments surface code context. Paired with a [GitLab CI](/en/post/gitlab-cicd-selfhosted-guide/) pipeline you get one source of truth for code-and-issue state — the PM stops manually reconciling.

**Path C: MCP server into AI agents (advanced)**
`makeplane/plane-mcp-server` (open source, stdio) lets Claude Code/Cursor/your own agent read the board: auto-triage new issues (categorize + assign + priority), a weekly agent that compiles cycle burndown. This replaces the hidden cost of "a PM manually triaging tickets every morning."

**Path D: self-host now, Commercial Edition later (in-place upgrade, no re-migration)**
Run the Community Edition internally for free; when scale or external customers require SAML SSO/audit, activate a Commercial Edition license on the same instance (official upgrade-from-community docs, in-place) — data stays put.

## 5. Four Pitfalls

1. **Community ≠ Commercial — "open-core" is printed on the box**. SSO/SCIM/advanced RBAC governance/audit logs are all in the closed Commercial Edition. Need SAML SSO internally? Self-build OIDC with [Authentik](/en/post/vps-authentik-selfhosted-sso-gateway/) or [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/) in front — don't wait for a feature the version doesn't have. AGPL-3.0 is network copyleft: internal use unmodified, zero effect; **modify it and offer it as a service and you must open-source your changes** — if your company polices copyleft strictly, buying the Commercial license is the clean path.
2. **No official mobile app, PWA only**. The `makeplane/plane-mobile` repo is a public archive — mobile = add-to-home-screen PWA, with offline and push nowhere close to the Jira/Linear native apps. If anyone on your team "manages the project from the field / on a commute," evaluate acceptance before migrating, or you'll ship it and discover "it's unusable on the phone."
3. **worker/beat-worker pile up silently: alert on the task queue, not just the page**. The Celery + Redis queue carries webhook sync, automations and mail notifications. Redis down or a dead worker = **page returns 200 while webhooks stop arriving and automations stop firing** — the symptom is "late," not "down." Three alert layers: [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) probes the web, [Healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/) heartbeat probes the worker (scheduled pings), disk alerts when pgdata/uploads volumes pass 80%.
4. **Upgrades run DB migrations — pin versions and drill first**. setup.sh's 5) Upgrade executes Django database migrations plus frontend asset swaps; a failed migration is the classic way a self-hosted Django install dies. Discipline: pin the release you installed (pull the next release to upgrade, never mix versions); before every upgrade run 7) Backup Data (pg + uploads) and ship your `.env` secrets via restic→R2; upgrade a staging box first, smoke-test (create an issue, drag the board, webhook auto-close) before touching production.

## 6. Version Note & Boundaries

**Version note**: pin v1.4.2 (2026-09-29 release, verified against the repo by third parties 2026-09). Two product lines: Community Edition (AGPL, this article's target) and Commercial Edition (closed source, in-place upgrade available); setup.sh pulls the release current at install time — **there is no `:latest` rolling channel** (easier to manage than Excalidraw's), upgrades go through the install menu. The MCP server is a separate repo (makeplane/plane-mcp-server) with no independent version line.

**Boundaries (when NOT to self-host)**:

- **≤10 people** → Jira Free ($0, 10-user cap + 2GB) or Linear Free (unlimited members but 2 teams/250 issues) is enough; don't self-host yet
- **11-50 internal R&D, low SLA, data-sovereignty requirements** → self-hosted Plane, ~$170/yr all-in, this article's plan
- **>50 people / SAML SSO + SCIM + audit + vendor SLA / HIPAA** → Jira Premium/Enterprise (50-user Premium tier $9,800/yr, 1,000-user Enterprise $179,000/yr) or Linear Enterprise; governance is what the Commercial Edition sells — don't point a self-hosted box at compliance
- **Heavy Atlassian-ecosystem reliance (Confluence/Bitbucket/Rovo AI/400 automation steps per user)** → stay on the Atlassian stack; Plane's automation and AI depth can't replace Rovo
- **Strong mobile-native requirement (field/commute, high-frequency use)** → Jira/Linear native apps are stronger; self-hosting only gives you PWA as a fallback

Migration cost ≈ 1-2 days: Jira/Linear/ClickUp/Asana data all flows in through the official importers; the real cost is team habit plus webhook re-wiring — post `plane.example.com` in the group chat, let the annual contract lapse at renewal, done at ~$170/yr.

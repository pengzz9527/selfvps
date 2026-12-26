---
title: "$480-2,400/yr → ~$100/yr: Self-Host Excalidraw on a VPS — the Open-Source Whiteboard That Replaces Miro's Per-Seat Tax + FigJam's Seat-Locked Boards, One 2C4G Box Covers Solo to Team Real-Time Collab, Saving 80-96%"
date: 2026-12-26T10:20:00+08:00
lastmod: 2026-12-26T10:20:00+08:00
slug: vps-excalidraw-selfhosted-miro-whiteboard-alternative
tags:
  - "excalidraw"
  - "whiteboard"
  - "miro-alternative"
  - "figjam-alternative"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-excalidraw-selfhosted-miro-whiteboard-alternative/featured-en.png
description: "Excalidraw (excalidraw/excalidraw, MIT, open-source virtual whiteboard: hand-drawn style + infinite canvas + end-to-end-encrypted collaboration + local-first) on a 2C4G VPS at $0 license replaces the per-seat tax on whiteboard SaaS: Miro 2026-12 list prices (miro.com/pricing, cross-checked against third-party 2026-10/12 snapshots: Free $0 but capped at 3 editable boards, Starter $8/member/mo annual = $96/member/yr, Business $20/member/mo annual = $240/member/yr, Enterprise custom from 30 seats), FigJam not sold separately, locked to Figma's seat billing — a 5-person team runs ~$480/yr on Miro Starter, ~$1,200/yr on Business, 10-person Business ~$2,400/yr; self-hosted = Hetzner 2C4G (~$80/yr) + R2 backups (~$5/yr) + domain (~$15/yr) ≈ $100/yr all-in, saving 80-96%. 15-minute deploy: one docker run of the official excalidraw/excalidraw image (no analytics/tracking, built-in PWA offline support) + Caddy reverse proxy. Four honest limits (the official prebuilt image is solo local-first: no accounts, no share links, live collab needs a separate excalidraw/excalidraw-room server; E2EE is a double-edged sword — server-side backups can't recover board content, real recovery = open .excalidraw JSON exports + MinIO/R2 bucket replication; browser localStorage quota ~5MB = pasted screenshots blow it up, compress before pasting or enable S3 persistence; no account layer = anyone with the URL can view, internal diagrams must sit behind Tailscale or Caddy basic auth/Authentik). Four team paths (.excalidraw open-format file exchange + Obsidian plugin; official room server with pm2 cluster; community excalidraw-docker all-in-one client+room+json+MinIO stack; self-host now, migrate to Excalidraw+ later). Boundaries: <=20-person internal diagrams / low SLA -> self-host; external customers + SSO/audit -> Miro Business / Excalidraw+; AI features (text-to-diagram, 50 credits/member/mo) -> commercial."
---

# $480-2,400/yr → ~$100/yr: Self-Host Excalidraw on a VPS — the Open-Source Whiteboard That Replaces Miro's Per-Seat Tax + FigJam's Seat-Locked Boards, One 2C4G Box Covers Solo to Team Real-Time Collab, Saving 80-96%

This series has gutted most of the SaaS per-seat tax; the remaining chunk is the **per-seat price of whiteboard/collaborative-graphics SaaS** — architecture reviews, design sprints, onboarding sessions; a team draws hundreds of diagrams a month in Miro while the bill runs per member: 10 people on Miro Business is $2,400/yr. Excalidraw (excalidraw/excalidraw, MIT) is an open-source virtual whiteboard: hand-drawn style (kills the "I can't draw" psychological barrier), infinite canvas, **end-to-end encrypted** real-time collaboration, local-first autosave to the browser. Core features at $0 license; one 2C4G VPS runs everything from solo to team real-time collab, ~$100/yr all-in.

## 1. The Math: What Miro / FigJam Actually Charge (2026-12)

Scenario: a 5-10 person team doing weekly architecture reviews + design workshops:

- **Miro 2026-12 list prices** (miro.com/pricing, cross-checked against third-party snapshots from 2026-10/12):
  - **Free $0**: unlimited members, but **only 3 editable boards** — more than 3 parallel projects forces paid seats
  - **Starter $8/member/mo annual / $10 member/mo monthly**: unlimited boards, private boards, visitor editing, 25 AI credits/member/mo
  - **Business $20/member/mo annual / $25 monthly**: unlimited workspaces, SAML SSO, 4,700+ shape libraries (UML/AWS/BPMN), two-way Jira/Asana/Linear sync, 50 AI credits/member/mo
  - **Enterprise custom**: from 30 seats, SAML + SCIM + audit logs
- **FigJam**: not sold separately, bundled into Figma's seat billing — even if you only want a whiteboard you pay full Figma editor seats; the free tier caps how many new files you can make. Paying for Figma seats to run a whiteboard is pure waste
- **Mural / Lucidboard / Whimsical**: same per-seat model, similar $10-30/seat/mo price bands, not itemized here

Math (annual list × members × 12):

| Team size | Miro Starter | Miro Business | Self-hosted Excalidraw (all-in) |
|---|---|---|---|
| 5 people | **$480/yr** | $1,200/yr | **~$100/yr** |
| 10 people | $960/yr | **$2,400/yr** | **~$100/yr** |

Self-hosted all-in cost (Hetzner 2026-12 pricing):

- **Hetzner 2C4G VPS (~$6-7/mo ≈ $80/yr)**: the Excalidraw client is a static frontend + Node, <100MB idle; the room server (Socket.IO) adds ~200MB — 2C4G is more than enough; keep a 4C8G (~$150/yr) around for one-off docker builds if you go team-collab
- **R2 backups ~$5/yr** (.excalidraw exports + MinIO bucket replication)
- **Domain ~$15/yr** (one A record for board.example.com)

**Total ≈ $100/yr → 79% savings at 5 people ($480→$100), 96% at 10 ($2,400→$100)**. Headcount grows from 5 to 20 and Miro's bill quadruples; your self-hosted bill doesn't move — a whiteboard is process collateral, there's no per-seat reason to charge for it.

## 2. What Excalidraw Is: the MIT local-first whiteboard

- **Hand-drawn style**: shapes, arrows and text all carry a deliberate "sketchy" wobble — architecture reviews sketched by hand have a far lower psychological barrier than rigid UML tooling. That's the root difference from draw.io/PlantUML: a whiteboard is a **discussion tool**, not a diagram-export tool
- **Local-first**: autosaves to browser localStorage, works offline (PWA), usable solo with no accounts; files are **`.excalidraw` open JSON format** — version control them in git
- **End-to-end encrypted collaboration**: in a live room the content is encrypted client-side; the room server only relays ciphertext — after self-hosting, your diagrams never touch a third party
- **Mermaid, editable**: paste a Mermaid definition, get shapes you can keep editing (mermaid-to-excalidraw); paste spreadsheet data, get bar/line/radar charts
- **Public shape libraries**: libraries.excalidraw.com (AWS icons, K8s topologies, etc.) plus your own team libraries
- **Export**: PNG / SVG / clipboard / .excalidraw — whiteboards flow into git repos and doc sites for free
- **Credibility**: Google Cloud Architecture Center, Notion, Obsidian (plugin), Replit and many others build on the Excalidraw engine

## 3. 15-Minute Deploy: Official Image + Caddy

Baseline: Ubuntu 24.04, Hetzner 2C4G, domain `board.example.com` (A record), firewall open on `80/443`.

**1. Official image, one command (verbatim from official docs)**

```bash
docker run --rm -di --name excalidraw -p 5000:80 excalidraw/excalidraw:latest
```

The image ships **without analytics or any tracking** (officially stated) and is PWA-ready (add to home screen on phones). For production, wrap it in compose for auto-restart:

```yaml
# docker-compose.yml
services:
  excalidraw:
    image: excalidraw/excalidraw:latest
    container_name: excalidraw
    ports:
      - "127.0.0.1:5000:80"
    restart: always
```

**2. Caddy reverse proxy + HTTPS (Let's Encrypt, automatic)**

```
board.example.com {
    reverse_proxy 127.0.0.1:5000
}
```

**3. Verify**

- Open `https://board.example.com/` → draw something → kill the network / reload (PWA cache) → refresh, the drawing persists (localStorage autosave)
- Export a `.excalidraw` JSON into a git repo to confirm the open format
- Open the same URL on a phone over 4G (PWA works; finger-drawing is okay-ish, desktop/tablet recommended for real work)

## 4. Making Team Collaboration Actually Work (honest limits of the official image)

Official docs state it plainly: **the self-hosted instance currently does not support sharing or collaboration** — no accounts, no share links, live-collab rooms don't function in the self-hosted build (team hosting lives on excalidraw.com / Excalidraw+). Four paths, increasing capability:

**Path A: file exchange (zero extra components, good enough for individuals/small teams)**
`.excalidraw` is open JSON — commit it to git, share via any drive, or drop it into Obsidian (Excalidraw plugin puts whiteboards inside your notes vault). Hybrid pattern: host the live session on excalidraw.com, export the JSON at the end, archive on your VPS. History ends up on your own server.

**Path B: official room server (real-time collab, medium complexity)**
The collab backend is the separate `excalidraw/excalidraw-room` repo (Socket.IO, official pm2 cluster mode for horizontal scaling). Key gotcha: **the official Docker image is a prebuilt static frontend that does not point at your room server** — using your own room means building the client yourself (`yarn && yarn build` at repo root, room endpoint baked into build-time env) or going Path C.

**Path C: community all-in-one (client + room + file service + MinIO in one stack)**
`madawei2699/excalidraw-docker` assembles the client (built with S3 persistence + room endpoint), excalidraw-room, excalidraw-json (S3-based file sharing service) and MinIO under nginx, with S3 vars ready to use:

```bash
EXCALIDRAW_S3_ENDPOINT=http://minio:3000
EXCALIDRAW_S3_BUCKET_NAME=excalidraw
EXCALIDRAW_S3_ACCESS_KEY_ID=<fixed random string>
EXCALIDRAW_S3_SECRET_ACCESS_KEY=<fixed random string>  # don't change between restarts; bucket auto-initializes on first start
```

Cost: the client requires a one-time docker build (~10-20min, 4GB+ RAM recommended; on 2C4G add 4GB swap, or build on 4C8G and push to a registry).

**Path D: self-host now, upgrade to Excalidraw+ later**
The official commercial team workspace (collections, SSO, audit, presentations) is built on the same editor. Keep internal diagrams self-hosted and cheap; buy Plus when external delivery needs SSO + audit. The `.excalidraw` open format works on both sides — no lock-in either direction.

## 5. Four Pitfalls

1. **Official image ≠ Miro-for-teams**. After section 3 you have a solo local-first whiteboard: no accounts, no share links, no live rooms. Want "team real-time co-drawing"? You need Path B/C — decide which tier you actually need *before* deploying, or you'll ship it and discover "where did collaboration go?"
2. **E2EE is a double-edged sword: server-side backups can't recover boards**. Live-collab traffic is end-to-end encrypted; the room server only stores ciphertext, so `docker volume` backups are not content backups. The real recovery chain = scheduled `.excalidraw` exports (plaintext open JSON) + MinIO bucket with R2 cross-region replication (`mc replicate`, one command). A team rule of "important review boards get exported the same day" beats any server-side backup.
3. **Browser localStorage is the hidden capacity wall**. Local-first autosave lives in localStorage: ~5MB per origin (varies by browser). One 2MB screenshot is 2.7MB as base64; two big boards and the quota explodes — symptom is "boards suddenly stopped autosaving." Fixes: compress images to <500KB before pasting, use Path C's S3 persistence (large files live in MinIO, not browser quota), and export big boards to disk regularly.
4. **No accounts = no permission layer**. In the self-hosted build, anyone with the URL can open the board; internal architecture diagrams on the public internet are a data leak. Three choices: put the whole site inside [Tailscale](/en/post/vps-tailscale-zero-config-remote-access/) (simplest), add Caddy basic auth (good enough), or [Authentik](/en/post/vps-authentik-selfhosted-sso-gateway/) OIDC proxy (ties into your SSO, recommended).

## 6. Version Note & Boundaries

**Version note**: the official image follows the main `excalidraw/excalidraw` repo (the app and the editor SDK share the repo); **there is no stable/edge channel** — `:latest` rolls with releases. Smoke-test after each upgrade (open a board, recover offline, export) before pushing to the whole team; the room server has no separate version line and follows the main repo. Excalidraw+ is a separate product line — the self-hosted image does not include Plus features (AI features/MCP/presentations all live in Plus).

**Boundaries (when NOT to self-host)**:

- **≤20-person internal diagrams, low SLA, diagrams are process collateral** → self-host, $100/yr all-in, this article's plan
- **External customers on your boards + SSO/audit/SLA** → Miro Business ($20/seat) or Excalidraw+; don't point a self-hosted box at compliance
- **Heavy reliance on Miro's asset depth (4,700+ shapes, two-way Jira/Asana sync) or AI features (text-to-diagram, 50 credits/member/mo)** → commercial; public shape libraries don't cover enterprise template depth
- **Heavy whiteboard usage (4+ hours/day of live collab)** → validate on Miro Free (3 boards) first, then decide which side you buy

Migration cost ≈ 0: whiteboards are process collateral, not stored value — **don't migrate** Miro history (export key boards as PNG, archive), the real migration cost is team habit, and the hand-drawn style has a 10-minute learning curve. Drop `board.example.com` in the team chat, cancel the Miro invoice, done in 15 minutes.

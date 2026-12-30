---
title: "$455-2,951/yr → ~$100-180/yr: Self-Host RustDesk Open-Source Remote Desktop on a VPS — No Per-Connection / Per-Seat Tax, the Free-for-Personal-Only TeamViewer & AnyDesk Replacement (2026-12 US list: TV Business $50.90 / Premium $120.90 / Corporate $245.90 mo; AD Solo $37.90 / Standard $63.90 / Advanced $138.90 mo), One 2C4G Box, Unlimited Concurrent Connections, Saving 78-95%"
date: 2026-12-30T10:20:00+08:00
lastmod: 2026-12-30T10:20:00+08:00
slug: vps-rustdesk-selfhosted-teamviewer-anydesk-alternative
tags:
  - "rustdesk"
  - "teamviewer-alternative"
  - "anydesk-alternative"
  - "remote-desktop"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-rustdesk-selfhosted-teamviewer-anydesk-alternative/featured-en.png
description: "RustDesk (rustdesk/rustdesk, AGPL-3.0, 6 years of maintenance since 2020-09, 135,000+ stars (133k-138k Dec 2026 snapshots), v1.5.5 released 2026-12-08, 5 releases in 90 days, 3,032,913 downloads of the 1.5.5 release files, daily nightlies, Rust core + Flutter clients, server = two Rust binaries hbbs (ID/rendezvous/signaling) + hbbr (relay), official rustdesk/rustdesk-server image on host networking, two containers, vendor-stated minimum = 'a basic cloud server's lowest config, even a Raspberry Pi', relay traffic 30 K/s - 3 M/s at 1080p, ~100 K/s office work) is the self-hosted replacement for TeamViewer / AnyDesk. Both vendors' free tiers are personal-use-only (TV defines any direct/indirect commercial use as commercial, requires a license, and flags suspected commercial accounts — a 'connection timeout' error can be the flag, not a network fault; appeals list device IDs, 7-business-day reply. AD free tier times out sessions and commercial use can be restricted/suspended). Commercial list prices (US, checked 2026-12): TV Remote Access $24.90/mo (1 user / 3 managed devices), Business $50.90/mo (1 user / 200 devices, $610.80/yr), Premium $120.90/mo (15 users / 3 channels / 300 devices, $1,450.80/yr), Corporate $245.90/mo (30 users / 500 devices, $2,950.80/yr), Tensor quote-only, 20% off first year for new webshop customers; AD Solo $37.90/mo (1 connection / 100 devices, $454.80/yr), Standard $63.90/mo (1 connection / 20 users / 500 devices, $766.80/yr), Advanced $138.90/mo (2 connections / 100 users / 1,000 devices, $1,666.80/yr), extra concurrent connections +$29.90/mo each, yearly billing only. Self-hosted = Hetzner 2C4G (~$80/yr) + domain (~$15/yr) + R2 backups (~$8/yr) ≈ $103/yr all-in (4C8G full-stack ~$180/yr), 78-84% saved for 1 person, 88-92% for 10, 89-94% for 30, with no concurrent-connection cap on a single instance (TV/AD bill on concurrent connections — the core pricing unit). 15-minute deploy: official one-liner wget rustdesk.com/oss.yml + docker compose up -d (hbbs 21115/21116 + hbbr 21117, close 21118/21119 if you skip the web client); client config = Settings > Network > ID server + Key. Unattended = per-machine password + autostart; headless Linux needs a virtual display (Xvfb/Xorg). Four honest limits (AGPL-3.0 network copyleft — self-hosting and internal commercial use is free, modified versions offered as external network services must be open-sourced; 2FA / web console / OIDC / LDAP / audit logs are paid Server Pro features: Individual ~$143/yr for 1 user + 20 devices, Basic ~$287/yr for 10 users + 100 devices, still 1/10 of TV; no vendor SLA — your VPS is your NoC, manual pinning for upgrades; relay bandwidth bounded by VPS egress). Four routes (TV commercial users: point clients at your ID server, run in parallel 2 weeks, cancel before the renewal date; flagged AD free-tier commercial users: no more timeouts or license risk after the move; zero-migration solo: use the default public rendezvous first, add a 2C4G VPS for unattended access; 4C8G full stack: RustDesk + Tailscale + Uptime Kuma ~$180/yr). Boundary: SSO + 2FA + audit + phone-support SLA → TV Premium/Corporate or RustDesk Pro."
---

# $455-2,951/yr → ~$100-180/yr: Self-Host RustDesk Open-Source Remote Desktop on a VPS — No Per-Connection / Per-Seat Tax, the Free-for-Personal-Only TeamViewer & AnyDesk Replacement (2026-12 US list: TV Business $50.90 / Premium $120.90 / Corporate $245.90 mo; AD Solo $37.90 / Standard $63.90 / Advanced $138.90 mo), One 2C4G Box, Unlimited Concurrent Connections, Saving 78-95%

This series has been dismantling the SaaS per-seat tax piece by piece; now it's the most "assumed" line item on every ops team's software bill — **remote desktop access**. Almost every support engineer's machine has TeamViewer on it: it's free — but "free" covers personal use only (family and friends). **Any direct or indirect commercial use is defined as commercial and requires a license.** And both vendors have been tightening the line: TeamViewer flags free accounts it suspects of commercial use (a "connection timeout" error may be the flag, not a network fault; appealing means filling out a form listing device IDs, with a 7-business-day reply), and AnyDesk's free tier times out sessions and can restrict or suspend suspected commercial use. The actual commercial price cards (US, checked 2026-12): TeamViewer's lowest commercial tier Business is $50.90/mo = $610.80/yr (1 licensed user + 200 managed devices), Premium $120.90/mo (15 users / 3 concurrent channels) = $1,450.80/yr, Corporate $245.90/mo (30 users / 500 devices) = $2,950.80/yr; AnyDesk Solo $37.90/mo (1 concurrent connection) = $454.80/yr, Standard $63.90/mo, Advanced $138.90/mo, with **extra concurrent connections at +$29.90/mo each**. The self-hosted replacement is [RustDesk](https://github.com/rustdesk/rustdesk) (rustdesk/rustdesk, AGPL-3.0, 135,000+ stars, v1.5.5 2026-12-08) — $0 license, all-in ~$103/yr on a 2C4G VPS, with **no concurrent-connection cap** on a single instance: [Tailscale](/en/post/vps-tailscale-zero-config-remote-access/) solved "private network", [WireGuard](/en/post/wireguard-vps-vpn-guide/) solved "VPN" — remote desktop is the last missing piece.

## 1. The math: how TeamViewer / AnyDesk charge in 2026

Scenario: a 1-30 person support team / MSP that needs unattended access to 100-500 devices (client machines, own VPS, on-prem gear), currently paying TeamViewer or AnyDesk:

- **TeamViewer 2026-12 US list prices** (teamviewer.com, checked 2026-12-19, all /mo, billed yearly, excl. tax):
  - **Free tier: personal use only** (helping family/friends) — commercial use ("direct or indirect monetization") requires a paid license
  - **Remote Access $24.90/mo** ($298.80/yr): 1 licensed user, 1 channel, **3** managed devices — barely useful
  - **Business $50.90/mo** (**$610.80/yr**): 1 licensed user, 1 channel, **200 managed devices**, Google Meet integration, 25 TeamViewer AI credits/mo; mobile device support is an add-on
  - **Premium $120.90/mo** (**$1,450.80/yr**): 15 licensed users, 3 concurrent channels (15 sessions per channel in tabs), 300 managed devices, DEX, phone support in 33 languages, 50 AI credits/mo
  - **Corporate $245.90/mo** (**$2,950.80/yr**): 30 users, 3 channels, 500 managed devices, 15 device policies
  - **Tensor (enterprise): quote only**, SSO + customization
  - **20% off the first year** for new webshop customers; full price at renewal; **add-ons**: extra concurrent connections, AI credit packs (250/yr), mobile support, enterprise integrations
  - **Enforcement detail**: TeamViewer flags free accounts it suspects of commercial use — a "connection timeout" may be risk control, not a network fault; appeals list device IDs (up to 10 per form), answered within 7 business days
- **AnyDesk 2026-12 US list prices** (anydesk.com, checked 2026-12, /mo, **yearly billing only**, excl. tax):
  - **Free tier: personal use only** — sessions time out, 3 managed devices, file transfer included; AnyDesk checks usage patterns and **can restrict/suspend suspected commercial use**
  - **Solo $37.90/mo** (**$454.80/yr**): 1 user, **1 concurrent connection (non-extendable)**, 3 registered devices, **100 managed devices**, remote printing, WoL, session recording, mobile apps
  - **Standard $63.90/mo** (**$766.80/yr**): 1 connection, up to 20 users, **500 managed devices**, ticketing/live-chat support, user management, custom-branded app
  - **Advanced $138.90/mo** (**$1,666.80/yr**): 2 connections, up to 100 users, up to 50 connections, **1,000 managed devices**, phone support, CLI, MSI mass deployment, GPO, MDM
  - **Extra concurrent connections +$29.90/mo each** (Standard/Advanced; Solo cannot add) — 5 technicians working in parallel = Standard + 4 add-on connections = $766.80 + $1,435.20 = **$2,202/yr**
  - **20% off the first year** (2026-09 US list: $30.32/$51.12/$111.12 per mo); list price from year two

Math (list × 12 vs self-hosted, full year-one price, no promo applied):

| Team size (concurrent connections) | TeamViewer (2026-12 list) | Annual cost | AnyDesk (2026-12 list) | Annual cost | Self-hosted RustDesk (all-in) | Saved |
|---|---|---|---|---|---|---|
| 1 person (≤200 devices) | Business $50.90/mo | **$610.80/yr** | Solo $37.90/mo (100-device cap) | **$454.80/yr** | **~$103/yr** | 84% / 78% |
| 10 people (3-5 concurrent) | Premium $120.90/mo (15 users / 3 channels) | **$1,450.80/yr** | Standard + 4 add-on connections | **$2,202/yr** | **~$180/yr** | 88% / 92% |
| 30 people (500 devices) | Corporate $245.90/mo | **$2,950.80/yr** | Advanced $138.90/mo (2 connections / 100 users) | **$1,666.80/yr** | **~$180/yr** | 94% / 89% |

Two things to notice: first, **both vendors price on concurrent connections** — not per head, but per "how many sessions at once": 5 technicians on AnyDesk Standard means 4 add-on connections and the bill jumps from $766.80 to $2,202; at TeamViewer you jump from Business to the Premium tier outright. Self-hosted RustDesk is a single instance with **no concurrent-connection cap** (the vendor's own Pro pitch even lists "unlimited concurrent connections" as a selling point of its $11.88/mo tier — the OSS version simply has no such pricing dimension at all). Second, **both promos are first-year-only, 20% off, full price at renewal**, while the self-hosted bill stays fixed at ~$103-180/yr.

Self-hosted all-in cost (Hetzner, 2026-12 list):

- **Hetzner 2C4G VPS (~$80/yr)**: the vendor states "a basic cloud server's lowest configuration is enough, even a Raspberry Pi works"; relay traffic peaks at ~3 M/s for 1080p, ~100 K/s for office work — 20 TB+ of egress on a 2C4G is plenty for a 1-10 person team
- **R2 backups ~$8/yr**: daily encrypted upload of `./data` (hbbs ID mappings + key pairs)
- **Domain ~$15/yr**: one A record for rd.example.com; the client's ID server field takes the domain
- **$0 license**: AGPL-3.0 — free for commercial self-hosting (caveat in limit #1 below)

**Total ≈ $103/yr (2C4G) → 78-84% saved for 1 person, 88-92% for 10, 89-94% for 30.** Team grows from 1 to 30 people: the TV bill goes $610.80 → $2,950.80 (+383%), the self-hosted bill goes $103 → $180 (+75%, bumping to 4C8G).

## 2. What RustDesk is: a two-binary Rust remote-desktop stack

- **rustdesk/rustdesk, AGPL-3.0** (OSI open source, network copyleft — see limit 1). Created 2020-09, **maintained 6 years**; **135,000+ stars (multiple Dec 2026 snapshots: 133,328-138,192), 22,800+ forks** — top-4 by stars among Rust repositories
- **Latest release v1.5.5 (2026-12-08, the 43rd release)**: 5 releases in the last 90 days, daily nightly builds, **3,032,913 total downloads of the 1.5.5 release files** (1.1M+ on the Windows x64 exe alone); cadence = monthly minor releases with detail fixes
- **Rust core + Flutter GUI**: clients on Windows / macOS / Linux / Android / iOS + a **web client** (start sessions in a browser tab) + F-Droid / Flathub channels; the core is split into 6 crates (hbb_common / base / scrap / enigo / clipboard + main), rendering via libvpx + aom + opus
- **The server is just two Rust binaries**: **hbbs** (ID registration, NAT type test, rendezvous signaling, TCP hole punching) + **hbbr** (relay fallback when P2P fails) — no database, no message queue, no K8s; `./data` holds the ID mappings and key pairs, and the official `rustdesk/rustdesk-server` image on host networking does everything in two containers
- **Connection model**: clients try P2P direct first (UDP hole punching — traffic never touches your VPS), falling back to the relay only when punching fails (relay traffic 30 K/s - 3 M/s depending on resolution and screen updates). Relay traffic is the **only cost that ties to your VPS bandwidth**
- **The vendor's Pro line**: rustdesk.com also sells RustDesk Server Pro (a **self-hosted software license, not a SaaS subscription**) — Individual $11.88/mo (annual ≈ $143/yr): 1 login user, 20 managed devices, **2FA, web console, audit log, change-ID, access control, centralized strategy, distributed relays**; Basic $23.88/mo (≈ $287/yr): 10 users, 100 devices, **+ OIDC/SSO, LDAP**, cross-group access, custom client generator; Custom adds +$1.20/user +$0.12/device. Note: **these centralized-management features do not exist in the OSS version** — and even with Pro you're still an order of magnitude below TV at the same scale

## 3. Deploy: a 2C4G single-box compose (~15 minutes)

Hetzner 2C4G (~$80/yr) + Docker, the official one-liner path:

```sh
# 1. Install Docker (skip if present)
bash <(wget -qO- https://get.docker.com)

# 2. Official compose (hbbs + hbbr, host networking, ./data persisted)
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

Equivalent hand-written compose (version pinning + relay policy):

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest   # official docs use :latest; versioned tags verified through 1.4.5 (2026-12-30), 1.5.x ships via latest — pin the digest
    command: hbbs
    environment:
      - ALWAYS_USE_RELAY=N   # punch-first by default; set Y in double-NAT environments
    volumes:
      - ./data:/root
    network_mode: "host"
    depends_on: [hbbr]
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

Ports and firewall (UFW):

| Port | Proto | Purpose | Close if unused |
|---|---|---|---|
| 21115 | TCP | NAT type test | — |
| 21116 | TCP | ID registration / TCP hole-punching connections | — |
| 21116 | UDP | ID registration & heartbeat | — |
| 21117 | TCP | hbbr relay | — |
| 21118 | TCP | web client | **close if you skip the web client** |
| 21119 | TCP | web-client relay | **close if unused** |
| 21114 | TCP | web console | **Server Pro only — irrelevant to OSS** |

```sh
ufw allow 21115:21119/tcp
ufw allow 21116/udp
sudo ufw enable
```

**Security detail (explicitly warned in the official docs)**: with 21118/21119 open, hbbs/hbbr **trust `X-Real-IP` / `X-Forwarded-For` headers** to determine the real client IP — exposing those ports directly lets anyone who can reach them spoof IP headers, bypass rate-limiting/blocks, and pollute logs. If you use the web client, put it behind a reverse proxy (the proxy sets X-Real-IP itself; firewall restricts 21118/21119 to the proxy's source only). Otherwise keep them closed.

Client onboarding (Settings > Network > ID/Relay server):

1. **ID server**: `rd.example.com` (or the VPS IP); **Key**: the server public key hbbs printed on first start — client and server are now paired, and all signaling runs on your own infrastructure (no more TV/AD cloud in the loop)
2. **Unattended access**: set a per-machine password + autostart service on the controlled side (Windows: service on install; Linux: autostart yourself); the controlled side never needs a license — **the license only counts on the side that initiates sessions** (TV/AD work the same way — that's their billing unit)
3. **Headless Linux (bare VPS, no GUI)**: install a lightweight desktop + virtual display (Xvfb or Xorg + XFCE); the RustDesk service must attach to a virtual framebuffer to capture the screen — this is limit #3 in concrete terms
4. **Double-NAT environments** (both sides behind NAT, punching always fails): `ALWAYS_USE_RELAY=Y` forces the relay — the trade is that all screen traffic flows through your VPS egress
5. **Backups**: daily encrypted R2 upload of `./data` (ID mappings + key pairs); upgrade = swap the image tag and `compose up -d` again, keeping `./data` intact preserves all device registrations

## 4. Four honest limits

1. **AGPL-3.0 network copyleft + the Pro feature split**: the OSS server is free for self-hosting and internal commercial use; but **2FA, web console, OIDC/SSO, LDAP, audit logs and access control are all paid Server Pro items** (Individual ≈ $143/yr for 1 user + 20 devices; Basic ≈ $287/yr for 10 users + 100 devices; Custom +$1.20/user +$0.12/device) — OSS access control granularity = per-machine passwords, no centralized SSO/audit. AGPL additionally means that if you offer a **modified** RustDesk as a network service to external users, you must open-source your modifications; pure internal use carries no such obligation.
2. **No vendor SLA — your VPS is your NoC**: VPS down = remote access down. Keep the server on a **different provider/region** than the target machines (same datacenter dies = both ends black); support is the Discord community only, no phone support; the OSS image is officially `:latest` with versioned tags verified through 1.4.5 (2026-12-30), so rollbacks are manual tag/digest pinning.
3. **Headless-Linux unattended access is not out-of-the-box**: a bare VPS has no GUI — you build the virtual display (Xvfb/Xorg + lightweight desktop) + system-level autostart yourself; Windows is a service on install, macOS/Linux desktops work out of the box.
4. **Relay bandwidth is bounded by VPS egress**: P2P direct traffic never touches your VPS; when punching fails and you relay, one 1080p session peaks at ~3 M/s (≈ 2.4 GB/mo per session), ~100 K/s for office work. 20 TB+ of egress on a 2C4G is fine; heavy 1080p video streaming needs an egress budget or a 4C8G.

## 5. Four migration routes

- **Route 1: TeamViewer commercial users (1-30 people)**: stand up your own server → point clients' Settings > Network at your ID server + Key → per-machine passwords + autostart → **run in parallel for 2 weeks** (verify punch/relay behavior and bandwidth curves) → cancel TV **before the renewal date** (TV's annual subscription isn't prorated — miss the window and you pay the full year). Don't chase the first-year 20%: year two is full price $610.80-2,950.80 vs self-hosted $103-180.
- **Route 2: AnyDesk free-tier commercial users (flagged / timeout risk)**: AD's free tier is personal-only with session timeouts and restrictable commercial use — after the move: no timeouts, no license risk, no add-on connection fees; a 5-connection scenario drops from $2,202 → ~$180/yr (92%).
- **Route 3: zero-migration solo developers**: use RustDesk's default public rendezvous server first (free, P2P direct, no VPS needed); add a 2C4G VPS (~$80/yr) when you need **unattended** access or face double-NAT — 10 minutes to onboard.
- **Route 4: 4C8G full ops back office (~$180/yr)**: RustDesk (remote desktop) + [Tailscale](/en/post/vps-tailscale-zero-config-remote-access/) (zero-trust mesh) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) (status page) on one 4C8G box — cheaper than TeamViewer's lowest commercial tier.

## 6. When to stay on SaaS

- You need **SSO + 2FA + audit logs + access control**: buy RustDesk Server Pro (Basic ~$287/yr — still 20% of TV Premium) or just take TV Premium/Corporate; compliance and centralized management are worth that
- You need a **vendor SLA + 33-language phone support**: TV Premium and up; self-hosting = Discord community + your own pager
- Devices span **multiple regions with low-latency requirements**: TV's global relay network still wins; self-hosting can buy RustDesk's "distributed relay" (Pro feature) or run multi-node hbbr yourself
- Pure **personal/family use**: the free TV/AD tiers legally cover it — don't pay for anything

**Numbers recap**: 1 person $454.80-610.80/yr → ~$103/yr (78-84% saved); 10 people $1,450.80-2,202/yr → ~$180/yr (88-92%); 30 people $1,666.80-2,950.80/yr → ~$180/yr (89-94%). Remote desktop was the last "nobody touches it because it's free" bone in the ops software bill — free is personal-only, and commercial was never free.

---
title: "$850-1,700/yr → ~$180/yr: Self-Host Jitsi Meet on a VPS — Open-Source Video Conferencing That Replaces Zoom's Per-User Tax + the 40-Minute Free Tier, One 4C16G Box Runs the Full SFU Stack for a 5-10 Person Team, Saving 79-89%"
date: 2026-12-24T10:20:00+08:00
lastmod: 2026-12-24T10:20:00+08:00
slug: vps-jitsi-selfhosted-zoom-meeting-alternative
tags:
  - "jitsi"
  - "webrtc"
  - "sfu"
  - "video-conferencing"
  - "coturn"
  - "docker"
  - "selfhosted"
  - "zoom-alternative"
draft: false
image: /images/posts/vps-jitsi-selfhosted-zoom-meeting-alternative/featured-en.png
description: "Jitsi Meet (jitsi/jitsi-meet, LGPL-2.1, WebRTC + XMPP signaling + JVB SFU, full stack on one box) on a 4C16G VPS at $0 license replaces the per-seat tax on video conferencing: Zoom 2026-12 list (Pro $14.16/seat/mo annual, $16.99 monthly, Business $18.33 annual, $21.99 monthly, Basic free but 40-min meeting cap), Teams via M365 Business Standard $12.50/seat/mo annual, Google Meet via Workspace Business Standard $14.40/seat/mo annual — 5-person team Zoom Pro ≈ $850/yr, 10-person ≈ $1,700/yr; self-hosted = Hetzner CX42 (~$150/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $180/yr all-in, saving 79-89%. 30-minute deploy: jitsi-meet-git-install one-click docker compose (meet/prosody/jicofo/jvb/jigasi/turnserver) + Let's Encrypt dual-domain certs + coturn TURN. Five pitfalls (no TURN/ICE = LAN desktops work but 4G/5G and CGNAT cannot connect, TURN relay nearly doubles egress — check the provider's egress policy first; Jibri recording on the main box = resident ffmpeg eats the RAM, put recording on a separate node; guessable room names = anyone with the link can join, production needs lobby + JWT or internal-MUC auth; dual-domain certs need cron + reload on the 90-day renewal or all WebRTC breaks; SFU uplink ~2.5Mbps/seat, a 10-seat meeting ≈ 25Mbps, bandwidth-capped VPS turns video into a slideshow, pin VP8 as the codec baseline since AV1 browser support is uneven). Version note: pin jitsi/jitsi-meet_11653 (2026-12-21 stable, jitsi-meet 1.0.9754, lobby batch reply + prejoin TURN pre-check + SDK native video frame processor hook; the previous stable 2.0.10655 dates to 2025-11-24 — a 13-month gap, upgrade on the stable channel, don't pin forever). Boundaries: <=30 concurrent / internal team / no carrier-grade SLA -> self-host; >100 concurrent or 99.9 SLA or SIP/PSTN dial-in -> multi-node JVB cluster (~$600-1,200/yr) or commercial; consumer-facing -> public-cloud TURN + CDN is cheaper."
---

# $850-1,700/yr → ~$180/yr: Self-Host Jitsi Meet on a VPS — Open-Source Video Conferencing That Replaces Zoom's Per-User Tax + the 40-Minute Free Tier, One 4C16G Box Runs the Full SFU Stack for a 5-10 Person Team, Saving 79-89%

This series has already gutted most of the SaaS head tax: [Authentik](/en/post/vps-authentik-selfhosted-sso-gateway/) and [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/) cover the identity layer, [Supabase](/en/post/vps-supabase-selfhosted-backend-as-a-service-alternative/) covers the data layer. The remaining heavy bill is the **per-seat video-conferencing tax** — Zoom Pro runs $1,700/yr for 10 people, and the free tier cuts meetings off at 40 minutes. Jitsi Meet (jitsi/jitsi-meet, LGPL-2.1) is a complete open-source conferencing stack: browser-native with no client install, SFU architecture that scales horizontally, web app + XMPP signaling + video bridges + TURN, all under one docker compose. The head tax drops to zero; a 5-10 person team runs everything for ~$180/yr all-in.

## 1. The math: how Zoom / Teams / Meet bill in 2026-12

Scenario: a 5- or 10-person team doing daily standups and client meetings. What they pay today:

- **Zoom Workplace 2026-12 list prices** (zoom.com/pricing, cross-checked against third-party 2026-11/12 snapshots):
  - **Basic free**: 1 hoster, but **a single meeting caps at 40 minutes**, 100 participants — daily standups regularly hit the 40-minute wall
  - **Pro $14.16/seat/mo (annual) / $16.99/seat/mo (monthly)**: 30-hour meetings, 100 participants, cloud recordings
  - **Business $18.33/seat/mo (annual) / $21.99 (monthly)**: 300 participants, 30 hours
  - Enterprise is quote-only; annual billing is charged up front, and seat reductions only apply at term end
- **Microsoft Teams**: not sold standalone — **M365 Business Standard $12.50/seat/mo (annual)**; you buy the whole Office bundle to host meetings
- **Google Meet**: not sold standalone — **Workspace Business Standard $14.40/seat/mo (annual)** (Starter at $7.20 includes Meet but caps at 100 participants and lacks the admin tooling)

The math (annual price × seats × 12):

| Team size | Zoom Pro | Zoom Business | Teams (M365 BS) | Google Meet (WS BS) |
|---|---|---|---|---|
| 5 people | **$849.60/yr** | $1,099.80/yr | $750/yr | $864/yr |
| 10 people | **$1,699.20/yr** | $2,199.60/yr | $1,500/yr | $1,728/yr |

All-in self-hosted cost (Hetzner 2026-12 list):

- **Hetzner CX42 (4 vCPU / 16GB, ~$12.5/mo ≈ $150/yr)**: the entire Jitsi stack (web + Prosody + Jicofo + JVB + Jigasi + TURN)
- **R2 backups ~$8/yr** (Prosody user store / .env / certs)
- **Domain ~$15/yr** (two A records: meet.* + turn.*)

**Total ≈ $180/yr → 79% savings for 5 seats ($850→$180), 89% for 10 seats ($1,700→$180)**. Concurrent usage can grow from 5 to 20 and the commercial bill quadruples linearly while the self-hosted bill doesn't move — that's the real advantage of SFU architecture plus zero head tax.

## 2. Architecture: why SFU, not MCU

Five components in the Jitsi stack, all containerized:

- **jitsi-meet**: the React web app (+ React Native mobile shell), the WebRTC client at `meet.example.com`
- **Prosody**: Erlang XMPP server doing signaling (rooms, members, attributes) — light, a few hundred MB
- **Jicofo**: Conference Focus (Java, light) — assigns meetings to bridge nodes, manages recording jobs
- **JVB (Jitsi Videobridge)**: the Java video bridge, the **SFU core** — the heavy one, memory + uplink bound
- **Jigasi**: SIP gateway, optional — dial-in from PBX/phone lines
- **coturn (turnserver container)**: STUN/TURN for NAT traversal and relay

**SFU vs MCU is the core cost model**. An MCU (classic conferencing bridge) mixes every stream server-side and re-encodes — CPU grows roughly with the square of headcount, and it's the root reason commercial vendors charge what they do. Jitsi uses an **SFU (selective forwarding unit)**: each participant sends one full stream to the SFU, and the SFU does not re-encode (it just picks simulcast tiers to forward) — it only forwards. Consequences:

- **The uplink bottleneck is the client, not the server**: ~2.5Mbps each (720p tier), so a 10-person meeting is ≈ 25Mbps straight off the VPS NIC
- **Simulcast**: clients upload 3 tiers (low/med/high); the SFU picks the tier per viewer based on that viewer's bandwidth — weak viewers get low tiers, strong viewers get high, zero server transcoding
- **Horizontal scale**: meetings are independent, Jicofo spreads them across multiple JVBs (coordinated via XMPP MUC); when one box saturates you add nodes, no architecture change

**Where TURN fits**: STUN only helps public-IP + ordinary-NAT clients. **Mobile 4G/5G (often CGNAT), symmetric NAT, and corporate firewalls** break WebRTC direct connectivity — media must relay through TURN (TLS 5349). The cost: TURN-relayed traffic is nearly **doubled egress** (client→TURN→bridge paths instead of direct). Check the provider's egress policy before you buy the VPS (Hetzner is unmetered; clouds billing $0.12/GB egress eat half the savings).

## 3. 30-minute deploy: 4C16G + docker compose + TURN

Baseline: Ubuntu 24.04, Hetzner CX42 (4C16G), domain `meet.example.com` (A record) + `turn.example.com` (A record), firewall open `80/443/tcp`, `3478/udp` (STUN/TURN), `5349/udp+tcp` (TURN TLS), `10000-20000/udp` (WebRTC direct media, optional).

**1. One-click install (official docker compose stack)**

```bash
git clone --depth=1 https://github.com/jitsi/jitsi-meet-git-install.git
cd jitsi-meet-git-install
./configure --domain=meet.example.com --subdomain
./provisioner
```

The provisioner generates the docker compose stack under `/opt/jitsi/` (prosody / jicofo / jvb / jigasi / web / turnserver) plus a `.env`, and self-signs certs on first boot.

**2. Key .env items**

```bash
DOMAIN=meet.example.com
SUBDOMAIN=meet.example.com          # subdomain meetings (optional)
ENABLE_IPV6=false
CONFIG_VISIBILITY=public            # only expose the keys meetings need
# TURN: fixed credential pair (shared between the turnserver container and the web app)
TURNSERVER_USERNAME=jitsi
TURNSERVER_PASSWORD=<openssl rand -base64 24>
# Newer templates support TURNSECRET (time-based credentials, no plaintext password on clients) — check the .env comments
```

**3. Let's Encrypt dual-domain certs + auto-renewal**

```bash
certbot certonly --standalone -d meet.example.com -d turn.example.com
# 90-day renewal hook: reload prosody so the new cert takes effect
echo '0 3 * * * certbot renew --quiet --deploy-hook "docker exec jitsi-prosody xmppctl reload"' >> /etc/cron.d/jitsi-cert
```

**4. Verify**

- Open `https://meet.example.com/test` (any room name) in a browser → join → confirm your audio/video work
- **Real-device TURN check**: join the same room from a phone on 4G/5G (WiFi off) — it works = STUN/TURN configured correctly; desktops work but phones don't is 99% TURN misconfigured or 5349 closed
- `xmpp health-check` (inside the prosody container) shows component connectivity

## 4. Five pitfalls

1. **No TURN/ICE = LAN works, mobile networks are all dead**. Office-to-office goes through STUN fine; 4G/5G (especially CGNAT operator networks) cannot connect directly. Your acceptance test must be a **real phone on 4G/5G joining the meeting**, not two laptops on office WiFi. Side note: TURN-relayed egress is nearly double — fine on unmetered Hetzner, but egress-billed clouds (AWS/GCP) claw back half the savings.
2. **Jibri recording on the main box = RAM exhaustion**. Jibri runs ffmpeg continuously; on a 4C16G box, after giving JVB an 8G heap (pass `_JAVA_OPTIONS=-Xmx8g` into the container environment — a standard JDK variable, guaranteed to take effect) there's nothing left for ffmpeg. Put recording on a **separate 4C8G node** running Jibri (Jicofo assigns it via the Jibri XMPP alias) or skip server-side recording entirely (in-meeting recording in Jitsi is client-side, zero server cost).
3. **Guessable room names = anyone with the link gets in**. Jitsi rooms are public by default — leak the `https://meet.example.com/weekly` link once and the meeting is naked. Three production options: long random room names, enable **lobby** (waiting room, host admits each participant), or **JWT auth** — flip `JWT_ENABLED=true` in `.env` + `JWT_SECRET` (HS256, simplest for small teams) or `JWT_AUTH_DOMAINS` + JWKS (issue RS256 tokens from [Keycloak](/en/post/vps-keycloak-selfhosted-okta-sso-alternative/); employees must log in via SSO to join, and the meeting link itself carries no privilege).
4. **Dual-domain cert renewal must be cron + reload, every 90 days**. Two certs (meet and turn); if the 90-day LE renewal misses, all WebRTC clients refuse to connect (browser cert validation), and a dead TURN cert kills mobile users while desktops limp on — the failure masquerades as "some people can't get in." Verify the section-3 cron hook: `certbot renew --dry-run` passes and manual `xmppctl reload` works.
5. **Bandwidth caps + codec planning**. SFU uplink is ~2.5Mbps/seat (720p tier): 10 seats ≈ 25Mbps, 30 seats ≈ 75Mbps — invisible on unmetered Hetzner, but on egress-billed VPS a busy month can burn hundreds of dollars in transfer. Codecs: Safari can't encode AV1, so mixed-fleet teams pin **VP8** as the baseline — don't force AV1 (marginal bandwidth win, real compatibility loss); enable H.264 only once hardware decode is universal.

## 5. Version note and boundaries

**Version note**: pin `jitsi/jitsi-meet_11653` (2026-12-21 stable, jitsi-meet 1.0.9754: lobby batch-replies multiple admin queries at once, iframe API exposes openPolls, prejoin only checks TURN reachability, SDK native video frame processor hook, Prosody voice-agent features). The previous stable `2.0.10655` dates to 2025-11-24 — a **13-month gap**; Jitsi's release cadence has clearly slowed. Upgrade strategy: follow the stable channel (Jenkins tags it automatically); don't pin an old tag for half a year.

**Boundaries (when NOT to self-host)**:

- **<=30 concurrent / internal team / no carrier-grade SLA** → self-host, $180/yr all-in, this article's setup
- **>100 concurrent / 99.9 SLA / SIP-PSTN phone dial-in** → multi-node JVB cluster (~$600-1,200/yr: four 4C8G boxes + a load balancer) or take Zoom Business / Teams and its SLA
- **Consumer-facing (your customers host the meetings)** → client TURN experience + mobile shells + support costs exceed what the VPS saves; go back to public cloud (Zoom / Tencent Meeting APIs)
- **Cloud recording archive / compliance audit trails** → start with Jibri on a separate node, or just buy the commercial product (recorded-clip storage is Zoom's moat)

Migration cost ≈ 0: employees install zero clients, open the link in a browser (no-install is Jitsi's whole selling point); legacy phone-meeting needs go through Jigasi onto your existing PBX. Cancel the Zoom bill, put `meet.example.com` in the team channel, done in 30 minutes.

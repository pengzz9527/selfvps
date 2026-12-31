---
title: "$10,247-177,100/yr → ~$160-210/yr: Self-Host Wazuh Open-Source SIEM/XDR on a VPS — Retire the Splunk Cloud Per-GB/Day Ladder & IBM QRadar Per-EPS Bill (2026-12 US list: Splunk Cloud min 5 GB/day tier $2,049.30/GB/day/yr = $10,247/yr, 50 GB/day = $63,250/yr, 100 GB/day = $101,200/yr, + Enterprise Security Essentials = $177,100/yr; QRadar 1 appliance 500 EPS + 10K FPM = $12,074/yr), One 4C8G Box / 8C16G Multi-Node Full Stack, Saving 98-99.9%"
date: 2026-12-31T10:20:00+08:00
lastmod: 2026-12-31T10:20:00+08:00
slug: vps-wazuh-siem-selfhosted-splunk-qradar-alternative
tags:
  - "wazuh"
  - "siem"
  - "xdr"
  - "splunk-alternative"
  - "qradar-alternative"
  - "selfhosted"
draft: false
image: /images/posts/vps-wazuh-siem-selfhosted-splunk-qradar-alternative/featured-en.png
description: "Wazuh (wazuh/wazuh, 11 years of maintenance since 2015 as an OSSEC fork, 18,000+ stars (18,025-18,508 Dec 2026 snapshots), 4.14.11 the current stable (2026-11-25, a patch every 3-8 weeks through 2026), 5.0.0 GA 2026-12-15 new engine; license = GPLv2 (4.x bulk) + 5.0 analysis engine AGPL-3.0-or-later + OpenSearch/OpenSearch Dashboards Apache-2.0; no paid feature tier in the self-hosted product, the vendor monetizes Wazuh Cloud / the Professional CTI feed / commercial support) is the self-hosted replacement for Splunk Cloud / IBM QRadar. SIEM is the most expensive 'assumed' line item on the security bill: both vendors bill on volume with a minimum billing unit far above what small teams actually use. Splunk Cloud bills per GB/day on an annual term (G-Cloud 15 list, 2026-01-27): the 5-9 GB/day tier is $2,049.30/GB/day/yr (min 5 GB/day = $10,247/yr), 50-99 is $1,265 (= $63,250/yr), 100-199 is $1,012 (= $101,200/yr); the SIEM application layer (Enterprise Security Essentials) bills separately at $759/GB/day (all-in at 100 GB/day = $177,100/yr). QRadar bills by EPS + FPM, not by GB: one appliance = 500 EPS + 10,000 FPM = $12,074.40/yr (the Community Edition is free but capped at 100 EPS). Self-hosted all-in = Hetzner 4C8G single-node (CX33 ~$97/yr; official minimum 4 vCPU/8GB/50GB, 1-25 agents + 90-day retention = 120 GB) or 8C16G multi-node (CX43 ~$185/yr; 3 indexers + 2 managers, HA) + R2 backups (~$8/yr) + domain (~$15/yr) = ~$160/yr (<=25 agents) -> ~$210/yr (26-100 agents): 98% saved for a small team, 99.7% for 50 endpoints, 99.9% for 100 endpoints including the SIEM application layer, and the bill does not grow with log volume. 30-minute deploy: official wazuh-docker single-node compose (indexer + manager + dashboard, three containers) + vm.max_map_count=262144 + one curl to install the agent (-m host -p 55000); one agent covers FIM with who-data, vulnerability detection, COW cloud-config audit, and log-based detection with MITRE ATT&CK mapping. 4 honest limits (5.0 is two weeks from GA and there is no in-place 4.x upgrade; RAM floor is 8 GB, not a Raspberry Pi tool; the 5.0 engine is AGPL-3.0 network-copyleft + no vendor SLA; the value of the detection rules is your work, and the paid CTI feed is what buys 'faster intelligence'). 4 routes (Splunk within 90 days of renewal: build + run in parallel 2 weeks + cancel before the renewal date; QRadar in-contract: put new fleets on Wazuh, migrate at renewal; zero-migration small team: agents first + Loki in parallel; 8C16G full stack: Wazuh multi-node + Uptime Kuma + Cloudflare Tunnel ~$210/yr). Boundary: need 24/7 SOC + prebuilt content + phone support -> Splunk/Sentinel; >500 endpoints / >500 GB/day enterprise volume -> the cloud vendors' per-GB discounts win."
---

# $10,247-177,100/yr → ~$160-210/yr: Self-Host Wazuh Open-Source SIEM/XDR on a VPS — Retire the Splunk Cloud Per-GB/Day Ladder & IBM QRadar Per-EPS Bill (2026-12 US list: Splunk Cloud min 5 GB/day tier $2,049.30/GB/day/yr = $10,247/yr, 50 GB/day = $63,250/yr, 100 GB/day = $101,200/yr, + Enterprise Security Essentials = $177,100/yr; QRadar 1 appliance 500 EPS + 10K FPM = $12,074/yr), One 4C8G Box / 8C16G Multi-Node Full Stack, Saving 98-99.9%

This series has been dismantling the SaaS bill piece by piece; now it's the most expensive and most "hidden" line item on the security stack — **SIEM (Security Information & Event Management)**. When a mid-size team says "we have a SIEM," it's almost always Splunk or QRadar billing by **GB/day** or **EPS** — the classic "bill shock" zone: the minimum billing unit is 5 GB/day ($10K/yr), every time log volume crosses a tier the bill jumps a tier, and to actually *use* it as a SIEM (the Enterprise Security application layer) you buy a second license on top. The self-hosted replacement is [Wazuh](https://github.com/wazuh/wazuh) (wazuh/wazuh, GPLv2 + 5.0 engine AGPL-3.0, 11 years of maintenance since 2015 as an OSSEC fork, 18,000+ stars, 4.14.11 the current stable, 5.0.0 released 2026-12-15) — $0 license, all-in ~$160/yr on a 4C8G VPS, a single agent covering FIM + vulnerability detection + config audit + log-based detection + MITRE mapping, and **the bill does not grow with log volume**: [Loki](/en/post/vps-loki-selfhosted-log-aggregation/) solved "log aggregation," [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) solved "status pages" — SIEM is the last "expensive-assumed" bone on the security bill.

## 1. The math: how Splunk / QRadar charge in 2026

Scenario: a team of 10-100 endpoints (VPS, containers, CI runners, office machines) that needs centralized logging + FIM + vulnerability detection, currently paying Splunk Cloud or QRadar:

- **Splunk Cloud 2026-12 list prices** (Splunk end-customer list filed on G-Cloud 15, 2026-01-27, USD, per GB/day/yr, annual term, billed on daily peak):
  - **Minimum billing unit = 5 GB/day** (5-9 tier $2,049.30/GB/day/yr) — even if you ingest 1 GB/day you buy 5 GB/day = **$10,246.50/yr**
  - 10-19 tier $1,745.70; 20-49 tier $1,518.00; **50-99 tier $1,265 → 50 GB/day = $63,250/yr**; **100-199 tier $1,012 → 100 GB/day = $101,200/yr**; 500-999 tier $851 → 500 GB/day = $425,500/yr
  - **The SIEM application layer (Enterprise Security Essentials) bills separately**: 100-199 tier +$759/GB/day/yr → at 100 GB/day = $1,012 + $759 = $1,771/GB/day = **$177,100/yr** (all-in with ES)
  - Includes 90 days of searchable storage; extra searchable $690/500GB/yr, archive $276/block (restore ≤24h, re-search capped at 30 days)
  - **Every new source / noisy day pushes you into the next tier** — that is the essence of the bill shock
- **IBM QRadar SIEM 2026-12 list prices** (AWS Marketplace, quote-only through every channel, no published per-GB):
  - **Bills by EPS (events/sec) + FPM (flows/min), not by GB**: one SIEM appliance = **500 EPS + 10,000 FPM = $12,074.40/yr**; scale up by adding appliances
  - Community Edition is free (capped at 100 EPS) — enough for a single-machine demo, but no retention and no central dashboard
- **Microsoft Sentinel** (for reference): 50 GB/day promo tier = $58,856/yr, 100 GB/day commitment tier = $108,040/yr

Math (list × annual term vs self-hosted, full year-one price, no discounts applied):

| Fleet size (endpoints) | Daily log volume | Splunk Cloud (2026-12 list) | Annual cost | Self-hosted Wazuh (all-in) | Saved |
|---|---|---|---|---|---|
| 1-25 | ~1-5 GB/day | min 5 GB/day @ $2,049.30/GB/day | **~$10,247/yr** | **~$160/yr** | 98% |
| 26-50 | ~5-50 GB/day | 50 GB/day @ $1,265/GB/day | **~$63,250/yr** | **~$210/yr** | 99.7% |
| 51-100 | ~50-100 GB/day | 100 GB/day @ $1,012/GB/day | **~$101,200/yr** | **~$210/yr** | 99.8% |
| 51-100 + SIEM app layer | 100 GB/day | + ES Essentials $759/GB/day | **~$177,100/yr** | **~$210/yr** | 99.9% |

QRadar in the same table: 26-50 endpoints (~500 EPS) = one appliance **$12,074.40/yr** vs self-hosted Wazuh ~$160/yr → 98.7% saved.

Two things to notice: first, **Splunk bills twice — "daily-peak GB × annual term" plus the "SIEM application layer"** — you pay not just to store logs but to *use the SIEM*. Second, **the minimum billing units (5 GB/day, 500 EPS) far exceed what a small team actually uses** — the bill shock is not "more costs more," it's "even a little costs a fortune." Self-hosted Wazuh is a fixed ~$160-210/yr that does not grow with log volume, and nobody meters your logs.

Self-hosted all-in cost (Hetzner, 2026-12 list, post the April/June 2026 hikes):

- **Hetzner 4C8G VPS (CX33, ~$97/yr)**: official single-node minimum = 4 vCPU / 8 GB / 50 GB; 1-25 agents + 90-day retention = 120 GB disk (add a ~$40/yr volume)
- **Hetzner 8C16G VPS (CX43, ~$185/yr)**: 26-100 agents / multi-node HA = 3 indexers + 2 managers + dashboard
- **R2 backups ~$8/yr**: daily OpenSearch snapshots + `./etc` (rules / agents / keys) encrypted upload
- **Domain ~$15/yr**: wazuh.example.com, dashboard behind an nginx reverse proxy
- **$0 license**: GPLv2 (4.x) / AGPL-3.0 engine (5.0) — free for commercial self-hosting (caveat in limit #3 below)

**Total ≈ $160/yr (4C8G, ≤25 agents) → ~$210/yr for 26-100 agents (8C16G).** Fleet grows from 25 to 100 endpoints: the Splunk bill goes $10,247 → $101,200-177,100 (10-17×), the self-hosted bill goes $160 → $210 (+31%).

## 2. What Wazuh is: a four-component open-source SIEM + XDR stack

- **wazuh/wazuh, GPLv2 (4.x bulk) + 5.0 engine AGPL-3.0-or-later + OpenSearch/Dashboards Apache-2.0** (all OSI-approved open source — note the 5.0 engine is AGPL network-copyleft, see limit 3). Forked from OSSEC (a host-intrusion-detection system that had drifted into maintenance mode) in 2015; **11 years of maintenance**, **18,000+ stars (Dec 2026 multi-source snapshots 18,025-18,508), 2,700-2,900 forks**
- **Current stable 4.14.11 (2026-11-25)**, the 4.14 line patched every 3-8 weeks through 2026; **5.0.0 GA 2026-12-15** (new engine, detection moved into the indexer, agent protocol upgraded to HTTPS + token enrollment, **no in-place upgrade from 4.x**)
- **Four components**: **agent** (Linux/Windows/macOS/containers, a lightweight C binary) → **manager** (normalization, alert correlation, FIM, vulnerability detection) → **indexer** (OpenSearch, storage + detection-rule execution, JVM heap defaults to 2 GB) → **dashboard** (OpenSearch Dashboards, visualization + MITRE mapping)
- **One agent, four detections**: **FIM** (file integrity with who-data — who changed what and when), **vulnerability detection** (OS + package + app CVE matching), **COW / cloud-config audit**, **log-based detection** (syslog / Windows events / JSON, thousands of built-in rules + MITRE ATT&CK mapping)
- **How the vendor monetizes**: the self-hosted product has **no paid feature tier** — Wazuh Inc. sells **Wazuh Cloud** (hosted), the **Professional CTI feed** (paid threat intel, faster content updates), and commercial support; the self-hosted edition is feature-complete, nothing is paywalled

## 3. Deployment: 4C8G single-node compose (~30 minutes)

Hetzner 4C8G (CX33, ~$97/yr) + Docker, official wazuh-docker quick-start:

```sh
# 0. kernel parameter (OpenSearch indexer hard requirement; Linux default 65530 is too low)
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.d/99-wazuh.conf

# 1. install Docker (skip if present)
bash <(wget -qO- https://get.docker.com)

# 2. official single-node compose (indexer + manager + dashboard, three containers; /etc + /var persisted)
git clone --depth 1 --branch v4.14.11 https://github.com/wazuh/wazuh-docker
cd wazuh-docker
sudo sh install.sh wazuh-single
```

Ports and firewall (UFW):

| Port | Proto | Purpose | Close if unused |
|---|---|---|---|
| 55000 | TCP | agent ↔ manager comms (4.x) | — |
| 1514 / 1515 | TCP | agent comms / enrollment | — |
| 514 | UDP | remote syslog input | **close if unused** |
| 9200 | TCP | indexer (OpenSearch), **internal only** | **never expose publicly** |
| 443 | TCP | dashboard (nginx reverse proxy) | — |
| 5601 | TCP | dashboard direct | **close if using the 443 proxy** |

```sh
sudo ufw allow 443/tcp
sudo ufw allow 55000/tcp
sudo ufw allow 1514:1515/tcp
sudo ufw deny 9200
sudo ufw enable
```

**Security detail**: 9200 (the indexer) is the **data plane** — exposing it publicly = anyone can read every security log and delete your indices. In production put the dashboard + 55000 behind a reverse proxy (nginx / Caddy) with **IP allowlisting or mTLS**, and use [Cloudflare Tunnel](/en/post/vps-cloudflare-tunnel-zero-trust/) to put 55000 inside a zero-trust network; never expose 5601.

Agent enrollment (one command):

```sh
curl -so wazuh-agent.sh https://packages.wazuh.com/4.14/wazuh-agent.sh
sudo sh wazuh-agent.sh -m wazuh.example.com -p 55000
```

1. **First enrollment** prints the manager auth key — save it and reuse it across agents; from 5.0 it moves to **token enrollment + HTTPS 1517**, no more shared password (one of the key security improvements)
2. **FIM**: configure the watched directories (e.g. `/etc`, `/root/.ssh`, web roots) in the dashboard; who-data records who changed what and when
3. **Vulnerability detection**: the first feed load is 15 GB → a few minutes up to ~2h; until the log reports the feed fully loaded, the Vulnerability tab stays empty (expected, not broken)
4. **Backups**: daily OpenSearch snapshot + `./etc` (rules / agents / keys) encrypted to R2; an upgrade = pin the version tag and reinstall, **5.0 requires a fresh stack** (no in-place upgrade)

## 4. Four honest limits

1. **5.0 is two weeks from GA + no in-place 4.x upgrade**: 5.0.0 (2026-12-15) is the new AGPL-3.0 engine; **you cannot migrate 4.x → 5.0 in place** — build a new stack and re-enroll agents; custom 4.x rules/decoders must be rewritten for 5.0 (detection rules move to Sigma-format YAML). Pin **4.14.11** in production (battle-tested), test 5.0 in a lab.
2. **Not a "Raspberry Pi" tool — RAM is a hard floor**: official single-node minimum = 4 vCPU / 8 GB / 50 GB, indexer JVM heap 2 GB, `vm.max_map_count` must be raised to 262144; 1-25 agents + 90-day retention = 120 GB disk. This is the **most resource-hungry** tool in the series — a 2C4G won't run it.
3. **AGPL-3.0 (5.0 engine) network copyleft + no vendor SLA**: self-hosted internal commercial use is free; but if you offer **modified** Wazuh as a network service to external customers, you must open-source the modifications (pure self-use has no such obligation). No phone support — community + Wazuh Cloud; the VPS is your NoC, so put the indexer on a **different provider/region** than the agents (if the whole datacenter dies, both ends go dark).
4. **The value of the detection rules is your work**: Wazuh ships thousands of built-in rules + MITRE mapping, but the "Professional CTI feed" (faster intel) is a paid add-on; false-positive tuning, runbooks, and on-call are all on you. What you give up is the prebuilt content + 24/7 SOC of Splunk / Sentinel.

## 5. Four migration routes

- **Route 1: Splunk Cloud within 90 days of renewal (biggest saving)**: build the self-hosted Wazuh → run in parallel for 2 weeks (confirm FIM / vulnerability / log detections are all wired up, tune false positives) → **cancel before the renewal date** (Splunk annual contracts don't refund the unused months; miss the window = pay a full year). Year-one 5 GB/day tier $10,247 → ~$160 (98% saved).
- **Route 2: QRadar under contract (enterprise quote)**: one appliance of 500 EPS / 10K FPM = $12,074/yr vs ~$160-210/yr self-hosted; if the enterprise contract is live, put *new* fleets on Wazuh and migrate at renewal — don't touch the in-contract appliance.
- **Route 3: zero-migration small team (≤25 endpoints)**: install Wazuh agents on your existing VPS + [Loki](/en/post/vps-loki-selfhosted-log-aggregation/) and run free for 2 weeks (the agent is a lightweight C binary, <1% CPU); if it earns its keep, add one 4C8G box for the indexer.
- **Route 4: 8C16G full-stack security backroom (~$210/yr)**: Wazuh multi-node (3 indexers + 2 managers, HA) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) (status pages) + [Cloudflare Tunnel](/en/post/vps-cloudflare-tunnel-zero-trust/) (zero-trust ingress) — all three on one 8C16G, an order of magnitude cheaper than Splunk's lowest tier.

## 6. When to stay on the SaaS

- You need **24/7 SOC + prebuilt content + phone support**: Splunk Cloud / Microsoft Sentinel — compliance and outsourced monitoring are worth the money; self-hosted = community + you are the SOC
- Multi-region + **global log aggregation / low latency** requirements: Splunk's global ingest network still wins; self-hosted can add multi-region indexers + R2 cross-region replication
- **>500 endpoints / >500 GB/day enterprise volume**: the scale economics of self-hosted multi-node indexers flatten, while Splunk's per-GB list price *falls* with volume (500-999 tier $851/GB/day) — the crossover is right around here
- Pure **single-machine demo / testing**: the QRadar Community Edition (100 EPS free) or a lone Wazuh agent is enough — don't stand up the whole stack

**The numbers, again**: 1-25 endpoints $10,247/yr (Splunk's minimum tier) → ~$160/yr (98% saved); 50 endpoints $63,250/yr → ~$210/yr (99.7% saved); 100 endpoints including the SIEM application layer $177,100/yr → ~$210/yr (99.9% saved). SIEM is the most "expensive-assumed" line item on the security bill — the per-GB bill shock is, at its core, "even a little costs a fortune," and self-hosted Wazuh is the first option where the bill simply doesn't grow with your log volume.

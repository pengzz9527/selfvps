---
title: "$684-15,800/yr → ~$103-180/yr: Self-Host MongoDB Community on a VPS — Retire the MongoDB Atlas Per-Hour + Per-GB Storage Bill & the 3x HA Node Multiplier (2026-12 US list cross-check: M10 $0.08/hr = $56.94/mo, M20 $0.20/hr = $146.72/mo, M30 $0.54-0.58/hr ≈ $388-423/mo, M40 $0.93-1.13/hr ≈ $680-825/mo, all single-node list; storage extra at $0.30/GB-mo, backups $0.14/GB-mo, egress $0.09/GB; production 3-node HA = 3x list), One 2C4G/4C8G Box Fully Inclusive, Saving 85-99%"
date: 2027-01-02T10:20:00+08:00
lastmod: 2027-01-02T10:20:00+08:00
slug: vps-mongodb-selfhosted-atlas-alternative
tags:
  - "mongodb"
  - "atlas-alternative"
  - "database"
  - "selfhosted"
draft: false
image: /images/posts/vps-mongodb-selfhosted-atlas-alternative/featured-en.png
description: "MongoDB Atlas is the thickest four-table bill in cloud databases: compute billed hourly (single-node list price), storage billed per GB-month on top, continuous backups billed per GB-month again, egress billed per GB, and production replica sets at 3 nodes = 3x. 2026-12 US list cross-check (US East N. Virginia, verified 2026-12-04 public read + mongodb.com/pricing) — M0 free (512MB, 100 ops/s, dev only), Flex $8-30/mo (5GB storage, no egress, great for staging), M10 $0.08/hr = $56.94/mo (2GB/2 burstable vCPU/10-128GB), M20 $0.20/hr = $146.72/mo (4GB/20-256GB), M30 $0.54-0.58/hr ≈ $388-423/mo (8GB/40-512GB), M40 $0.93-1.13/hr ≈ $680-825/mo (16GB/80GB-1TB; M40 Gen2 to 128TB), M50 $2.00/hr = $1,436.64/mo; add-ons: storage $0.30/GB-mo, backups $0.14/GB-mo, egress $0.01-0.09/GB ($0.09 public). Scenario bills (single-node list x nodes + storage/backup): M10 single ≈ $684/yr; M10 x3 production HA ≈ $2,150/yr; M30 x3 production HA ≈ $15,800/yr; M40 x3 ≈ $30,000/yr. Self-hosted fully inclusive = Hetzner 2C4G (~$80/yr) + R2 backups (~$8/yr) + domain (~$15/yr) ≈ $103/yr (4C8G full stack ~$180/yr; 3x 2C4G replica set ≈ $310/yr). MongoDB Community (SSPL 1.0; 9.0.9 current stable 2026-12-09; 8.3.18 security release 2026-12-08; 8.0 line EOL 2029-10-31) runs in one container in 30 minutes: mongo:9.0 + auth + WiredTiger + mongodump-to-R2 snapshots. 4 honest limits (SSPL is not OSI open source, HA means you build the 3-node set yourself, no true PITR — snapshot interval + oplog window only, no vendor SLA / audit logs / encryption-at-rest enterprise features). 4 routes (M10/M20 3-node teams: single 2C4G + 6h snapshots saves 85-95%; M30/M40 3-node: 4C8G saves 97-99%; M0/Flex scale: keep M0 free or $103/yr fully self-managed; new projects: start self-hosted, migration stays reversible both ways). Boundary: >1TB datasets, HIPAA/ISO compliance reports + 24x7 support, enterprise features (MMS auto-scaling / audit / EPEK) -> keep Atlas Enterprise or dedicated cloud."
---

# $684-15,800/yr → ~$103-180/yr: Self-Host MongoDB Community on a VPS — Retire the MongoDB Atlas Per-Hour + Per-GB Storage Bill & the 3x HA Node Multiplier (2026-12 US list cross-check: M10 $0.08/hr = $56.94/mo, M20 $0.20/hr = $146.72/mo, M30 $0.54-0.58/hr ≈ $388-423/mo, M40 $0.93-1.13/hr ≈ $680-825/mo, all single-node list; storage extra at $0.30/GB-mo, backups $0.14/GB-mo, egress $0.09/GB; production 3-node HA = 3x list), One 2C4G/4C8G Box Fully Inclusive, Saving 85-99%

This series has been working through cloud bills line by line; up next is **databases** — the kind with four overlapping tables. MongoDB Atlas is the textbook "list price looks fine, the total isn't" case: compute billed hourly (**single-node** list), storage billed per GB-month **on top**, continuous backups per GB-month **again**, egress per GB **yet again** — and production usually means a 3-node replica set, so **multiply by 3**. The self-hosted alternative is [MongoDB Community](https://www.mongodb.com/try/download/community) (SSPL 1.0, 9.0.9 current stable) — $0 license, one 2C4G VPS at ~$103/yr all-inclusive for infrastructure, and a bill that **doesn't grow with storage, IOPS, or node count**.

## 1. The math: how Atlas's 2026/2027 list price works

Verified 2026-12 (US East N. Virginia list, USD, cross-checked against a 2026-12-04 public read + mongodb.com/pricing):

- **M0 (free forever)**: 512MB storage, shared CPU/RAM, 32MB sort memory, **100 ops/s cap** — learning + staging only
- **Flex**: $8-30/mo (banded by ops/s, $0.011-0.0411/hr), 5GB storage included, **no egress charge** — the friendliest tier for small projects
- **M10** (2GB / 2 burstable vCPU / 10-128GB): $0.08/hr = **$56.94/mo**
- **M20** (4GB / 20-256GB): $0.20/hr = **$146.72/mo**
- **M30** (8GB / 40-512GB): $0.54-0.58/hr ≈ **$388-423/mo**
- **M40** (16GB / 80GB-1TB; M40 Gen2 to 128TB): $0.93-1.13/hr ≈ **$680-825/mo**
- **M50** (32GB): $2.00/hr = **$1,436.64/mo**

**Three cuts from the four stacked tables**:

1. **Storage $0.30/GB-mo is extra** — an M30 holding 100GB is $400 compute + $30 storage = $430/mo; the list price only shows you half of that
2. **Continuous backups $0.14/GB-mo are extra again** — 100GB adds another $14/mo (this is the PITR selling point)
3. **Production = 3 nodes ×3** — list prices are **per node**; a production replica set (primary + 2 secondaries) bills for 3 nodes, so M10 production actually starts at $171/mo, not $57
4. (bonus) **Egress $0.01-0.09/GB** (public at $0.09) — backup exports, cross-region replication, and read replicas all leak money here

**Scenario bills** (single-node list × node count + storage/backup):

| Scenario | Atlas bill | Notes |
| --- | --- | --- |
| M10 single node | **$684/yr** | small team / single-node prod (no HA) |
| M10 × 3 production HA (20GB data) | **~$2,150/yr** | 3×$56.94 + $6 storage + $2.80 backup |
| M30 × 3 production HA (100GB data) | **~$15,800/yr** | 3×$400 + $30 + $14 |
| M40 × 3 production HA (200GB data) | **~$30,000/yr** | 3×$700 + $60 + $28 |

The counter-intuitive point: Atlas sells you "**per node, per GB, per minute**" — double the data and the storage line doubles, add a replica node and the whole compute line ×3, add continuous backup and that's another line. A self-hosted MongoDB Community bill is **flat infrastructure**: 50GB of data and 5GB of data run on the same $103-180/yr box, with backups on R2 at ~$8/yr.

## 2. MongoDB Community: a production database in one container

[MongoDB](https://github.com/mongodb/mongo) (**SSPL 1.0**, first released 2007, 20 years of maintenance) — the Community edition is the self-hosted form of the same engine as Atlas:

- **WiredTiger storage engine**: document model + replica sets + sharding (sharding runs small-scale on one box; the horizontal scale-up path is complete)
- **oplog**: the foundation of replication, online migration, and quasi-PITR (full dump + oplog tail is how you migrate)
- **Full query capabilities**: aggregation pipelines, transactions (within a replica set), views, time-series collections — every query that runs on Atlas runs on Community
- **License in one line**: SSPL 1.0 — **free for internal use**, but SSPL is not OSI-approved open source (the source-disclosure trigger only fires if you offer it as a competing database service); this is limit #1 below

**Version line (2027-01, pin 9.0.9)**:

| Version | Date | Notes |
| --- | --- | --- |
| **v9.0.9 (current stable)** | 2026-12-09 | 9.0 line patch |
| **v8.3.18** | 2026-12-08 | final 8.3 line release, flagged by MongoDB as "security and reliability improvements" |
| 8.0 line | EOL 2029-10-31 | official docker image metadata |

Rule: **pin `mongo:9.0` (9.0.9); conservative track uses `mongo:8.3` (8.3.18)**. Since 8.x, the on-prem line keeps getting security releases on minor bumps — just follow the patch cadence.

## 3. Deploy: 30 minutes, one container + a snapshot pipeline

Sizing: **2C4G Hetzner (~$80/yr)** covers a 4-8GB working set (20-40GB total data — WiredTiger evicts cold pages on its own); **4C8G (~$180/yr full-stack basis, incl. R2 ~$8/yr + domain ~$15/yr)** covers an 8-16GB working set (50-100GB total). Official docker single container + Caddy reverse proxy (27017 never on the public internet):

```yaml
# docker-compose.yml (sketch, single-node production)
services:
  mongo:
    image: mongo:9.0
    restart: unless-stopped
    command: mongod --auth --replSetName rs0   # replica-set mode enables transactions + oplog
    volumes:
      - dbdata:/data/db
      - conf:/etc/mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: <strong-pass>
    ports: ['127.0.0.1:27017:27017']
volumes:
  dbdata:
```

- **First init (~3 min)**: `rs.initiate()` + `sh.enableSharding()` (skip sharding for now); auth is mandatory, 27017 stays bound to loopback — reach it through Caddy/TLS or [WireGuard](/en/post/wireguard-vps-vpn-guide/)
- **Backups (same pipeline as the [R2 series](/en/post/vps-tar-backup-pipeline-r2/))**: cron `mongodump --gzip` every 6h → R2 (~$8/yr); **your oplog retention window is your quasi-PITR window** — `replSetResizeOplog` to 24h+ before you can tolerate 24h of loss
- **Migration (Atlas → self-hosted)**: `mongodump` (full) + oplog tail, or join the VPS node to the Atlas replica set with `rs.add()` for an **online sync** (most stable inside one region) — cut over only when the secondary's lag hits 0
- **Monitoring**: [VictoriaMetrics](/en/post/vps-victoriametrics-selfhosted-metrics-store/) on the built-in Prometheus endpoint mongod 8.2+ ships with (on by default, port 9249) + [Uptime Kuma](/en/post/vps-uptime-kuma-monitoring/) liveness + disk >80% alert (dbdata is the main growth source)

## 4. 4 honest limits

1. **SSPL is not OSI open source**: internal use is fine, but SSPL's "offer this as a service, open your entire stack" clause means **legal should sign off before you build a database product on it**; audit logs, encryption-at-rest, and MMS auto-scaling are not in Community
2. **HA is on you**: Atlas's 3-node auto-failover is a product; self-hosted means accepting a single node (RPO = last snapshot, RTO = minutes) or actually running 3 nodes (3×2C4G ≈ $310/yr — still 85% cheaper than Atlas M10 HA at $2,150/yr) plus arbiter/monitoring
3. **No true PITR**: Atlas continuous backups restore to any minute; self-hosted = snapshot interval + oplog window, so your loss floor is whatever your oplog retention is (24h window = up to 24h of loss)
4. **No vendor SLA / your IOPS are rented**: Hetzner NVMe IOPS have burst caps (sustained heavy writes queue up), while Atlas storage auto-scales IOPS with GB; Community support is forums + paid tickets — the self-host value only holds if "you are the ops team"

## 5. 4 routes (pick by your scenario)

1. **Atlas M10/M20 3-node small-team production ($2,150-5,300/yr)**: one 2C4G + `mongo:9.0` with auth + 6h snapshots to R2 + 24h oplog → **save 85-95%**; if you must have HA, add two more 2C4G boxes for a 3-node set (~$310/yr, still 85% savings)
2. **Atlas M30/M40 3-node ($15,800-30,000/yr)**: 4C8G single node (~$180/yr) or 4C8G primary + 2C4G read replica (~$280/yr); online-sync via `rs.add()` for a week, compare p95 latency, cut over — **save 97-99%**
3. **M0-free / Flex $8-30/mo scale**: <5GB data, <100 ops/s — keep M0 for staging ($0); for production, a $103/yr 2C4G beats Flex's top band ($360/yr) by 71% and deletes both the ops cap and the storage cap
4. **New projects**: start self-hosted (30 minutes with `mongo:9.0`), never open the Atlas account; if you later want managed, `mongodump`/replica-set sync is **reversible in both directions** — no lock-in

## Boundary: when to stay on Atlas

>1TB datasets (auto-scaling storage + IOPS scaling has real value), HIPAA/ISO compliance reports + 24×7 vendor support, or enterprise features (MMS auto-scaling / audit logs / EPEK) — Atlas Enterprise's premium buys you transferred responsibility. Everything else: the bigger the data, the more nodes, the more frequent the backups, the wider the gap between the four stacked tables and your flat $103-180/yr bill — move this line into the self-hosted box.

---
title: "Metrics Billed Per Series? Self-Host VictoriaMetrics on a 1C2G VPS at $0 Marginal Cost"
date: 2026-12-04
slug: vps-victoriametrics-selfhosted-metrics-store
tags: ["VPS", "VictoriaMetrics", "Prometheus", "Time-Series Database", "Monitoring", "Self-hosting", "Cloud Cost Savings", "DevOps", "Grafana", "InfluxDB"]
draft: false
image: /images/posts/vps-victoriametrics-selfhosted-metrics-store/featured.png
description: "VictoriaMetrics (single Go binary, ~30-80MB idle) comfortably holds 50k 15s-interval time series on a 1C2G VPS at $0 marginal cost, replacing managed Prometheus / InfluxDB Cloud / Datadog metrics ($20-150/mo billed per series/host/metric). vlogs storage is 10-30x smaller than Prometheus TSDB; 50k series costs 0.1-0.4GB/month on disk. Native Prometheus remote_write ingestion means Grafana only changes the data-source URL. 30-min deploy: Docker + vmagent (prometheus.yml-compatible scrape config) + a 7-day dual-write cutover; docker 900M hard cap prevents OOM; 3 alerts (/health, disk >80%, vm_rows cardinality drift) + weekly restic backup to R2 ($0 egress); 5 pitfalls (high-cardinality labels, unbounded retention, migration dual-write, query OOM, burst-disk compaction IO spikes); boundary: cluster edition past 50M series / multi-tenant."
---

# Metrics Billed Per Series? Self-Host VictoriaMetrics on a 1C2G VPS at $0 Marginal Cost

Managed time-series (metrics) storage is all priced **per series / per host / per metric**: Datadog bills per host plus custom metrics, InfluxDB Cloud bills by usage, Grafana Cloud gives you a small free tier then jumps to paid. At "small-but-not-tiny" scale — 50k series, 30-day retention — managed pricing is actually the **most expensive per unit**: most of what you pay is SLA and ops premium, not storage.

Metrics is one of the best self-hosting ROI scenarios: **single binary, zero dependencies, extreme on-disk compression, PromQL-compatible queries**. VictoriaMetrics on a 1C2G (minimum) / 2C4G (comfortable) VPS fits 30-90 days of 50k series into a 40GB disk at **$0 marginal cost** (attached to an existing VPS) or $5-9/mo (dedicated 40GB SSD VPS).

## 1. The Cost Math: Do It Before You Build

Scenario: personal/small team monitoring 5-10 hosts (node_exporter + app metrics), ~50k active series in total, 15s scrape interval, 30-90 day retention.

| Option | Unit price (approx.) | Monthly at this scale | Notes |
|------|:---:|:---:|------|
| Datadog | $15-31.50/host + $15/100k custom metrics | ~$80-200 | 5 hosts + 100k custom metrics minimum |
| InfluxDB Cloud | $15-30/mo start, usage-based | ~$30-100 | 1GB floor, scales up |
| Grafana Cloud (Mimir) | Free 10k series, then $35-37/mo | ~$35-100 | Free tier only covers 10k series / 15d |
| AWS Managed Prometheus | $0.014/GB ingested + $0.011/GB stored | ~$30-80 | Metered; cold storage extra |
| **Self-hosted VictoriaMetrics (existing 1C2G VPS)** | **$0** | **$0** | Rides an existing VPS, ~1GB RAM |
| **Self-hosted (dedicated 40GB SSD VPS)** | $5-9/mo (Hetzner/Netcup) | **$5-9** | Replaces every option above |

**Saves $300-1800/yr**, and the data stays yours (export, deletion, retention all under your control). Caveat: the managed version's real value is a 99.9%+ SLA and zero ops — if 30 minutes of dead metrics costs you nothing, self-hosting is the rational choice.

## 2. What VictoriaMetrics Is: One Binary Runs the Whole Metrics Chain

**VictoriaMetrics** (AGPLv3, v2.0 engine by default) is an open-source time-series DB with a small core surface:

- **Single-node edition**: one ~30MB Go binary, 40-80MB idle RSS, doing **ingest + storage + PromQL queries** in one process. No Kafka, no Cassandra, no Redis.
- **vlogs + vblock storage**: **10-30x** smaller on disk than Prometheus TSDB (official benchmark); 50k series for 30 days ≈ 0.1-0.4GB.
- **Full ingest compatibility**: `/api/v1/write` accepts **Prometheus remote_write** directly, plus InfluxLine, Graphite, OpenTSDB, OTLP, JSON/CSV/text — migration doesn't touch a single exporter.
- **Query layer**: 100% PromQL compatible (Grafana dashboards move as-is), plus MQL (a SQL subset) for ad-hoc queries.
- **vmagent**: single-binary scraper; its `scrape.yml` syntax is **a direct copy of prometheus.yml**, 50-2000 targets per instance.
- **Cluster edition** (vmagent/vminsert/vmselect/vmstorage): for >50M series or multi-tenant; out of scope here.

In one line: **Prometheus scrapes, VictoriaMetrics stores and serves** — or Prometheus acts only as a remote_write relay. Both paths work.

## 3. Deployment: Docker + vmagent + Caddy (Debian 12 / Ubuntu 22.04+, 1C2G up)

```bash
# 0) Data directory
mkdir -p /opt/vmdata /opt/vmagent

# 1) Single-node VictoriaMetrics (pin an explicit tag in prod; --memory hard cap so a 1C2G box never takes down neighbors)
docker run -d --restart unless-stopped --name vm \
  --memory=900m --cpus=1.5 \
  -v /opt/vmdata:/storage \
  -p 127.0.0.1:8428:8428 \
  victoriametrics/victoria-vm:latest \
  -storage.dataPath=/storage \
  -retentionPeriod=3 \
  -httpListenAddress=:8428

# 2) vmagent: prometheus.yml-compatible scrape config, remote-writes into VM
```

`/opt/vmagent/scrape.yml` (paste your existing `prometheus.yml` `scrape_configs` straight in):

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: vm
    static_configs: [{targets: ["127.0.0.1:8428"]}]   # VM self-metrics (vm_rows / vm_rows_processed_per_second)
  - job_name: vps
    static_configs: [{targets: ["127.0.0.1:9100"]}]    # node_exporter
  - job_name: caddy
    static_configs: [{targets: ["127.0.0.1:9101"]}]
```

```bash
docker run -d --restart unless-stopped --name vmagent \
  --memory=512m --cpus=1.0 \
  -v /opt/vmagent:/etc/vmagent \
  -p 127.0.0.1:8429:8429 \
  victoriametrics/vmagent:latest \
  -remoteWrite.url=http://127.0.0.1:8428/api/v1/write \
  -config.scrapeFile=/etc/vmagent/scrape.yml
```

**Grafana** (Docker, port 3000 loopback-only): add a Prometheus-type data source with URL `http://127.0.0.1:8428` — existing dashboards need zero PromQL changes. 8428 binds **127.0.0.1 only**; public entry goes through Caddy with Basic Auth in front of Grafana:

```
# /etc/caddy/Caddyfile
metrics.example.com {
    encode zstd gzip
    basic_auth {
        admin <hash from caddy hash-password>
    }
    reverse_proxy 127.0.0.1:3000
}
```

Prefer bare binaries: drop Docker, run the official release under systemd with `MemoryMax=900M` / `CPUQuota=150%` — same caps, same result.

## 4. Migration Paths: Existing Prometheus / InfluxDB

**Path A: existing Prometheus** (recommended, 7-day dual write then cutover):

```yaml
# prometheus.yml: cut TSDB retention to 2h (buffer only), ship everything to VM
storage:
  tsdb:
    retention: 2h
remote_write:
  - url: http://127.0.0.1:8428/api/v1/write
    queue_config:
      max_samples_per_send: 1000
      capacity: 20000
```

Run 7 days, watch VM's `vm_rows` and Grafana data parity → point Grafana at 8428 → stop Prometheus (or keep it as a pure scraper). **Cutover order matters: verify, then stop — never the reverse**, or Grafana points at an empty store.

**Path B: existing InfluxDB + Telegraf**: switch Telegraf's `[[outputs.influxdb]]` to HTTP line protocol aimed at VM's importer:

```toml
[[outputs.http]]
  url = "http://127.0.0.1:8428/api/v1/import/influx"
  data_format = "influx"
```

Bulk-load history with `influx_inspect export` → line protocol → `POST /api/v1/import/influx` (million-line scale: 1-3 minutes).

## 5. Monitoring & Alerts (Three Is Enough)

1. **Kuma HTTP probe**: `http://127.0.0.1:8428/health`, down 2 min = critical (dead VM = dead observability; highest-priority alert by definition).
2. **Disk watermark** (cron every 10 min, `df` on `/opt/vmdata`):

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/vmdata | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/2/ping" \
  --data "status=down&message=vmdata ${USE}% > 80% (retention overflow, see Pitfall 2)"
```

3. **Series cardinality drift** (`vm_rows` past threshold = some new service is emitting high-cardinality labels):

```bash
ROWS=$(curl -fsS 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=vm_rows' | jq -r '.data.result[0].value[1]')
[ "$(awk "BEGIN{print ($ROWS>100000)}")" = 1 ] && \
  curl -fsS -X POST "$KUMA_API/api/checks/3/ping" \
  --data "status=down&message=vm_rows=${ROWS} > 100k (50k is the 1C2G budget; find the new job's labels, see Pitfall 1)"
```

**Backup**: weekly restic of `/opt/vmdata` → Cloudflare R2 ($0 egress; vlogs is already 10-30x compressed, weekly delta for 50k series is typically <200MB, ~10GB/yr max). `docker stop vm` before backing up (in-progress vlogs `.inprogress` files corrupt incremental restores if copied live), or at minimum `--exclude '/storage/vlogs/.inprogress'`; monthly restore drill into a scratch instance on port 8430.

## 6. Measured Expectations (1C2G / 2C4G VPS)

- **Idle**: VM 40-80MB + vmagent 30-60MB; 50k series working set ~150-300MB — headroom on 1C2G
- **Ingest**: 100k-300k samples/s sustained on one core (v2.0 engine); 50k series @15s = 3.3k samples/s, i.e. 1-2% of ingest headroom
- **Disk**: 50k series × 30d ≈ 0.1-0.4GB; 1M series ≈ 2-8GB/mo; 40GB SSD comfortably holds 50k series × 90d
- **Queries**: `rate()`/instant p50 < 20-50ms; 30-day range query (series-limited) 1-4s; burst VPS IO spikes slow first-touch queries
- **Retention**: a missing/wrong `-retentionPeriod` means unbounded growth (Pitfall 2); on 1.111+ use `-downsampling.period=1d` to halve the cost of 365-day retention

## 7. Five Pitfalls

1. **High-cardinality label explosion**: `pod_name` / `trace_id` / user IDs as labels = one permanent series per unique combination. 1M series on 1C2G starts around 10-30GB RAM and simply OOMs. Defense: label allowlists via `metric_relabel_configs` in vmagent, and the `vm_rows` alert above to catch drift early.
2. **No disk-cap backstop on retention**: `-retentionPeriod` is the only brake; get it wrong (or a version changes default behavior) and VM keeps writing until the VPS disk is full. The disk >80% alert (item 2) is what keeps you alive, plus the weekly restic safety net.
3. **Dual-write / dual-store during migration**: enabling remote_write without cutting Prometheus TSDB retention burns 2x disk and CPU for 7 days and invites querying the wrong data source. Order: dual-write → switch Grafana to 8428 → verify 24h → stop Prometheus. **Never skip the verification step.**
4. **Query OOM on burst VPS**: `legend {}` + a 30-day range over 50k series is the classic OOM trigger. VM 2.0 supports `-search.maxMemoryLimit` (older: `GOMEMLIMIT`) so a huge query **returns 500 instead of OOM-killing the whole box** — but still cap Grafana concurrency and legend cardinality so one bad panel can't take out the monitoring itself.
5. **Compaction IO spikes on burst disks**: vlogs flush + compaction is continuous small IO; on a $3-5 burst VPS the IOPS allotment drains and the remote_write queue builds up (watch `vmagent_remotewrite_rows_pending`) while queries slow. Fix: a fixed-IOPS SSD tier (Hetzner CX22+, Netcup VPS 3+), or downsample old data to cut compaction volume.

## 8. Boundaries: When to Go Cluster Edition or Stay Managed

- **>50M active series or multi-tenant isolation** → cluster edition (vminsert/vmselect/vmstorage + S3 cold tier), starting at a 4C16G box; the single-node path no longer applies.
- **Need 99.9%+ SLA / compliance audit / no backup-restore drills** → the managed edition is insurance you buy, not storage you buy.
- **Deep InfluxDB/Telegraf ecosystem coupling (Flux queries, alert DSL)** → VM's MQL covers only the common subset; heavy Flux users should budget real migration effort.
- Reverse boundary: a plain CPU VPS at 50k series is plenty — **no GPU, no 8-core box**; if you want query headroom, add RAM (6-8G) before adding cores.

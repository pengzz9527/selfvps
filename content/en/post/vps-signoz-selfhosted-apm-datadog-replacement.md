---
title: "Datadog Bills $15-46/Host Plus Data Fees? Self-Hosted SigNoz APM on a VPS at $0"
date: 2026-12-03
slug: vps-signoz-selfhosted-apm-datadog-replacement
tags: ["VPS", "SigNoz", "OpenTelemetry", "APM", "ClickHouse", "Self-hosting", "Cost Savings", "Observability", "DevOps"]
draft: false
image: /images/posts/vps-signoz-selfhosted-apm-datadog-replacement/featured.png
description: "SigNoz (OpenTelemetry + ClickHouse + Grafana in one all-in-one OSS APM) runs metrics + traces + logs on a single docker-compose container: 2C4G floor / 4C8G comfortable, $0-15/mo replacing Datadog / New Relic / Dynatrace / Grafana Cloud ($15-46/host + data-volume fees), saving $18000+/yr at the 50-host scale. Includes docker-compose + cgroup hardening, OTLP ingestion (4317/4318) + tail-based sampling, SigNoz alerts to Telegram, ClickHouse TTL for disk, and 5 pitfalls (AVX2-less CPUs need simdjson off, 4GB floor, never expose OTLP, un-sampled traces fill the disk, disable telemetry)."
---

# Datadog Bills $15-46/Host Plus Data Fees? Self-Hosted SigNoz APM on a VPS at $0

Observability (APM + traces + logs + alerting) is the line item that grows fastest on any "managed" bill. Datadog charges **per host *and* per data volume** (Infra Pro $15/host, APM $31-40/host, plus separate span/log ingestion fees): 50 microservices lands at **$1500-2300/mo**, and the bill scales linearly with trace and log volume. What you actually need is "a dashboard that shows metrics, follows a trace, greps logs, and pages you" — and SigNoz runs that whole thing as one all-in-one container, self-hosted.

**SigNoz** is the open-source observability platform from the SignalFx team (pre-Datadog-acquisition): everything ingests through **OpenTelemetry** (OTLP 4317/4318), storage is collapsed into **ClickHouse** (metrics + traces + logs in one columnar store), dashboards reuse **Grafana**, and the frontend queries with its own MQL. A single-node `docker-compose` brings it up: 2C4G is the floor, 4C8G is comfortable, $0 marginal cost. SDKs are unchanged — point any language's OTel exporter at your endpoint and you're done.

## 1. The cost math: do it before you touch anything

Scenario: a small team, 50 microservice/container hosts, needing APM + distributed tracing + structured logs + alerting, currently on Datadog or similar.

| Option | Monthly (50 hosts) | Notes |
|------|:---:|------|
| Datadog (Infra Pro + APM) | $1500-2300 | $15-31/host × 50 + APM $31-40/host; span/log ingestion billed separately |
| New Relic (APM + logs) | $1500-3000 | Per-agent + data-ingest; overage pricing above |
| Dynatrace | $2500+ | Higher per host, enterprise-oriented |
| Grafana Cloud (metrics + APM) | $0-150 | Free tier, then per-ingestion |
| Self-hosted Prometheus + Grafana (metrics only) | $0-10 | No unified APM / trace / log |
| **SigNoz @ 4C8G VPS** | **$0-15** | Full metrics + trace + log + alerting; $0 marginal; a new box is $8-15 |

Bottom line: at 50 hosts **$1500-2300/mo → $0-15/mo, saving $18000+/yr**; even a 10-service team goes **$46-460/mo → $0-15/mo**. The precondition: you accept "the dashboard is briefly down when the VPS dies" — data already lands in ClickHouse (local + restic/R2 off-site backup), and a dashboard is for *looking*, so its outage doesn't take the app down.

**Boundary stated up front**: SigNoz is a **single-node all-in-one** (the official Docker build is a one-box one-click install), not Datadog's multi-region SLA. For 99.99% / active-active / compliance residency, see section 9's hybrid mode.

## 2. What SigNoz Is: one container holding three jobs

The all-in-one container bundles a full stack:

| Component | Role | Notes |
|------|------|------|
| OpenTelemetry Collector | Ingest 4317 (gRPC) / 4318 (HTTP) | Standard OTLP; SDKs unchanged |
| ClickHouse | Metrics + traces + logs in one store | Columnar + high compression; 30-90 days is just tens of GB |
| ClickHouse Keeper | Coordination (replaces ZooKeeper) | No separate ZK |
| PostgreSQL | SigNoz metadata / config | Dashboards, alert rules, users |
| Grafana | Dashboards | Official + custom boards |
| SigNoz frontend | MQL queries + alerting | `select ... from metrics where ...` |

Key realization: SigNoz puts "metrics / traces / logs" into **one ClickHouse store** and correlates them across a single query language (MQL) — a log jumps to its trace, a trace jumps back to metrics. That's what makes it far less fiddly than running the "Prometheus + Jaeger + Loki trinity" separately: one fewer set of storage, one fewer set of alerts, one fewer set of dashboards to babysit. The tradeoff is a single storage point: disk budget and TTL all live in ClickHouse (section 6).

Throughput boundary: a single-node ClickHouse comfortably holds **100k-1M spans/min** and a few GB/day of logs. For multi-region DR or large-scale sharding you want SigNoz's managed cluster or multi-node — don't force it onto one box.

## 3. Deploy: docker-compose + cgroup + reverse proxy (Debian 12 / Ubuntu 22.04+)

**1. Bring up the all-in-one (one compose file)**

`/opt/signoz/docker-compose.yml`:

```yaml
services:
  signoz:
    image: ghcr.io/signozio/signoz-oss:latest   # official all-in-one
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"    # SigNoz UI, loopback only; Caddy fronts it
      - "127.0.0.1:4317:4317"    # OTLP gRPC
      - "127.0.0.1:4318:4318"    # OTLP HTTP
    volumes:
      - clickhouse_data:/var/lib/clickhouse
      - signoz_data:/var/lib/signoz
    environment:
      # Disable SigNoz's own anonymous telemetry (mandatory for self-hosted compliance)
      - SIGNOZ_TELEMETRY_ENABLED=false
      # AVX2-less CPUs MUST disable simdjson or ClickHouse crashes (see pitfall 2)
      # exact var name varies by release; follow the official install doc
    deploy:
      resources:
        limits:
          memory: 3G
          cpus: "3"
volumes:
  clickhouse_data:
  signoz_data:
```

```bash
cd /opt/signoz && docker compose up -d
# First boot takes 2-3 min (ClickHouse init). UI on 127.0.0.1:8080; run the signup wizard
```

**2. cgroup hard cap (protect your neighbors on a 4C8G box)**

Compose's `deploy.resources` already applies cgroup limits (3G / 3 cores). Add one more guard: when ClickHouse is eating memory, leave ~1G for the OS + nginx + monitoring scripts so the box survives.

**3. Caddy reverse proxy + TLS (UI and OTLP to the outside)**

```
# /etc/caddy/Caddyfile
signoz.yourdomain.com {
    # UI
    reverse_proxy 127.0.0.1:8080
}
otel.yourdomain.com {
    # OTLP ingestion (remote agents hit this; local agents just hit 127.0.0.1:4318)
    reverse_proxy 127.0.0.1:4318
}
```

**4. Smoke test: local agents hit loopback, keep public OTLP off**

Same-box apps point at `http://127.0.0.1:4318` (HTTP) or `http://127.0.0.1:4317` (gRPC); add an OTLP source in SigNoz and it auto-discovers. Remote hosts go through `otel.yourdomain.com` or a Tailscale private net (see [Tailscale zero-config remote access](/en/post/vps-tailscale-zero-config-remote-access/)).

## 4. Wire up OpenTelemetry (OTLP + tail sampling)

**Python (OTel SDK)**:

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
# Local loopback OTLP; for remote use https://otel.yourdomain.com:4317 + cert
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://127.0.0.1:4317", insecure=True))
)
trace.set_tracer_provider(provider)
```

Go / Java / any other OTel SDK is the same shape — only the endpoint changes. **Tail-based sampling is the critical piece**: full production traces will melt ClickHouse. Use the OTel Collector's `tail_sampling` processor at **1/10-1/100 sampling with 100% retention of errors/slow calls** — that alone cuts disk ~90%.

Logs take the same path (OTLP log export, or Fluent Bit → OTLP), landing in the same store; MQL then jumps from a log straight to its trace.

## 5. Alerting: SigNoz built-in alerts to Telegram

SigNoz alerting is MQL-based, then pushes to Slack / Telegram / generic webhook:

| Alert | MQL condition (illustrative) | Severity |
|------|------|------|
| p99 latency | `select p99(duration_ms) from metrics where service="api" > 800` | critical |
| Error rate | `select count where status="error" / count > 5%` | critical |
| Instances down | `count(distinct host)` -50% vs. prior | warning |
| Disk | ClickHouse data disk > 80% | critical (TTL-fill precursor) |

Telegram goes through SigNoz's notification channel (Bot API `sendMessage`), or route via this site's [Gotify](/en/post/vps-gotify-selfhosted-realtime-alerts/) / [Healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/). The dashboard's own availability can be probed by [Uptime Kuma](/en/post/uptime-kuma-monitoring-status-page/) against `signoz.yourdomain.com:8080` — if SigNoz dies, Kuma knows first.

## 6. Data landing & disk budget (ClickHouse owns it)

- **TTL + partitioning**: on the ClickHouse metrics/logs/traces tables, `PARTITION BY toYYYYMMDD(ts)` + `TTL ... TO DISK / TO NONE` (30-90 days). A few GB/day of logs compresses to ~10-30GB over 30 days — a 100GB disk is plenty.
- **Off-site backup**: restic nightly-backs up the ClickHouse data dir + SigNoz PG to Cloudflare R2 ($0 egress); see [restic automated S3 backup](/en/post/vps-restic-automated-backup-s3/) and [R2 zero-egress](/en/post/cloudflare-r2-zero-egress/). Restore = pull from R2 → unpack → restart the container; ClickHouse rebuilds its partitions.

## 7. Expected numbers (4C8G VPS)

| Metric | Value |
|------|------|
| Idle memory | ~2-4GB (ClickHouse-dominant) |
| Ingest | 100k-1M spans/min; a few GB/day of logs |
| Query | Seconds for typical boards (columnar) |
| Retention | 30-90 days, a 100GB disk has headroom |
| Cost per host | VPS $8-15 → $0.16-0.30/host spread over 50 (vs Datadog $15-46) |

## 8. Five pitfalls

1. **4GB is a hard floor; 2C2G won't run it** — the container OOM-loops. 2C4G is the floor (and you still disable simdjson + compress retention), 4C8G is comfortable. Don't shove SigNoz onto the 1C1G box you run Valkey/Nginx on.
2. **AVX2-less CPU → ClickHouse simdjson crash** — on older Xeon E5 / older Xeons without AVX2, ClickHouse fails to start or crashes. Disable simdjson per the official install doc (compose env); this is a community-wide recurring gotcha.
3. **OTLP 4317/4318 exposed to the public internet** — the OTLP port has no strong auth of its own (auth lives in the SigNoz layer); a public OTLP port is a "anyone can pump data into your ClickHouse" DoS hole. Loopback only / Tailscale / Caddy + Basic Auth; local agents hit loopback.
4. **Un-sampled full traces fill the disk** — turn on tail sampling (errors/slow calls 100% + the rest 1/10-1/100) or ClickHouse grows tens of GB/day; the disk alert is the first one to wire up.
5. **Forgetting to disable telemetry** — SigNoz sends anonymous usage data by default; set `SIGNOZ_TELEMETRY_ENABLED=false` for self-hosted compliance, and don't pipe sensitive log fields into the default dashboards.

## 9. Boundaries: when to stay managed

- **99.99% SLA / multi-region active-active / compliance data residency** needed: use managed (Datadog / New Relic / your cloud's own APM); a self-hosted single node can't carry an SLA.
- **Data volume exceeds one VPS's disk (tens of TB) / > hundreds of services**: go to SigNoz managed cluster or multi-node sharding; don't force a single box.
- **Hybrid mode (recommended)**: SigNoz self-hosted at $0 for the full picture, with only the critical SLO paths double-written to a managed APM as a lifeline — the managed bill drops to ~1/10 while dashboards and traces stay in your hands.

---

*Written against the SigNoz all-in-one (Docker build) + OpenTelemetry + ClickHouse and each observability vendor's public 2026-12 pricing (Datadog $15-46/host plus data fees; approximate, check vendor sites).*

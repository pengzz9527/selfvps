---
title: "Managed Queues Cost $15-200/mo? NATS JetStream as a Single Binary on a 1C1G VPS for $0-4/mo"
date: 2026-12-01
tags: ["VPS", "NATS", "JetStream", "Message Queue", "Self-hosting", "Cost Savings", "DevOps"]
draft: false
image: /images/posts/vps-nats-jetstream-selfhosted-message-queue/featured-en.png
description: "NATS (single Go binary, ~20-40MB idle) + JetStream persistence replaces managed RabbitMQ ($15-110/mo), AWS MQ ($250-400/mo) and managed Kafka ($15-200/mo) for $0-4/mo on a 1C1G VPS: durable streams, queue-group consumers, ACK redelivery, built-in KV. 30-minute deploy, cgroup hard cap, 3 alerts, 50k-150k msg/s on one core, saving $180-1200/yr. Plus 5 hard-won pitfalls (unbounded streams filling disks, workqueue data loss, redelivery storms, fsync jitter on non-SSD, SPOF + exposed monitor port) and the Kafka boundary."
---

# Managed Queues Cost $15-200/mo? NATS JetStream as a Single Binary on a 1C1G VPS for $0-4/mo

One of the most common "bleeding on SaaS" scenarios in self-hosting: task queues, event notifications, webhook retries. Managed RabbitMQ starts at $15-30/mo for the smallest tier, AWS MQ bills $250-400/mo per instance-hour, managed Kafka (Confluent/Aiven) runs $15-200/mo. Yet for 90% of personal and small-team workloads the load is trivial — a few hundred thousand messages a day, peaks under 500 msg/s — nowhere near enough to justify the minimum tier of a managed instance.

**NATS** (nats.io, Apache-2.0, maintained by Synadia) is a single Go binary: a high-throughput pub/sub core, with **JetStream** bolting on durable streams, consumer groups, ACK redelivery, dead letters, and a KV store in the same process. It idles at ~20-40MB of RAM and easily sustains 50k-150k msg/s with persistence on a single 1C1G VPS core. Zero marginal cost.

**State the boundary first**: NATS is not a Kafka replacement. There is no offset addressing, no "any consumer group replays from any position" semantic (replay = create a fresh durable consumer from `$`, bounded by retention); for multi-reader, long-retention immutable logs and TB-scale throughput, managed Kafka is still the right tool. NATS's home turf: **task queues, event fan-out, webhook/notification pipelines, job pipelines, and lightweight KV (config/feature flags)** — plus the fact that it's one ~30MB binary deployed in five minutes.

## 1. The cost math: do it before you touch anything

Scenario: background task queue for a self-hosted site (email rendering, thumbnails, webhook retries, AI batch jobs), 100-500k messages/day, peak <500 msg/s, needs persistence (survive reboots) + retries + consumer groups.

| Option | Monthly | Notes |
|------|:---:|------|
| DigitalOcean Managed RabbitMQ (1GB entry) | $15-30 | smallest tier |
| CloudAMQP (m2.small, single node) | $55-110 | per node |
| AWS MQ (RabbitMQ engine, single AZ) | $250-400 | instance-hourly, multi-AZ premium |
| Aiven for Apache Kafka (10GB tier) | $15-30 | 100MB/s cap, scales up with usage |
| Confluent Cloud (smallest multi-node) | $50-200+ | throughput/storage/partition based |
| **NATS JetStream @ existing 1C1G VPS** | **$0-4** | you're already paying for the box |

**$180-1200/yr saved on a basic task queue**; $3000+/yr if you were on AWS MQ/Confluent. And the win isn't just price: `nats-server` is a **single binary, zero dependencies, no daemon control plane** — no Erlang nodes (RabbitMQ's ops burden), no ZooKeeper/KRaft cluster (Kafka's ops burden). Backup is one directory in restic.

## 2. How it works: JetStream's three primitives + three retention modes

Core NATS (non-JetStream) is fire-and-forget pub/sub: no persistence, insane throughput, messages die on restart. JetStream adds:

| Primitive | Role |
|------|------|
| **Stream** | a persisted set of subjects (`subjects: tasks.>`) with storage (memory/file), retention, and `max_bytes`/`max_age` caps |
| **Consumer** | a read-side attached to a stream: `push` (server delivers, must subscribe) or `pull` (client fetches — the right fit for task queues); durable name + queue group = multiple workers sharing the work |
| **KV Store** | a key-value bucket on JetStream: `nats kv` reads/writes it directly — feature flags, latest state, config snapshots |

Three **retention** modes — pick wrong and it's pointless:

| Mode | Behavior | Use when |
|------|------|------|
| `limits` | stored until max_bytes/max_age/max_msgs | task queues (default), audit logs |
| `workqueue` | deleted when **any** consumer ACKs | pure work distribution (saves disk), **never multi-reader** |
| `interest` | deleted by subscriber lifetime | event broadcast (every subscriber has seen it) |

The standard task-queue posture: `retention=limits` + `max_bytes` + queue-group consumer + `max_delivery` + a dead-letter subject. ACK semantics are **at-least-once** — consumers must be idempotent (dedupe by message ID or upsert before processing).

## 3. Architecture: one VPS, one message topology

```
 [Web app] [Cron/batch] [AI jobs]
      │          │            │
      ▼          ▼            ▼
 ┌─────────────────────────────────────────┐
 │  nats-server (127.0.0.1:4222) ~40MB     │
 │  JetStream @ /var/lib/nats/jetstream    │
 │  ├ stream "tasks"   tasks.>  limits 2GB │
 │  ├ stream "events"  events.> workqueue  │
 │  └ KV "config"      feature flags        │
 └──────────────┬──────────────────────────┘
                │ queue-group pull (4 workers)
                ▼
 [worker ×4]  (systemd services / long-running processes)
                │
                ▼
 /healthz /jsz → Prometheus text file → 3 alerts
 remote access via Tailscale (4222 never public)
```

Points:

- **4222 (client) and 8222 (monitoring) listen on loopback only**; remote debugging/publishing goes through Tailscale (see [Tailscale zero-config remote access](/post/vps-tailscale-zero-config-remote-access/)). Port 8222 leaks full config, connection topology, and memory profiles — it never goes public;
- producers/consumers are **your own processes** (official client SDKs for Go/Python/Node/Rust); NATS is just the middleman;
- a single node has no Raft HA (a JetStream cluster needs ≥3 nodes; 3 × 1C1G VPS destroys the cost advantage) — `Restart=on-failure` + monitoring + directory-level backups are the backstop (pitfall 5).

## 4. Deploy: 30 minutes, hands down (Debian/Ubuntu)

### 1. Install

```bash
curl -sS https://nats.io/install.sh | bash
nats-server --version   # 2.10+ (2.11 stable)
# the same script installs the nats CLI
```

### 2. Config: `/etc/nats/nats.conf`

```hcl
server_name: vps-nats
listen: 127.0.0.1:4222          # loopback only
http_listen: 127.0.0.1:8222     # monitoring, loopback only
log: /var/log/nats/nats.log
pidfile: /var/run/nats.pid

jetstream {
    store_dir: /var/lib/nats/jetstream
    max_file: 10GB              # server-level disk hard cap (unbounded-stream insurance, pitfall 1)
}

authorization {
    users = [
      { user: "prod",  password: "strong-password" }
      { user: "admin", password: "even-stronger-password", permissions: { publish: ["$>"] } }
    ]
}
```

### 3. systemd + cgroup hardening

```ini
# /etc/systemd/system/nats.service
[Unit]
Description=NATS Server (JetStream)
After=network-online.target
Wants=network-online.target

[Service]
ExecStart=/usr/local/bin/nats-server -c /etc/nats/nats.conf
Restart=on-failure
RestartSec=2
User=nats
StateDirectory=nats

[Install]
WantedBy=multi-user.target
```

```ini
# /etc/systemd/system/nats.service.d/override.conf (1C1G hard cap)
[Service]
MemoryMax=512M
MemoryHigh=384M
CPUQuota=100%
```

```bash
systemctl daemon-reload && systemctl enable --now nats
curl -s 127.0.0.1:8222/healthz    # {"status":"ok"}
```

JetStream file storage is read-mostly and CPU-trivial, but redelivery storms or publish bursts can saturate the single core; the 512M cap means an OOM hits NATS, not nginx (same cgroup discipline as the [Valkey post](/post/vps-valkey-selfhosted-redis-replacement/)).

### 4. Create the stream and consumer

```bash
# Task queue: durable + queue group + retries + dead letter
nats stream add tasks \
  --description "durable task queue" \
  --subjects "tasks.>" \
  --retention limits \
  --file-storage \
  --max-bytes 2GB \
  --max-age 72h \
  --discard new

nats consumer add tasks workers \
  --deliver-all \
  --queue-group workers \
  --max-deliver 5 \
  --ack-wait 2m \
  --max-ack-pending 200

# Event broadcast: workqueue saves disk (each event consumed once, then deleted)
nats stream add events --subjects "events.>" --retention workqueue --file-storage --max-bytes 512MB

# Lightweight KV: feature flags / latest state (replaces running a Redis for just this)
nats kv add config feature-flags '{"dark_mode":true}'
```

### 5. Verify

```bash
nats pub tasks.invoice '{"id":123}'
nats sub "tasks.>"           # auto-binds to the JetStream consumer
nats stream info tasks       # message is persisted
nats consumer info tasks workers   # NUM_PENDING / NUM_ACK_PENDING
```

Run 4 worker processes subscribing to the same subject (with the `workers` queue group) — NATS shards the work automatically. Horizontal scaling is "start another process," no config changes.

## 5. Monitoring and alerting

The JSON API on 8222 is a ready-made metrics source: `/varz` (memory/connections), `/healthz`, `/jsz` (`file_used`/`memory_used`/stream count). Write it to a Prometheus text file every 5 minutes:

```bash
#!/usr/bin/env bash
# /usr/local/bin/nats-metrics.sh
OUT=/var/lib/prometheus/node_exporter_textfile/nats.prom
V=$(curl -s 127.0.0.1:8222/varz)
JS=$(curl -s 127.0.0.1:8222/jsz)
PENDING=$(nats stream info tasks --json | jq '[.consumers[].num_pending] | add // 0')
cat > "$OUT" <<EOF
nats_server_mem_bytes $(echo "$V" | jq -r .mem)
nats_server_connections $(echo "$V" | jq -r .connections)
nats_js_file_used_bytes $(echo "$JS" | jq -r .file_used)
nats_js_streams $(echo "$JS" | jq -r .streams)
nats_stream_tasks_pending $PENDING
EOF
```

A systemd timer every 5 minutes; three alerts:

| Alert | Condition | Severity |
|------|------|------|
| JS disk usage | `nats_js_file_used_bytes > 80% × max_file` (or root FS >80%) | critical (unbounded streams fill disks silently, pitfall 1) |
| Consumer backlog | `nats_stream_tasks_pending > 1000` for 10 minutes | warning (all workers dead or slow; check `NUM_ACK_PENDING` against the 200 cap) |
| Service down | `/healthz` != ok, or Kuma TCP probe to `127.0.0.1:4222` fails 2 cycles in a row | critical |

Add a Kuma TCP probe (from a Tailscale node) so a NATS SPOF goes down and pages within 30 seconds.

## 6. Expected numbers (1C1G VPS, SSD)

| Metric | Value |
|------|------|
| Idle memory | ~10-20MB without JetStream; ~40-80MB with file store (well inside the 512M cap) |
| Core pub/sub (non-persistent, 1KB msgs, one core) | ~300-500k msg/s |
| JetStream persistent publish (SSD) | ~50-150k msg/s, p99 1-3ms (file_sync off by default, page cache) |
| Queue-group consumption | 4 workers × 50k msg/s, zero backlog |
| KV reads | p99 <1ms (local memory) |
| Restart recovery | 2GB stream dir loads in <5s (file store mmaps) |
| Backup | `/var/lib/nats/jetstream` via restic → R2, 2GB full in ~30s |

These are **order-of-magnitude expectations** — run `nats pub --benchmark` with your own payload before sizing.

## 7. Five pitfalls

1. **Unbounded stream + burstable VPS disk = silent disk fill**: a stream on `subjects: [">"]` with no `max_bytes`/`max_age` turns a traffic spike into a full root partition — and what gets killed is nginx, not NATS. Discipline: **every stream gets a cap**, server-level `max_file` as the backstop, alert #1 watching it.
2. **workqueue misuse = data loss**: with `retention=workqueue`, a message is deleted when **any** consumer ACKs it — use it for multi-reader fan-out and late subscribers starve. Fan-out uses `limits`; pure work-distribution uses `workqueue`. And when a task queue on `limits` threatens to bloat, set `max_age` so zombie tasks expire naturally.
3. **Redelivery storms + poison messages**: a failing consumer redelivers forever, `max_ack_pending` fills, and the whole stream stalls. Countermeasures: `max_delivery=5` (beyond that, to a dead-letter subject for humans), **idempotent** consumers (upsert by message ID), alert #2 watching `num_pending`.
4. **fsync jitter on non-SSD storage**: JetStream file storage does not fsync on every commit (page cache + periodic flush). On an HDD-class VPS, or after burst credits run out, page-cache writeback shows up as publish p99 spikes; and power-loss semantics mean unflushed messages **are lost** (that's the other half of at-least-once — producers must accept it). Countermeasures: SSD VPS; `--memory-storage` for hot small streams; enable `file_sync` only if you measured the throughput cost first.
5. **SPOF + exposed monitor port**: a single node has no HA; `Restart=on-failure` is minute-level self-heal, and real data loss recovery = restic of `/var/lib/nats/jetstream` → R2 ([tar backup pipeline](/post/vps-tar-backup-pipeline-r2/) pattern) + redeploy + replay from `$`. **Port 8222 never goes public**: its varz/jsz output is full topology + config + memory profile, i.e. your VPS's entire bottom line, handed to public scrapers.

## 8. Managed mode and migration path (use this if you're nervous)

- **Synadia NATS Cloud (managed)**: run SLA-critical paths on managed NATS first (~$10-50/mo start), migrate the non-critical task queue to self-hosted to prove it out, then cut everything over and keep the managed instance at the smallest tier as a cold backup;
- **RabbitMQ → NATS**: semantics line up closely (queues + ACKs + dead letters), dual-publish for 1-2 weeks (producers send to both clusters, consumers read NATS only), diff the consumption logs, cut over and decommission the managed RabbitMQ — zero downtime throughout;
- **Kafka → NATS: know the boundary**. Offset replay, independent per-consumer-group cursors, and TB-scale immutable logs have no equivalent in NATS. Hybrid: **high-throughput logging/audit stays on managed Kafka; low-throughput task queues, event fan-out, and KV move to NATS** — split by read-amplification × retention, and let each system do its job.

---

**Bottom line**: 90% of a managed queue bill is the "minimum tier" tax. NATS JetStream is the $0 alternative: one binary, ~40MB idle, task queues + event fan-out + KV in a single process, deployed in 30 minutes. Three standing rules: **cap every stream** (`max_bytes`/`max_age` + server-level `max_file`), **4222/8222 loopback-only, Tailscale for remote**, and **pick retention by semantic** (fan-out `limits`, work distribution `workqueue`, durable `limits`). Do those three and the basic message-queue bill disappears; if you genuinely need Kafka-scale logging, keep Kafka for that — and let each system do its job.

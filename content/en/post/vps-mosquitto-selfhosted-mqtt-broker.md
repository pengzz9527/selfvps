---
title: "AWS IoT Bills Per Device, HiveMQ Cloud Is $50-250/mo? Self-Hosted Mosquitto MQTT Broker on a 1C1G VPS in 30 Minutes"
date: 2026-12-02
slug: vps-mosquitto-selfhosted-mqtt-broker
tags: ["VPS", "Mosquitto", "MQTT", "IoT", "Self-hosting", "Cost Savings", "DevOps"]
draft: false
image: /images/posts/vps-mosquitto-selfhosted-mqtt-broker/featured.png
description: "Mosquitto is a C single-process MQTT broker (~5-30MB RAM). A 1C1G VPS holds 10-30k connections (QoS0/1, KB-sized payloads) at $0 marginal cost, replacing AWS IoT Core / Azure IoT Hub / HiveMQ Cloud ($50-250/mo) and saving $480-3000/yr at the hundred-device scale. Includes 2.x no-anonymous listener config, TLS + ACLs + password DB, LWT device-online alerts, built-in Prometheus metrics, NATS JetStream bridging, two-node HA, and 5 pitfalls."
---

# AWS IoT Bills Per Device, HiveMQ Cloud Is $50-250/mo? Self-Hosted Mosquitto MQTT Broker on a 1C1G VPS in 30 Minutes

Device telemetry, sensor streams, edge gateways, internal event buses — MQTT is the standard answer for high-connection, low-bandwidth workloads. But managed brokers bill badly: **AWS IoT Core charges per device connection *and* per message** ($0.0125-0.025/GB + message fees), **Azure IoT Hub is tier-subscription** (from $40/mo), **HiveMQ Cloud / EMQX Cloud start at $50-250/mo**. More devices = linearly higher bill, for what is essentially "a port that PUBLISHes and SUBSCRIBEs."

**Mosquitto** is the Eclipse Foundation's C single-process broker: one ~2MB binary, **~5-30MB RAM** at the hundred-device scale, and a 1C1G VPS comfortably holds **10-30k connections** (QoS0/1, KB-sized payloads) at $0 marginal cost. Protocols, client SDKs, and the whole ecosystem (paho, mqtt.js, Node-MQTT, Eclipse Paho Android, ...) stay unchanged — you just point your device endpoints at your domain.

## 1. The cost math: do it before you touch anything

Scenario: an existing 1C1G VPS ($3-5/mo, hosting other services) + a few hundred IoT/edge devices publishing ~1-10 msgs/min/device at QoS1.

| Option | Monthly | Notes |
|------|:---:|------|
| AWS IoT Core | $10-80+ | Per-device connection fees + data at $0.0125-0.025/GB + message fees; egress billed separately |
| Azure IoT Hub (B1-B2) | $40-120 | Tiered by message count / device count; overage pricing above |
| HiveMQ Cloud | $50-250 | Managed cluster, per node |
| EMQX Cloud | $40-200+ | Same, tier-based |
| **Mosquitto @ existing 1C1G VPS** | **$0-5** | $0 VPS marginal cost; bandwidth pay-as-you-go or a 1TB block |

Bottom line: at the hundred-device scale **$40-120/mo → $0-5/mo, saving $480-1380/yr**; the gap widens further at thousands of devices (managed pricing scales per device; self-hosted connections are just a few KB of RAM each). The precondition: you accept "the VPS dies → devices briefly disconnect" — device-side reconnect + QoS must exist (and section 4's LWT turns that disconnect into an alert, as a bonus).

## 2. What Mosquitto Is: the architecture is what makes it light

| Component | Role | Notes |
|------|------|------|
| `mosquitto` (C single process) | MQTT 3.1.1 + 5.0 broker, default 1883 | 2.x: single-threaded hot path + thread pool; 10-30k connections on 1 core is fine |
| Memory | Sessions, subscription table, retained messages | ~50-200B/connection; 10k connections ≈ 10-20MB |
| Disk (optional) | Offline QoS1/2 queues + retained messages (`persistence=true`) | Redelivery after restart to clients that were offline |
| TLS / ACLs / password DB | Transport encryption, per-topic authorization, `mosquitto_passwd` file | 2.x **disallows anonymous by default** (much safer than 1.x) |

Key realization: Mosquitto is a **single-node broker with no built-in replication** (unlike EMQX/HiveMQ cluster editions). For the "hundred devices + internal event bus" case it's completely sufficient; HA is solved in section 6 (dual-node cross-bridge + loop protection), or offload event persistence to NATS JetStream (this site has a [NATS self-hosting post](/en/post/vps-nats-jetstream-selfhosted-message-queue/); Mosquitto handles edge ingress, JetStream handles durability — each does its own job).

Throughput boundary: single core ≈ 50-100k msg/s (QoS0 small payloads). For 1M+ msgs/s or native clustering, use EMQX/NATS — don't force Mosquitto.

## 3. 30-minute deploy (Debian 12, 1C1G VPS)

**1. Install (apt or source, pinned version)**

```bash
apt-get update && apt-get install -y mosquitto    # Debian 12 ships 2.0.x
# For 2.1+ (built-in Prometheus metrics) build from source or use a newer repo
mosquitto -v
```

**2. Accounts + ACLs (`/etc/mosquitto/conf.d/broker.conf`)**

```conf
# Global: anonymous is already off by default in 2.x, state it explicitly
allow_anonymous false
max_inflight_messages 20          # per-client unacked QoS1 cap (queue-bloat guard)
max_queued_messages 1000          # offline-queue cap (disk-fill guard)
persistence true
persistence_location /var/lib/mosquitto/
log_dest stdout
log_dest file /var/log/mosquitto/mosquitto.log

# Main listener: TLS 8883 (devices connect here)
listener 8883 0.0.0.0
protocol mqtt
certfile /etc/ssl/mosquitto/server.crt
keyfile  /etc/ssl/mosquitto/server.key
tls_version tlsv1.2
password_file /etc/mosquitto/passwd.txt

# WebSocket 9001: browser clients (mqtt.js), also TLS + auth
listener 9001 127.0.0.1
protocol websockets
# 9001 binds loopback only; Caddy/Nginx terminates TLS in front
```

```bash
# Build the password DB: broker_admin (admin/bridge), iot-device (device default)
mosquitto_passwd -c /etc/mosquitto/passwd.txt iot-device
mosquitto_passwd /etc/mosquitto/passwd.txt broker_admin
```

ACLs (`/etc/mosquitto/acl.conf`, add `acl_file /etc/mosquitto/acl.conf` alongside `password_file`) — a device only touches its own namespace:

```
# Device iot-device: read/write only its namespace
user iot-device
topic readwrite devices/iot-device/#

# Admin: read everything
user broker_admin
topic read #
```

**3. systemd + cgroup caps + hardening**

Debian ships a `mosquitto.service`; add a drop-in:

```ini
# /etc/systemd/system/mosquitto.service.d/limits.conf
[Service]
MemoryMax=192M
CPUQuota=80%
```

`systemctl daemon-reload && systemctl restart mosquitto`; `ss -tlnp | grep -E '8883|9001'` should show 0.0.0.0:8883 and 127.0.0.1:9001. Firewall: open 8883 (TCP) only; **never expose the plaintext 1883**.

**4. Smoke test**

```bash
# Terminal A subscribes, terminal B publishes (paho or mosquitto_pub/sub)
mosquitto_sub -h 127.0.0.1 -p 8883 -u iot-device -P *** --cafile /etc/ssl/mosquitto/ca.crt -t 'devices/iot-device/#' -v
mosquitto_pub -h 127.0.0.1 -p 8883 -u iot-device -P *** --cafile /etc/ssl/mosquitto/ca.crt -t 'devices/iot-device/temperature' -m '23.5' -q 1
```

Device side: change the broker URL to `mqtts://broker.yourdomain.com:8883` (or `wss://` via 9001) + CA + credentials. Every SDK works unchanged.

## 4. Device liveness: LWT turns "offline" into an alert

MQTT's Last Will and Testament is a built-in device heartbeat: at connect, a device declares its LWT topic + payload, and the broker publishes it on **abnormal disconnect** — the broker is the most reliable "online detector" there is (TCP half-open states are invisible to the device, LWT catches them).

```python
# Device side (paho)
client.will_set("devices/iot-device/status", json.dumps({"state":"offline","ts":time.time()}), qos=1, retain=True)
# In on_connect: publish {"state":"online"}
```

Broker-side: subscribe `devices/+/status` (retained, so new subscribers immediately get the last state) and forward to this site's [Healthchecks](/en/post/vps-healthchecks-selfhosted-cron-monitoring/) heartbeat or Kuma push:

```bash
mosquitto_sub -t 'devices/+/status' -v | while read topic payload; do
  case "$payload" in
    *offline*) curl -fsS -X POST "https://hc.yourdomain.com/ping/dev-$(echo $topic | cut -d/ -f2)" ;;
    *online*)  curl -fsS "https://hc.yourdomain.com/pong/dev-$(echo $topic | cut -d/ -f2)" ;;
  esac
done
```

Result: one device missing its heartbeat >2min → Healthchecks pings Telegram; *all* devices go offline at once (VPS network failure) → simultaneous alerts make it instantly clear whether it's "one device died" vs "the broker died."

## 5. Monitoring & alerts (built-in Prometheus in Mosquitto 2.1+)

2.1+ ships metrics — no exporter needed:

```conf
metrics true
metrics_port 9000        # loopback-only; scraped by local Prometheus
```

`curl 127.0.0.1:9000/metrics` yields `mosquitto_clients_connected`, `mosquitto_msgs_received`, `mosquitto_msgs_stored`, `mosquitto_topic_count`, etc. Alert rules:

| Metric | Alert | Severity |
|------|------|------|
| `mosquitto_clients_connected` -50% over 15min | fleet-wide device drop | critical |
| `mosquitto_msgs_stored` (offline queue) > 100k | queue backlog; redelivery storm incoming | warning |
| Disk usage on /var/lib | > 80% | critical (persistence full = broker stops) |
| `/metrics` scrape failure | broker down | critical (Kuma TCP 8883 as fallback) |

## 6. HA & event persistence (the single-node boundary, and its fixes)

1. **Dual-node cross-bridge** (zero-change option): run Mosquitto on two VPSes, each with a `bridge` to the other (`remote_hostname` + dedicated bridge account, **topic filtering + loop protection**: the bridge only forwards topics it didn't itself publish, with `cleansession false`). Either node dies and devices reconnect to the survivor in seconds.
2. **Mosquitto → NATS JetStream** (recommended; dedicated post on this site): the broker handles edge ingress (TLS/ACLs/LWT); events land in a durable JetStream stream via Mosquitto 2.x's `outgoing` bridge or a standalone bridge service — **the MQTT side stays stateless, JetStream owns replay/retention**, and disk budget and retention policy are managed in one place.
3. **Accept the SPOF, redesign on the device side**: all devices QoS1 + `clean_session=false` + local cache (write to device flash when the broker is down, redeliver on recovery) — a 10-minute broker outage costs the business nothing. The most pragmatic option for small teams.

## 7. Five pitfalls

1. **Copying a 1.x tutorial that sets `allow_anonymous true` + plaintext 1883 on the public internet.** An anonymous public MQTT port = anyone can inject fake data into your `$SYS`/business topics. 2.x disables anonymous by default, but upgraders often flip it back. Iron rule: 8883 TLS + accounts + per-namespace ACLs; 1883 stays inside the firewall.
2. **Offline queues fill the disk.** One zombie device (connected, never consuming QoS1) + unlimited `max_queued_messages` = `/var/lib` grows until the broker refuses to start. The two caps in the config above are your lifeline; add the disk alert.
3. **Retained-message leaks.** `retain=true` payloads live in memory/disk per topic key until overwritten or cleared. Using retain with "a dynamic key per request" grows unbounded — reserve retained for last-value topics, and schedule a cleanup (`mosquitto_pub -t 'x' -m '' -r` clears a topic).
4. **Bridge loops.** In dual-node cross-bridging, each bridge re-forwards what it just received and traffic oscillates. Fix: bridge clients subscribe only to business topics (never their own publishes), `cleansession false`, and a dedicated bridge account with ACL-restricted topics.
5. **MQTT 3.1.1/5.0 client mix-up.** Old devices speak 3.1.1 only, new SDKs default to 5.0: set `protocol_versions 3,5` (or 3,4,5) explicitly, otherwise some connections get "connection refused" with almost no log detail. Before upgrading, validate with `mosquitto_sub -v 5` and a modern client.

## 8. Boundaries: when to stay managed

- **Native cluster / 1M connections / multi-region DR required**: EMQX cluster or HiveMQ Cloud — Mosquitto has no built-in replication; the dual-bridge is "best effort," not HA-with-guarantees.
- **Device firmware is completely out of your control** (devices locked to a vendor's IoT platform API): self-hosting means changing the device/gateway endpoint; pure-SaaS-locked devices can't switch.
- **Compliance** (device data must live in a specific cloud/region): use that cloud's managed broker; buy compliance with the bill.
- **Hybrid mode** (recommended): devices default to Mosquitto ($0), with a low-QoS shadow stream written to the managed cloud as a lifeline — cuts the cloud bill to ~1/10.

---

*Written against Mosquitto 2.1.x / MQTT 3.1.1+5.0 and each cloud vendor's public 2026-12 pricing (approximate, check vendor sites).*

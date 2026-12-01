---
title: "消息队列托管 $15-200/月？NATS JetStream 单二进制上 1C1G VPS，$0-4/月"
date: 2026-12-01
tags: ["VPS", "NATS", "JetStream", "消息队列", "自托管", "云省钱", "运维"]
draft: false
image: /images/posts/vps-nats-jetstream-selfhosted-message-queue/featured.png
description: "NATS 单二进制（空闲 ~20-40MB）+ JetStream 持久化，1C1G VPS $0-4/月替代托管 RabbitMQ（$15-110/月）、AWS MQ（$250-400/月）与托管 Kafka（$15-200/月）：持久 stream + 队列组消费 + ACK 重投 + 内置 KV。30 分钟部署 + cgroup 硬顶 + 3 条告警，单核 5-15 万 msg/s，年省 $180-1200。含 5 个坑（无界流刷爆磁盘、workqueue 误用丢数据、重投风暴、非 SSD fsync 抖动、单点 + 监控口裸奔）与 Kafka 边界。"
---

# 消息队列托管 $15-200/月？NATS JetStream 单二进制上 1C1G VPS，$0-4/月

自托管站点最常见的"被 SaaS 割草"场景之一：任务队列、事件通知、Webhook 重试——托管 RabbitMQ 最小档 $15-30/月起，AWS MQ 按实例小时 $250-400/月，托管 Kafka（Confluent/Aiven）$15-200/月。而 90% 的个人/小团队场景，负载其实非常轻：一天几十万条消息、峰值几百 msg/s，根本喂不饱一个托管实例的最小档。

**NATS**（nats.io，Apache-2.0，Synadia 维护）是一个单 Go 二进制：核心是超高吞吐 pub/sub，**JetStream** 模块把持久化流、消费者组、ACK 重投、死信、KV 全部塞进同一个进程。空闲 ~20-40MB 内存，1C1G VPS 单核轻松 5-15 万 msg/s（带持久化），$0 增量成本。

**先说边界**：NATS 不是 Kafka 的平替。它没有 offset 寻址、没有"任意消费者组从任意位置重放"的语义（重放 = 新建 durable consumer 从 `$` 开始，受 retention 限制）；多读取者长保留的不可变日志、TB 级吞吐，托管 Kafka 仍然是对的。NATS 的主场是：**任务队列、事件扇出、Webhook/通知管道、作业流水线、轻量 KV（配置/feature flag）**——以及"一个 30MB 的二进制 + 5 分钟部署"这个事实本身。

## 一、成本账：先算清楚再动手

场景：自托管站点的后台任务队列（邮件渲染、缩略图、Webhook 重试、AI 批处理），日均 10-50 万条消息，峰值 <500 msg/s，需要持久化（重启不丢）+ 重试 + 消费者组。

| 方案 | 月成本 | 备注 |
|------|:---:|------|
| DigitalOcean Managed RabbitMQ（1GB 起） | $15-30 | 最小档 |
| CloudAMQP（m2.small 单节点） | $55-110 | 按节点计价 |
| AWS MQ（RabbitMQ 引擎，单 AZ） | $250-400 | 按实例小时，含多 AZ 溢价 |
| Aiven for Apache Kafka（10GB 档） | $15-30 | 吞吐上限 100MB/s，够用但按量涨 |
| Confluent Cloud（最小多节点） | $50-200+ | 按吞吐/存储/分区计费 |
| **NATS JetStream @ 现有 1C1G VPS** | **$0-4** | VPS 本来就在付钱 |

**基础任务队列年省 $180-1200**；如果原来用 AWS MQ/Confluent，年省可到 $3000+。而且 NATS 的价值不止省钱：`nats-server` 是**单二进制、无依赖、无 daemon 状态面**——没有 Erlang 节点（RabbitMQ 的运维负担）、没有 ZooKeeper/KRaft 集群（Kafka 的运维负担），备份就是 `restic` 一个目录的事。

## 二、原理：JetStream 三件套 + 三种 retention

NATS 核心（非 JetStream）是 fire-and-forget pub/sub，消息不落地，吞吐极高但重启即丢。JetStream 加的是：

| 组件 | 作用 |
|------|------|
| **Stream** | 持久化的主题集合（`subjects: tasks.>`），有 storage（memory/file）、retention、max_bytes/max_age 上限 |
| **Consumer** | 挂在 Stream 上的消费端：`push`（服务端推，需订阅）或 `pull`（客户端拉，最适合任务队列）；durable 名字 + 队列组实现多消费者分摊 |
| **KV Store** | 基于 JetStream 的 key-value 桶：`nats kv` 直接操作，适合存 feature flag、最新状态、配置快照 |

三种 **retention** 策略，选错就白搭：

| 策略 | 行为 | 适用 |
|------|------|------|
| `limits` | 存到 max_bytes/max_age/max_msgs 上限 | 任务队列（默认）、审计日志 |
| `workqueue` | 任一消费者 ACK 即删除 | 纯任务分摊（省磁盘），**不可多读** |
| `interest` | 按订阅者存活时间删 | 事件广播（所有订阅者都收到过） |

任务队列的标准姿势：`retention=limits` + `max_bytes` + 队列组 consumer + `max_delivery` + 死信 subject。ACK 语义是 **at-least-once**——消费者必须幂等（处理前按 message ID 去重或 upsert）。

## 三、架构：一台 VPS 上的消息拓扑

```
 [Web 应用] [Cron/批处理] [AI 任务]
      │          │            │
      ▼          ▼            ▼
 ┌─────────────────────────────────────────┐
 │  nats-server (127.0.0.1:4222) ~40MB     │
 │  JetStream @ /var/lib/nats/jetstream    │
 │  ├ stream "tasks"   tasks.>  limits 2GB │
 │  ├ stream "events"  events.> workqueue  │
 │  └ KV "config"      feature flags        │
 └──────────────┬──────────────────────────┘
                │ 队列组 pull 消费（4 worker）
                ▼
 [worker ×4]（systemd 服务 / cron 长驻进程）
                │
                ▼
 /healthz /jsz → Prometheus 文本文件 → 3 条告警
 远程访问走 Tailscale（4222 永不裸奔公网）
```

要点：

- **4222（client）/ 8222（monitor）只监听回环**，远程调试/发布走 Tailscale（见 [Tailscale 零配置远程访问](/post/vps-tailscale-zero-config-remote-access/)），8222 泄露的是完整配置、连接拓扑与内存画像，永远不上公网；
- 生产者/消费者是**你自己的进程**（Web 框架内置 SDK：Go/Python/Node/Rust 官方客户端），NATS 只当中间件；
- 单节点没有 Raft HA（JetStream 集群要 ≥3 个节点，1C1G 上跑 3 节点 = 3 台 VPS，成本优势全没）——靠 `Restart=on-failure` + 监控 + 目录级备份兜底（见第七节坑 5）。

## 四、部署：30 分钟落地（Debian/Ubuntu）

### 1. 安装

```bash
curl -sS https://nats.io/install.sh | bash
nats-server --version   # 2.10+（2.11 稳定版）
# 同一脚本顺带装了 nats CLI
```

### 2. 配置 `/etc/nats/nats.conf`

```hcl
server_name: vps-nats
listen: 127.0.0.1:4222          # 仅回环
http_listen: 127.0.0.1:8222     # 监控面同样仅回环
log: /var/log/nats/nats.log
pidfile: /var/run/nats.pid

jetstream {
    store_dir: /var/lib/nats/jetstream
    max_file: 10GB              # 服务器级磁盘硬顶（防无界流，坑 1）
}

authorization {
    users = [
      { user: "prod",  password: "换成强密码" }
      { user: "admin", password: "换成更强的密码", permissions: { publish: ["$>"] } }
    ]
}
```

### 3. systemd + cgroup 加固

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
# /etc/systemd/system/nats.service.d/override.conf（1C1G 硬顶）
[Service]
MemoryMax=512M
MemoryHigh=384M
CPUQuota=100%
```

```bash
systemctl daemon-reload && systemctl enable --now nats
curl -s 127.0.0.1:8222/healthz    # {"status":"ok"}
```

JetStream 文件存储的读多写少负载吃不了多少 CPU，但重投风暴/突发 publish 会打满单核，512M 硬顶保证它 OOM 时不拖死 nginx（和 [Valkey 那篇](/post/vps-valkey-selfhosted-redis-replacement/) 同一套 cgroup 纪律）。

### 4. 建 stream 与 consumer

```bash
# 任务队列：持久 + 队列组 + 重试 + 死信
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

# 事件广播：workqueue 省磁盘（每个事件被分摊消费一次即删）
nats stream add events --subjects "events.>" --retention workqueue --file-storage --max-bytes 512MB

# 轻量 KV：feature flag / 最新状态（替代为这个场景单独养个 Redis）
nats kv add config feature-flags '{"dark_mode":true}'
```

### 5. 验证

```bash
nats pub tasks.invoice '{"id":123}'
nats sub "tasks.>"           # 自动绑定 JetStream consumer
nats stream info tasks       # 看到消息已持久化
nats consumer info tasks workers   # NUM_PENDING / NUM_ACK_PENDING
```

worker 侧 4 个进程都 `nats sub` 同一 subject（带 `--queue-group workers`），NATS 自动分摊——加 worker 就是水平扩展，无配置。

## 五、监控与告警

8222 端口的 JSON API 是现成指标源：`/varz`（内存/连接数）、`/healthz`、`/jsz`（`file_used`/`memory_used`/streams 数）。5 分钟一次落 Prometheus 文本文件：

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

systemd timer 每 5 分钟一次；3 条告警：

| 告警 | 条件 | 级别 |
|------|------|------|
| JS 磁盘占用 | `nats_js_file_used_bytes > 80% × max_file`（或 `df /` 使用率 >80%） | critical（流无上限会静默刷盘，见坑 1） |
| 消费者积压 | `nats_stream_tasks_pending > 1000` 持续 10 分钟 | warning（worker 全挂或慢查询，先查 `NUM_ACK_PENDING` 是否顶到 200） |
| 服务不可用 | `/healthz` 非 ok，或 Kuma TCP 探测 `127.0.0.1:4222` 连续 2 周期失败 | critical |

再加一条 Kuma TCP 探测（Tailscale 节点上探测），nats-server 单点挂掉 30 秒内报出来。

## 六、实测预期（1C1G VPS，SSD）

| 指标 | 数值 |
|------|------|
| 空闲内存 | 无 JetStream ~10-20MB；开文件存储 ~40-80MB（cgroup 顶 512M 内） |
| 核心 pub/sub（不持久化，1KB 消息，单核） | ~30-50 万 msg/s |
| JetStream 持久 publish（SSD） | ~5-15 万 msg/s，p99 1-3ms（file_sync 默认关，走页缓存） |
| 队列组消费 | 4 worker × 5 万 msg/s，积压为 0 |
| KV 读 | p99 <1ms（本地内存） |
| 重启恢复 | 2GB stream 目录加载 <5s（文件存储 mmap） |
| 备份 | `/var/lib/nats/jetstream` restic → R2，2GB 全量 ~30s |

注意这些是**量级预期**，真实数字用 `nats pub --benchmark` 和你自己的 payload 跑一遍再定容量。

## 七、5 个坑

1. **无界流 + 突发型 VPS 磁盘 = 静默刷爆**：`subjects: [">"]` 的 stream 不设 `max_bytes`/`max_age`，突发流量一来，`/var/lib/nats` 把 root 分区吃满，挂掉的往往是 nginx 而不是 NATS。纪律：**每个 stream 必须带上限**，服务器级 `max_file` 兜底，告警第 1 条盯着。
2. **workqueue 误用 = 丢数据**：`retention=workqueue` 的消息被**任意一个**消费者 ACK 就删——拿它做多读取扇出，后订阅的 consumer 直接饿死。扇出用 `limits`，纯任务分摊才用 `workqueue`。反过来任务队列用 `limits` 又怕积压吃盘，记得配 `max_age` 让僵尸任务自然过期。
3. **重投风暴 + 毒消息**：consumer 处理失败无限重投，`max_ack_pending` 顶满后新消息进不来，整个流卡死。对策：`max_delivery=5`（超了进死信 subject 人工看）+ 消费者**幂等**（按 message ID upsert）+ 告警第 2 条盯 `num_pending`。
4. **非 SSD 上的 fsync 抖动**：JetStream 文件存储默认不走同步 fsync（靠页缓存 + 周期落盘），HDD 型 VPS 或 burst 额度耗尽后，页缓存回写抖动直接变成 publish p99 毛刺；掉电语义 = 页缓存里未落盘的消息**会丢**（这是 at-least-once 的另一半，生产者侧要接受）。对策：SSD VPS；热小流可以 `--memory-storage`；需要更强持久性再开 `file_sync`（吞吐会掉一个量级，量好再开）。
5. **单点 + 监控口裸奔**：单节点没有 HA，`Restart=on-failure` 只是分钟级自愈；真丢了数据，靠 `restic /var/lib/nats/jetstream → R2`（[tar 备份管道](/post/vps-tar-backup-pipeline-r2/) 同款）+ 重建重放，任务队列重放 = consumer 从 `$` 重新消费。**8222 永远不上公网**：它吐出的 varz/jsz 是完整拓扑 + 配置 + 内存画像，等于把 VPS 的家底交给公网爬虫。

## 八、托管模式与迁移路径（不放心就先用这个）

- **Synadia NATS Cloud（托管）**：SLA 关键链路可以先跑托管（~$10-50/月起），把非关键任务队列先迁到自托管 NATS 验证，稳定后再全部切过来，托管降配到最低档冷备；
- **RabbitMQ → NATS 迁移**：语义相近（队列 + ACK + 死信），双写 1-2 周（生产者同时发两个集群，消费者只读 NATS），对比消费日志无差异后切流量、下线 RabbitMQ 托管实例，全程不停服；
- **Kafka → NATS 要认清边界**：offset 重放、跨多个消费者组独立游标、TB 级不可变日志，NATS 做不了等价替代。混合模式：**高吞吐日志/审计留托管 Kafka，低吞吐任务队列/事件扇出/KV 迁 NATS**，按"读放大 × 保留时长"切线，两边各管一摊。

---

**总结**：托管消息队列的账单里，90% 是"最小档"的税。NATS JetStream 是那个 $0 的替代：单二进制、空闲 ~40MB，任务队列 + 事件扇出 + KV 一个进程全搞定，30 分钟部署完。三条前置纪律：**stream 必带上限**（`max_bytes`/`max_age` + 服务器级 `max_file`）、**4222/8222 只回环 + Tailscale 可达**、**retention 按语义选**（扇出 limits / 任务分摊 workqueue / 持久 limits）。做到这三条，基础消息队列的托管账单可以不用付了；真要 Kafka 级日志，把它留给 Kafka，各管一摊。

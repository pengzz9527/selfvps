---
title: "Datadog 账单 $15-46/host 起、数据量另收？SigNoz 自托管到 VPS，$0 替代全套 APM"
date: 2026-12-03
slug: vps-signoz-selfhosted-apm-datadog-replacement
tags: ["VPS", "SigNoz", "OpenTelemetry", "APM", "ClickHouse", "自托管", "云省钱", "可观测性", "DevOps"]
draft: false
image: /images/posts/vps-signoz-selfhosted-apm-datadog-replacement/featured.png
description: "SigNoz（OpenTelemetry + ClickHouse + Grafana 的一体化开源 APM）单 all-in-one 容器，2C4G 下限 / 4C8G 舒适，指标 + 链路 + 日志全有，$0-15/月替代 Datadog / New Relic / Dynatrace / Grafana Cloud（$15-46/host + 数据量费），50 host 场景年省 $18000+。含 docker-compose + cgroup 加固、OTLP 摄取（4317/4318）+ 尾采样、SigNoz 告警推 Telegram、ClickHouse TTL 保磁盘与 5 个坑（老 CPU 无 AVX2 关 simdjson、4GB 硬门槛、OTLP 不裸奔、全量 trace 爆盘、遥测关闭）。"
---

# Datadog 账单 $15-46/host 起、数据量另收？SigNoz 自托管到 VPS，$0 替代全套 APM

可观测性（APM + 链路 + 日志 + 告警）是"托管清单"里涨得最凶的一项：Datadog 按 **host 数 + 摄入数据量** 双重计费（Infra Pro $15/host、APM $31-40/host，还另收 span/log 摄入费），50 个微服务一上来就是 **$1500-2300/月**，账单随 trace 量、log 量线性膨胀。你需要的其实是一套"能看指标、能追链路、能查日志、能告警"的仪表盘——而这套东西，SigNoz 一个 all-in-one 容器就能自托管跑起来。

**SigNoz** 是 SignalFx（Datadog 收购前）团队做的开源可观测平台：底层全部走 **OpenTelemetry** 摄取（OTLP 4317/4318），存储压在 **ClickHouse**（指标 + 链路 + 日志同仓、列存压缩），可视化复用 **Grafana**，前端用自研 MQL 查询语言。单节点 `docker-compose` 一条起，2C4G 能跑（下限）、4C8G 舒适，边际成本 $0。SDK 全不变——任何语言的 OTel SDK 把 exporter endpoint 指过来就行。

## 一、成本账：先算清楚再动手

场景：小团队 50 个微服务/容器 host，要 APM + 分布式链路 + 结构化日志 + 告警，当前在 Datadog 或同类托管上。

| 方案 | 月成本（50 host） | 备注 |
|------|:---:|------|
| Datadog（Infra Pro + APM） | $1500-2300 | $15-31/host × 50 + APM $31-40/host，span/log 摄入另计 |
| New Relic（APM + 日志） | $1500-3000 | 按 agent + 数据摄入，超量加价 |
| Dynatrace | $2500+ | 单 host 更贵，企业向 |
| Grafana Cloud（指标 + APM） | $0-150 | 免费额度后按摄入量 |
| 自托管 Prometheus + Grafana（仅指标） | $0-10 | 无 APM / trace / log 一体 |
| **SigNoz @ 4C8G VPS** | **$0-15** | 全指标 + 链路 + 日志 + 告警，边际 $0；新开机型 $8-15 |

结论：50 host 场景 **$1500-2300/月 → $0-15/月，年省 $18000+**；10 个服务的小团队也是 **$46-460/月 → $0-15/月**。前提是你接受"VPS 挂了仪表盘短暂不可用"——数据已落到 ClickHouse（本机 + restic/R2 异地备份），仪表盘是"看"的，挂了不拖垮业务。

**边界先说清**：SigNoz 是**单节点 all-in-one**（官方 Docker 版就是单机一键起），不像 Datadog 有跨区 SLA。要 99.99% / 多活 / 合规驻留，见第八节混合模式。

## 二、SigNoz 是什么：一个容器压住三件事

all-in-one 容器里捆绑了一整套：

| 组件 | 作用 | 说明 |
|------|------|------|
| OpenTelemetry Collector | 摄取 4317(gRPC) / 4318(HTTP) | 标准 OTLP，SDK 零改动 |
| ClickHouse | 指标 + 链路 + 日志同仓存储 | 列存 + 高压缩，30-90 天数据就几十 GB |
| ClickHouse Keeper | 协调（替代 ZooKeeper） | 免单独装 ZK |
| PostgreSQL | SigNoz 元数据 / 配置 | 看板、告警规则、用户 |
| Grafana | 仪表盘 | 官方 + 自研看板 |
| SigNoz 前端 | MQL 查询 + 告警 | `select ... from metrics where ...` |

关键认知：SigNoz 把"指标 / 链路 / 日志"塞进**同一个 ClickHouse 仓**，一套查询语言（MQL）跨三者关联（一条 log 直接跳到 trace、trace 跳回指标），这是它比"Prometheus + Jaeger + Loki 三件套分开搭"省心多的地方——少维护两套存储、两套告警、两套仪表盘。代价是单点存储：磁盘预算和 TTL 都归 ClickHouse 管（第六节给）。

吞吐量边界：单节点 ClickHouse 轻松扛 **10 万-100 万 spans/分钟**、日 log 数 GB 级；要跨区容灾 / 超大规模分片才需要拆 SigNoz 的托管集群或多节点，别在单机上硬堆。

## 三、部署：docker-compose + cgroup + 反代（Debian 12 / Ubuntu 22.04+）

**1. 起 all-in-one（一条 compose）**

`/opt/signoz/docker-compose.yml`：

```yaml
services:
  signoz:
    image: ghcr.io/signozio/signoz-oss:latest   # 官方 all-in-one
    restart: unless-stopped
    ports:
      - "127.0.0.1:8080:8080"    # SigNoz UI，只绑回环，Caddy 反代对外
      - "127.0.0.1:4317:4317"    # OTLP gRPC
      - "127.0.0.1:4318:4318"    # OTLP HTTP
    volumes:
      - clickhouse_data:/var/lib/clickhouse
      - signoz_data:/var/lib/signoz
    environment:
      # 关掉 SigNoz 自身匿名遥测（自托管合规必关）
      - SIGNOZ_TELEMETRY_ENABLED=false
      # 老 CPU（无 AVX2）必须关 simdjson，否则 ClickHouse 崩（见第七节坑 2）
      # 变量名随版本变动，以官方 install doc 为准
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
# 起来需要 2-3 分钟（ClickHouse 初始化）。UI 在 127.0.0.1:8080，首次走注册向导
```

**2. cgroup 硬顶（保住 4C8G 上的邻居）**

Compose 的 `deploy.resources` 已经是 cgroup 限额（3G / 3 核）。再加一条：ClickHouse 单独吃内存时别挤爆整机——把整机 `MemoryMax` 留 1G 给 OS + nginx + 监控脚本。

**3. Caddy 反代 + TLS（UI 和 OTLP 对外）**

```
# /etc/caddy/Caddyfile
signoz.yourdomain.com {
    # UI
    reverse_proxy 127.0.0.1:8080
}
otel.yourdomain.com {
    # OTLP 摄取（远端 agent 走这里；本机 agent 直连 127.0.0.1:4318 即可）
    reverse_proxy 127.0.0.1:4318
}
```

**4. 冒烟：本机 agent 直连，先别开公网 OTLP**

同机应用打 `http://127.0.0.1:4318`（HTTP）或 `http://127.0.0.1:4317`（gRPC），SigNoz → 数据源 → 建一个 OTLP 源即自动发现。远端 host 才走 `otel.yourdomain.com` 或 Tailscale 私有网（见 [Tailscale 零配置远程访问](/zh/post/vps-tailscale-zero-config-remote-access/)）。

## 四、接入 OpenTelemetry（OTLP + 尾采样）

**Python（OTel SDK）**：

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
# 本机直连回环 OTLP；远端换成 https://otel.yourdomain.com:4317 + 证书
provider.add_span_processor(
    BatchSpanProcessor(OTLPSpanExporter(endpoint="http://127.0.0.1:4317", insecure=True))
)
trace.set_tracer_provider(provider)
```

Go / Java / 其他语言的 OTel SDK 同理，只改 endpoint。**尾采样（tail-based sampling）是关键**：生产全量 trace 会爆 ClickHouse。用 OTel Collector 的 `tail_sampling` processor，按 **1/10-1/100 采样 + 错误/慢调用 100% 保留**，磁盘直接砍 90%。

日志同路：log 也走 OTLP log export（或 Fluent Bit → OTLP），和指标/链路同仓，MQL 里一条 log 直接 `jump to trace`。

## 五、告警：SigNoz 内置 alerting 推 Telegram

SigNoz 的告警基于 MQL，配好直接推 Slack / Telegram / 通用 webhook：

| 告警 | MQL 条件（示意） | 级别 |
|------|------|------|
| 服务 p99 延迟 | `select p99(duration_ms) from metrics where service="api" > 800` | critical |
| 错误率 | `select count where status="error" / count > 5%` | critical |
| 实例掉线 | `count(distinct host) 环比 -50%` | warning |
| 磁盘 | ClickHouse 数据盘 > 80% | critical（TTL 兜底前兆） |

Telegram 推送走 SigNoz 通知渠道里的 webhook（Bot API `sendMessage`），或转给本站 [Gotify](/zh/post/vps-gotify-selfhosted-realtime-alerts/) / [Healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 收口。仪表盘可用性本身可用 [Uptime Kuma](/zh/post/uptime-kuma-monitoring-status-page/) 对 `signoz.yourdomain.com:8080` 做 TCP/HTTP 兜底——SigNoz 挂了 Kuma 先知道。

## 六、数据落地与磁盘预算（ClickHouse 管）

- **TTL + 分区**：ClickHouse 上给 metrics/logs/traces 表设 `PARTITION BY toYYYYMMDD(ts)` + `TTL ... TO DISK / TO NONE`（30-90 天）。日 log 数 GB 级，压缩后 30 天 ≈ 10-30GB，100GB 盘很宽裕。
- **异地备份**：restic 夜备 ClickHouse 数据目录 + SigNoz PG 到 Cloudflare R2（出口费 $0），见 [restic 自动化备份 S3](/zh/post/vps-restic-automated-backup-s3/) 与 [R2 零出口](/zh/post/cloudflare-r2-zero-egress/)。恢复 = 拉 R2 → 解压 → 重启容器，ClickHouse 重建分区。

## 七、实测预期（4C8G VPS）

| 指标 | 数值 |
|------|------|
| 空闲内存 | ~2-4GB（ClickHouse 为主） |
| 摄取 | 10 万-100 万 spans/分钟；日 log 数 GB |
| 查询 | 典型看板秒级（列存压缩） |
| 保留 | 30-90 天，100GB 盘绰绰有余 |
| 单 host 成本 | VPS $8-15 → 50 host 摊薄到 $0.16-0.30/host（vs Datadog $15-46） |

## 八、5 个坑

1. **4GB 是硬门槛，2C2G 装不了**：容器反复 OOM 重启。至少 2C4G（下限，还得关 simdjson + 压 retention），4C8G 才舒适。别拿跑 Valkey/Nginx 的 1C1G 小机塞 SigNoz。
2. **老 CPU 无 AVX2 → ClickHouse simdjson 崩**：老 Xeon E5 / 老至强等无 AVX2 的 VPS 上 ClickHouse 会起不来或崩。按官方 install doc 关 simdjson（compose env），这是社区反复踩的坑。
3. **OTLP 4317/4318 直接裸奔公网**：OTLP 端口本身无强认证（鉴权在 SigNoz 层），公网挂着就是"谁都能往你 ClickHouse 灌数据"的 DoS 口子。只对内网 / 走 Tailscale / Caddy + Basic Auth，本机 agent 直连回环。
4. **全量 trace 不采样 → 爆盘**：生产必须上尾采样（错误/慢调用 100% + 其余 1/10-1/100），否则 ClickHouse 日增几十 GB，磁盘告警是第一个要建的。
5. **忘了关自身遥测**：SigNoz 默认回传匿名使用数据，自托管合规场景 `SIGNOZ_TELEMETRY_ENABLED=false` 必开；同时别把含敏感字段的 log 灌进默认看板。

## 九、边界：何时留在托管

- **要 99.99% SLA / 跨区多活 / 合规数据驻留**：用托管（Datadog / New Relic / 云自家 APM），自托管单点扛不了 SLA。
- **数据量超单 VPS 磁盘（几十 TB）/ 服务 > 数百**：上 SigNoz 托管集群或多节点分片，别硬塞单机。
- **混合模式（推荐）**：SigNoz 全量自托管（$0），仅关键 SLO 链路双写一个托管 APM 做保命通道，托管降到最低档——账单砍到 1/10，仪表盘和 trace 还在自己手里。

---

*本文基于 SigNoz all-in-one（Docker 版）+ OpenTelemetry + ClickHouse 与 2026-12 各可观测厂商公开定价（Datadog $15-46/host、数据量另计，约数，以官网为准）。*

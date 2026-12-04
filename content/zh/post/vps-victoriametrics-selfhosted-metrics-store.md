---
title: "时序数据按 series 计费？VictoriaMetrics 自托管 1C2G，$0 边际成本替代托管 Prometheus / InfluxDB"
date: 2026-12-04
slug: vps-victoriametrics-selfhosted-metrics-store
tags: ["VPS", "VictoriaMetrics", "Prometheus", "时序数据库", "监控", "自托管", "云省钱", "DevOps", "Grafana", "InfluxDB"]
draft: false
image: /images/posts/vps-victoriametrics-selfhosted-metrics-store/featured.png
description: "VictoriaMetrics（单 Go 二进制，空闲 ~30-80MB）在 1C2G VPS 上舒服吃下 5 万条 15s 采样时间序列，$0 边际成本替代托管 Prometheus / InfluxDB Cloud / Datadog 指标（$20-150/月，按 series/host/指标计费）。vlogs 存储比 Prometheus TSDB 省 10-30 倍磁盘，50k series 仅 0.1-0.4GB/月；原生收 Prometheus remote_write，Grafana 只换数据源 URL 即可迁移。30 分钟部署：Docker + vmagent（兼容 prometheus.yml 抓取配置）+ remote_write 双写 7 天切换路线；docker 900M 硬顶防 OOM；3 条告警（/health、磁盘 >80%、vm_rows 基数漂移）+ 每周 restic 备份存储目录到 R2（$0 egress）；5 个坑（高基数标签、retention 无上限、迁移双写、大查询 OOM、burst 盘压缩 IO 尖峰）；边界：>50M series / 多租户上 cluster 版。"
---

# 时序数据按 series 计费？VictoriaMetrics 自托管 1C2G，$0 边际成本替代托管 Prometheus / InfluxDB

监控时序数据（metrics）的托管服务全是**按 series / host / 指标条数**计费：Datadog 按 host + 定制指标、InfluxDB Cloud 按用量、Grafana Cloud 免费额度一过就跳付费。5 万条 series、30 天保留这种"小得不能再小"的规模，托管价反而是**单价最贵的**——你付的钱大部分是 SLA 和运维溢价，而不是存储本身。

而时序数据是自托管性价比最高的场景之一：**单二进制、无依赖、磁盘压缩率极高、PromQL 查询兼容**。VictoriaMetrics 在一台 1C2G（下限）/ 2C4G（舒适）的 VPS 上就能把 5 万条 series 的 30-90 天数据装进 40GB 磁盘，**边际成本 $0**（挂在已有 VPS 上）或 $5-9/月（独享 40GB SSD VPS）。

## 一、成本账：先算清楚再动手

场景：个人/小团队监控 5-10 台机器（node_exporter + 应用指标），合计 ~50k 条 active series，15s 采样，30-90 天保留。

| 方案 | 单价（约数） | 该规模月成本 | 备注 |
|------|:---:|:---:|------|
| Datadog | $15-31.50/host + $15/10万定制指标 | ~$80-200 | 5 host + 10万定制指标起 |
| InfluxDB Cloud | $15-30/月起，按用量 | ~$30-100 | 1GB 起步，超出加价 |
| Grafana Cloud（Mimir） | 免费 10k series，$35-37/月起 | ~$35-100 | 免费额度只够 10k series / 15d |
| AWS Managed Prometheus | $0.014/GB 写入 + $0.011/GB 存储 | ~$30-80 | 按量，冷存储另计 |
| **自托管 VictoriaMetrics（1C2G 已有 VPS）** | **$0** | **$0** | 挂在已有 VPS，只占 ~1GB RAM |
| **自托管（独享 40GB SSD VPS）** | $5-9/月（Hetzner/Netcup） | **$5-9** | 替代上面所有方案 |

**年省 $300-1800**，且数据在自己手里（导出、删除、保留期完全自主）。注意：托管版真正的价值是 99.9%+ SLA 和零运维——如果你的指标挂了 30 分钟不影响业务，自托管就是理性选择。

## 二、VictoriaMetrics 是什么：单二进制压住整条 metrics 链路

**VictoriaMetrics**（AGPLv3，v2.0 引擎默认）是 VictoriaMetrics 公司开源的时序数据库，核心组件：

- **单节点版**：一个 Go 二进制 ~30MB 磁盘、空闲 RSS 40-80MB，同时干**摄取 + 存储 + PromQL 查询**三件事，无外部依赖（不用 Kafka、不用 Cassandra、不用 Redis）。
- **vlogs + vblock 存储**：磁盘效率比 Prometheus TSDB 省 **10-30 倍**（官方 benchmark），50k series 30 天 ≈ 0.1-0.4GB。
- **摄取协议全兼容**：`/api/v1/write` 直接收 **Prometheus remote_write**，也收 InfluxLine、Graphite、OpenTSDB、OTLP、JSON/CSV/text——迁移不改任何 exporter。
- **查询层**：PromQL 全兼容（Grafana 现有 dashboard 原样搬），另有 MQL（SQL 子集）方便临时查数。
- **vmagent**：单二进制抓取器，`scrape.yml` 语法**直接复制 prometheus.yml**，单实例 50-2000 个 target。
- **集群版**（vmagent/vminsert/vmselect/vmstorage）：>50M series 或多租户才需要，本文不展开。

一句话：**Prometheus 负责采、VictoriaMetrics 负责存和查**，或者 Prometheus 只当 remote_write 的跳板——两条路都通。

## 三、部署：Docker + vmagent + Caddy（Debian 12 / Ubuntu 22.04+，1C2G 起）

```bash
# 0) 数据目录
mkdir -p /opt/vmdata /opt/vmagent

# 1) 单节点 VictoriaMetrics（生产请 pin 具体 tag；--memory 硬顶保证 1C2G 不连累邻居进程）
docker run -d --restart unless-stopped --name vm \
  --memory=900m --cpus=1.5 \
  -v /opt/vmdata:/storage \
  -p 127.0.0.1:8428:8428 \
  victoriametrics/victoria-vm:latest \
  -storage.dataPath=/storage \
  -retentionPeriod=3 \
  -httpListenAddress=:8428

# 2) vmagent：兼容 prometheus.yml 的抓取配置，remote_write 到 VM
```

`/opt/vmagent/scrape.yml`（把现有 `prometheus.yml` 的 `scrape_configs` 直接粘过来即可）：

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: vm
    static_configs: [{targets: ["127.0.0.1:8428"]}]   # VM 自监控（vm_rows / vm_rows_processed_per_second）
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

**Grafana**（Docker 装，3000 端口回环）数据源选 Prometheus 类型，URL 填 `http://127.0.0.1:8428`——现有 dashboard 不改一条 PromQL。8428 **只绑 127.0.0.1**，公网入口走 Caddy 给 Grafana 加 Basic Auth：

```
# /etc/caddy/Caddyfile
metrics.example.com {
    encode zstd gzip
    basic_auth {
        admin <caddy hash-password 生成的哈希>
    }
    reverse_proxy 127.0.0.1:3000
}
```

不想用 Docker：裸二进制 + systemd，`MemoryMax=900M` / `CPUQuota=150%` 同样封顶，效果一致。

## 四、迁移路线：已有 Prometheus / InfluxDB 怎么切

**路线 A：已有 Prometheus**（推荐，双写 7 天再切）：

```yaml
# prometheus.yml：TSDB 保留期砍到 2h（只留缓冲），写全部甩给 VM
storage:
  tsdb:
    retention: 2h
remote_write:
  - url: http://127.0.0.1:8428/api/v1/write
    queue_config:
      max_samples_per_send: 1000
      capacity: 20000
```

跑 7 天观察 VM 的 `vm_rows` 与 Grafana 数据一致性 → Grafana 数据源指向 8428 → 停掉 Prometheus（或保留为纯抓取器）。**切完再停，顺序不能反**，否则 Grafana 查的是空库。

**路线 B：已有 InfluxDB + Telegraf**：Telegraf 的 `[[outputs.influxdb]]` 改成 HTTP line protocol 指向 VM 的 importer：

```toml
[[outputs.http]]
  url = "http://127.0.0.1:8428/api/v1/import/influx"
  data_format = "influx"
```

历史数据用 `influx_inspect export` 导成 line protocol 再 `POST /api/v1/import/influx` 一次性灌入（百万行级别 1-3 分钟）。

## 五、监控与告警（3 条就够）

1. **Kuma HTTP 探活**：`http://127.0.0.1:8428/health`，down 2 分钟 = critical（VM 挂了 = 全链路监控失效，必须是最优先告警）。
2. **磁盘水位**（cron 每 10 分钟，df 查 `/opt/vmdata`）：

```bash
#!/usr/bin/env bash
USE=$(df -P /opt/vmdata | awk 'NR==2{gsub("%","",$5);print $5}')
[ "$USE" -gt 80 ] && curl -fsS -X POST "$KUMA_API/api/checks/2/ping" \
  --data "status=down&message=vmdata ${USE}% > 80%（retention 溢出口，见坑 2）"
```

3. **series 基数漂移**（vmagent 自抓的 `vm_rows` 超阈值 = 有服务开始吐高基数标签）：

```bash
ROWS=$(curl -fsS 'http://127.0.0.1:8428/api/v1/query' \
  --data-urlencode 'query=vm_rows' | jq -r '.data.result[0].value[1]')
[ "$(awk "BEGIN{print ($ROWS>100000)}")" = 1 ] && \
  curl -fsS -X POST "$KUMA_API/api/checks/3/ping" \
  --data "status=down&message=vm_rows=${ROWS} > 100k（1C2G 预算内 50k 起步，查新 job 的标签，见坑 1）"
```

**备份**：每周 restic 备份 `/opt/vmdata` → Cloudflare R2（$0 egress；vlogs 已压缩 10-30 倍，50k series 每周增量通常 <200MB，一年 ~10GB 内）。备份前先 `docker stop vm`（vlogs 的 `.inprogress` 文件直接拷会毁增量），或至少 `--exclude '/storage/vlogs/.inprogress'`；每月一次 8430 端口 scratch 实例恢复演练。

## 六、实测预期（1C2G / 2C4G VPS）

- **空闲**：VM 40-80MB + vmagent 30-60MB；50k series 工作集 ~150-300MB，1C2G 有富余
- **摄取**：1 核持续 100k-300k samples/s（v2.0 引擎）；50k series @15s = 3.3k samples/s，只吃 1-2% 摄取上限
- **磁盘**：50k series 30 天 ≈ 0.1-0.4GB；1M series ≈ 2-8GB/月；40GB SSD 装 50k series × 90d 很宽松
- **查询**：`rate()`/instant p50 < 20-50ms；30 天 range query（限 series）1-4s；burst VPS 上 IO 尖峰会拖慢首查
- **保留期**：`-retentionPeriod=3` 写错/漏写 = 无限增长（见坑 2）；1.111+ 可用 `-downsampling.period=1d` 把旧数据降采样，365 天保留成本再砍一半

## 七、5 个坑

1. **高基数标签爆炸**：`pod_name` / `trace_id` / 用户 ID 当 label = 每条唯一组合都是一条永久 series。1M 条 series 在 1C2G 上 ≈ 10-30GB RAM 起步，直接 OOM。对策：vmagent 里 `metric_relabel_configs` 白名单过滤，`vm_rows` 告警（上面第 3 条）盯住基数增长。
2. **retention 没有磁盘上限兜底**：`-retentionPeriod` 是唯一刹车，写错（`-retentionPeriod=0` 或缺省行为变化）VM 不会自己停，把 VPS 盘吃满才死。磁盘 >80% 告警（第 2 条）是保命的，另加周级 restic 保险。
3. **迁移期双写双存储**：Prometheus TSDB 不砍保留期就开 remote_write，磁盘和 CPU 双倍烧 7 天还容易查串数据源。顺序必须是：双写 → Grafana 切 8428 → 验证 24h → 停 Prometheus，**不能跳过验证直接停**。
4. **大查询 OOM**：`legend {}` + 50k series 的 30 天 range query 是 OOM 惯犯。VM 2.0 支持 `-search.maxMemoryLimit`（旧版用 `GOMEMLIMIT`），查询超限**返回 500 而不是 OOM-kill 整机**——但 Grafana 面板要配合限制并发与 legend 基数，别让一个坏面板拖垮监控本身。
5. **burst 盘上的压缩 IO 尖峰**：vlogs 的 flush + compaction 持续小 IO，$3-5 档 burst VPS 的 IOPS 额度一耗尽，remote_write 队列积压（看 `vmagent_remotewrite_rows_pending`）+ 查询变慢。对策：选固定 IOPS 的 SSD 档（Hetzner CX 以上 / Netcup VPS 3 起），或对旧数据开 downsample 减少 compaction 量。

## 八、边界：什么时候上 cluster 版 / 继续托管

- **>50M active series 或需要多租户隔离** → 集群版（vminsert/vmselect/vmstorage + S3 冷层），1 台 4C16G 起，本文的单节点路线失效。
- **需要 99.9%+ SLA / 合规审计 / 不想碰备份恢复演练** → 托管版是买的保险，不是买的存储。
- **InfluxDB 的 Telegraf 生态深度绑定（Flux 查询、告警 DSL）** → VM 的 MQL 只覆盖常用子集，重度 Flux 用户迁移成本别忽略。
- 反向边界：纯 CPU VPS 跑 50k series 完全够，**不需要 GPU、不需要 8C**；想榨查询性能就加内存（6-8G）而不是加核。

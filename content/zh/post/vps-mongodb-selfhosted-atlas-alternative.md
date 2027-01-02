---
title: "$684-15,800/年 → ~$103-180/年：VPS 自托管 MongoDB Community，替代 MongoDB Atlas 按小时 + 按 GB 存储计费（2026-12 美国牌价核对：M10 $0.08/h = $56.94/月、M20 $0.20/h = $146.72/月、M30 $0.54-0.58/h ≈ $388-423/月、M40 $0.93-1.13/h ≈ $680-825/月，均为单节点价；存储另计 $0.30/GB-月、备份 $0.14/GB-月、出口流量 $0.09/GB；生产 3 节点 HA = 3 倍牌价），2C4G/4C8G 单机全含，省 85-99%"
date: 2027-01-02T10:20:00+08:00
lastmod: 2027-01-02T10:20:00+08:00
slug: vps-mongodb-selfhosted-atlas-alternative
tags:
  - "mongodb"
  - "atlas-alternative"
  - "database"
  - "selfhosted"
draft: false
image: /images/posts/vps-mongodb-selfhosted-atlas-alternative/featured.png
description: "MongoDB Atlas 是所有云数据库里\"计费表最厚\"的一个：计算按小时（单节点价）、存储按 GB-月另计、备份按 GB-月另计、出口流量按 GB 另计，生产环境还要 3 节点副本集 ×3。2026-12 美国牌价核对（US East N. Virginia，经 2026-12-04 公开读取 + mongodb.com/pricing 交叉验证）——M0 免费（512MB、100 ops/s，只够开发）、Flex $8-30/月（5GB 存储、无出口费，够 staging）、M10 $0.08/h = $56.94/月（2GB/2 burstable vCPU/10-128GB）、M20 $0.20/h = $146.72/月（4GB/20-256GB）、M30 $0.54-0.58/h ≈ $388-423/月（8GB/40-512GB）、M40 $0.93-1.13/h ≈ $680-825/月（16GB/80GB-1TB，M40 Gen2 可到 128TB）、M50 $2.00/h = $1,436.64/月；叠加：存储 $0.30/GB-月、备份 $0.14/GB-月、出口 $0.01-0.09/GB（公网 $0.09）。场景账单（单节点牌价）：M10 小团队生产 ≈ $684/年；M10 × 3 生产 HA ≈ $2,150/年（含 20GB 存储 + 备份）；M30 × 3 生产 HA ≈ $15,800/年（含 100GB 存储 + 备份）。自托管全含 = Hetzner 2C4G（~$80/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $103/年（4C8G 全栈 ~$180/年），3 节点副本集 ≈ 3×2C4G ≈ $310/年。MongoDB Community（SSPL 1.0，9.0.9 当前稳定版 2026-12-09；8.3.18 为 8.3 线安全版 2026-12-08；8.0 官方 EOL 2029-10-31）单容器 30 分钟起：mongo:9.0 + auth + WiredTiger + mongodump → R2 快照。省 85-99%。4 个诚实限制（SSPL 非 OSI 开源、HA 要自己组 3 节点、无 PITR 只有快照 + oplog 窗口、无厂商 SLA/审计/静态加密等企业特性）。4 条路线（M10/M20 3 节点小团队生产：单机 2C4G + 6h 快照省 85-95%；M30/M40 3 节点：4C8G 单机或 + 只读副本省 97-99%；M0/Flex 量级：留 M0 免费或 $103/年 自托管全控；新项目直接自托管起步）。边界：>1TB 数据集、要 HIPAA/ISO 合规报告 + 24×7 支持、要企业特性（MMS 自动扩缩/审计日志/静态加密）→ 留 Atlas Enterprise 或专有云。"
---

# $684-15,800/年 → ~$103-180/年：VPS 自托管 MongoDB Community，替代 MongoDB Atlas 按小时 + 按 GB 存储计费（2026-12 美国牌价核对：M10 $0.08/h = $56.94/月、M20 $0.20/h = $146.72/月、M30 $0.54-0.58/h ≈ $388-423/月、M40 $0.93-1.13/h ≈ $680-825/月，均为单节点价；存储另计 $0.30/GB-月、备份 $0.14/GB-月、出口流量 $0.09/GB；生产 3 节点 HA = 3 倍牌价），2C4G/4C8G 单机全含，省 85-99%

这个系列拆云账单拆到现在，轮到**数据库**——而且是四张计费表叠在一起的那种。MongoDB Atlas 是典型的"列表价看着不高、加起来吓人"：计算按小时（**单节点**牌价）、存储按 GB-月**另计**、备份按 GB-月**再另计**、出口流量**再再另计**，生产环境通常要 3 节点副本集——**再 ×3**。自托管替代是 [MongoDB Community](https://www.mongodb.com/try/download/community)（SSPL 1.0，9.0.9 当前稳定版）——$0 许可，一台 2C4G VPS ~$103/年 全含基础设施，账单不随存储、IOPS、节点数增长。

## 一、算账：Atlas 2026/2027 牌价怎么收钱

2026-12 核对（US East N. Virginia 牌价，USD，经 2026-12-04 公开读取 + mongodb.com/pricing 交叉验证）：

- **M0（永久免费）**：512MB 存储、共享 CPU/RAM、32MB 排序内存、**100 ops/s 上限**——只够学习与 staging
- **Flex**：$8-30/月（按 ops/s 分档，$0.011-0.0411/h），含 5GB 存储、**无出口费**——小项目/staging 最舒服的一档
- **M10**（2GB / 2 burstable vCPU / 10-128GB）：$0.08/h = **$56.94/月**
- **M20**（4GB / 20-256GB）：$0.20/h = **$146.72/月**
- **M30**（8GB / 40-512GB）：$0.54-0.58/h ≈ **$388-423/月**
- **M40**（16GB / 80GB-1TB，M40 Gen2 到 128TB）：$0.93-1.13/h ≈ **$680-825/月**
- **M50**（32GB）：$2.00/h = **$1,436.64/月**

**四张表叠起来的三刀**：

1. **存储 $0.30/GB-月另计**——M30 跑 100GB 数据 = 计算 $400 + 存储 $30 = $430/月，列表价只告诉你了一半
2. **备份 $0.14/GB-月再另计**——100GB 又 +$14/月（连续备份，PITR 卖点）
3. **生产 = 3 节点 ×3**——牌价是**单节点**价，生产副本集（primary + 2 secondary）按 3 个节点计费；M10 生产实际 $171/月起，不是 $57
4. （顺带）**出口流量 $0.01-0.09/GB**（公网 $0.09）——备份导出、跨区复制、SaaS 读库都从这里漏钱

**场景账单**（单节点牌价 × 节点数 + 存储/备份）：

| 场景 | Atlas 账单 | 说明 |
| --- | --- | --- |
| M10 单节点 | **$684/年** | 小团队/单机生产（无 HA） |
| M10 × 3 生产 HA（20GB 数据） | **~$2,150/年** | 3×$56.94 + $6 存储 + $2.8 备份 |
| M30 × 3 生产 HA（100GB 数据） | **~$15,800/年** | 3×$400 + $30 + $14 |
| M40 × 3 生产 HA（200GB 数据） | **~$30,000/年** | 3×$700 + $60 + $28 |

注意反直觉点：Atlas 卖的是"**每节点、每 GB、每分钟**"——数据翻倍存储账单翻倍，加个副本节点整行 ×3，加 PITR 备份又一行。自托管 MongoDB Community 的账单是**固定的基础设施**：数据 50GB 和 5GB，机器都一样 $103-180/年，备份走 R2 按量 ~$8/年。

## 二、MongoDB Community 是什么：单容器就能起的生产数据库

[MongoDB](https://github.com/mongodb/mongo)（**SSPL 1.0**，2007 年首发，20 年维护）Community 版 = Atlas 同一套引擎的自托管形态：

- **WiredTiger 存储引擎**：文档型 + 副本集 + 分片（sharding 单机可跑小规模，横向扩展路径完整）
- **oplog**：复制、在线迁移、准 PITR 的基础（全量 + oplog 追平的迁移就靠它）
- **$query 全能力**：聚合管道、事务（副本集内）、视图、时间序列集合——Atlas 上能跑的查询，Community 全都能跑
- **License 一句话**：SSPL 1.0——**自用免费**，但 SSPL 不在 OSI 开源定义里（拿去做竞品数据库服务才触发源码义务），这是下面限制的 #1

**版本线（2027-01，pin 9.0.9）**：

| 版本 | 日期 | 说明 |
| --- | --- | --- |
| **v9.0.9（当前稳定）** | 2026-12-09 | 9.0 线补丁 |
| **v8.3.18** | 2026-12-08 | 8.3 线末版，官方标注"安全与可靠性改进" |
| 8.0 线 | EOL 2029-10-31 | docker 官方镜像元数据 |

规则：**直接 pin `mongo:9.0`（9.0.9）；保守线用 `mongo:8.3`（8.3.18）**。8.x 起 on-prem 线也按小版本持续发安全版，跟住即可。

## 三、部署：30 分钟，单容器 + 快照管道

规格：**2C4G Hetzner（~$80/年）**覆盖 4-8GB 工作集（总数据量 20-40GB，WiredTiger 会自己把冷数据换出）；**4C8G（~$180/年全栈口径，含 R2 ~$8/年 + 域名 ~$15/年）**覆盖 8-16GB 工作集（总数据量 50-100GB）。官方 docker 单容器 + Caddy 反代（27017 不直接出公网）：

```yaml
# docker-compose.yml（sketch，单节点生产）
services:
  mongo:
    image: mongo:9.0
    restart: unless-stopped
    command: mongod --auth --replSetName rs0   # 副本集模式开事务 + oplog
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

- **首次初始化（~3 分钟）**：`rs.initiate()` + `sh.enableSharding()`（暂不分片可跳过）；auth 必须开，27017 永远只绑 loopback，Caddy/TLS 或 WireGuard（见 [WireGuard 指南](/zh/post/wireguard-vps-vpn-guide/)）进
- **备份（本系列 [R2 管道](/zh/post/vps-tar-backup-pipeline-r2/) 同一套）**：cron 每 6h `mongodump --gzip` → R2（~$8/年）；**oplog 保留期 = 你的准 PITR 窗口**，`replSetResizeOplog` 拉到 24h+ 才能扛 24h 数据丢失
- **迁移（Atlas → 自托管）**：`mongodump`（全量）+ 追 oplog，或直接 `rs.add()` 把 VPS 节点挂进 Atlas 副本集做**在线同步**（同区域专线内最稳）——切流量前读从库 lag = 0 再切
- **监控**：[VictoriaMetrics](/zh/post/vps-victoriametrics-selfhosted-metrics-store/) 收 mongod 内置 Prometheus 端点（8.2+ 默认开启，端口 9249）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/) 探活 + 磁盘 >80% 告警（dbdata 是主要增长源）

## 四、4 个诚实限制

1. **SSPL 不是 OSI 开源**：Community 自用免费没问题，但 SSPL 有"提供数据库服务就要开源整个栈"的条款——内部业务库随便用，**拿它做对外数据库产品要法务过一遍**；审计日志/静态加密/MMS 自动扩缩这些企业特性 Community 没有
2. **HA 要自己组**：Atlas 的 3 节点 + 自动 failover 是产品，自托管要么接受单节点（RPO = 最后一次快照、RTO = 分钟级），要么真起 3 节点（3×2C4G ≈ $310/年——仍比 Atlas M10 HA 的 $2,150/年省 85%）+ arbiter 监控
3. **没有真 PITR**：Atlas 连续备份能恢复到任意分钟，自托管 = 快照间隔 + oplog 保留窗口，丢数据下限由你的 oplog 长度决定（24h 窗口 = 最多丢 24h）
4. **无厂商 SLA / 磁盘 IOPS 是租来的**：Hetzner NVMe IOPS 有上限（突发型，持续高写会排队），Atlas 存储 IOPS 随 GB 自动扩；Community 支持 = 论坛 + 工单（付费）——自托管价值前提是"运维是你自己"

## 五、4 条路线（按你的场景选）

1. **Atlas M10/M20 3 节点小团队生产（$2,150-5,300/年）**：2C4G 单机 + `mongo:9.0` auth + 6h 快照进 R2 + oplog 24h → **省 85-95%**；非要 HA 再加两台 2C4G 组 3 节点（~$310/年，仍省 85%）
2. **Atlas M30/M40 3 节点（$15,800-30,000/年）**：4C8G 单机（~$180/年）或 4C8G 主 + 2C4G 只读副本（~$280/年）；`rs.add()` 在线同步 1 周，p95 延迟对拍 → 切流，**省 97-99%**
3. **M0 免费 / Flex $8-30/月 量级**：数据 <5GB、<100 ops/s——M0 留着跑 staging（$0），生产要自托管就 $103/年 的 2C4G（比 Flex 顶档 $360/年省 71%，且 ops 上限、存储上限全没了）
4. **新项目**：直接自托管起步（`mongo:9.0` 30 分钟起），别开 Atlas 账户；将来想转托管，`mongodump`/副本集同步**双向可逆**，不被锁死

## 边界：什么时候留 Atlas

>1TB 数据集（存储自动扩展 + IOPS 缩放是真价值）、要 HIPAA/ISO 合规报告 + 24×7 厂商支持、要企业特性（MMS/审计日志/静态加密/CMEK）——这些 Atlas Enterprise 卖的是责任转移。其余场景：数据越大、节点越多、备份越频繁，四张计费表叠出来的数字和你 $103-180/年 的固定账单之间差距越大——把这一行搬进自托管盒子。

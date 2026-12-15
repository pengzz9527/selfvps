---
title: "$5,852/年 → ~$370/年：VPS 自托管 Sentry 开源错误监控，替代 Sentry SaaS PAYG 计费，「超额即丢数据」直接不存在"
date: 2026-12-15T10:20:00+08:00
lastmod: 2026-12-15T10:20:00+08:00
slug: vps-sentry-selfhosted-error-tracking-alternative
tags:
  - "sentry"
  - "error-monitoring"
  - "tracing"
  - "clickhouse"
  - "kafka"
  - "selfhosted"
  - "docker"
draft: false
image: /images/posts/vps-sentry-selfhosted-error-tracking-alternative/featured.png
description: Sentry（服务端 AGPL-3.0，全部官方 SDK MIT，GitHub 33k+ stars）在 16GB VPS 上 $0 许可替代 Sentry SaaS Team：一个 10 人团队（5 后端 + 2 移动 + 3 前端，30 万 errors + 2 亿 spans + 2k 会话回放 + 10GB 日志/月）按 2026-11 牌价 = $487.70/月 = $5,852/年（$26 基础 + PAYG 超额：errors 超 25 万条 $61.89、spans 1.95 亿 × $2/百万 $390、回放 1,950 × $0.00375 $7.31、日志 5GB × $0.50 $2.50；超额预算耗尽后 SaaS 直接丢弃新数据，监控静默）。自托管 OVH Advance VPS-4（8C/16G）≈ $324/年 + R2 备份 ≈ $370/年，省 94%。30 分钟部署：钉 getsentry/self-hosted 26.11.0（ClickHouse 钉 26.8.36.3），./install.sh + docker compose up --wait（Relay → Kafka → Snuba 消费者 → ClickHouse + Postgres + Redis + SeaweedFS + Symbolicator，端口 9000），Caddy ACME 边缘。5 坑（8GB 是死局、16GB 硬底线；VPS 无 AVX2 时 CH 26.6+ 官方镜像直接起不来，买机先看 /proc/cpuinfo；单节点无 HA，R2 异地 + 重建剧本必配；「超额丢数据」没了但保留期 × 磁盘还在，SENTRY_EVENT_RETENTION_DAYS=30 砍半；Seer AI 是 SaaS 独占、SAML/SCIM 分档、4 周滚动升级是运维负担）。版本注：钉 26.11.0（2026-11 版）。边界：≤5k errors/月 → Developer 免费档；要 Seer / 99.9 SLA / SOC2 → SaaS Team/Business；「只是想看」不是「依赖它」→ VictoriaMetrics + Loki 足够。
---

# $5,852/年 → ~$370/年：VPS 自托管 Sentry 开源错误监控，替代 Sentry SaaS PAYG 计费，「超额即丢数据」直接不存在

这个系列此前把 [Cal.com](/zh/post/vps-calcom-selfhosted-calendly-alternative/) 的会议调度、[Docmost](/zh/post/vps-docmost-selfhosted-confluence-notion-alternative/) 的团队 Wiki、[OpenProject](/zh/post/vps-openproject-selfhosted-asana-monday-alternative/) 的项目管理、[vLLM](/zh/post/vps-vllm-selfhosted-llm-inference-api/) 的本地推理、[Chatwoot](/zh/post/vps-chatwoot-selfhosted-zendesk-intercom-alternative/) 的客户支持、[AnythingLLM](/zh/post/vps-anythingllm-selfhosted-glean-alternative/) 的企业检索、[Documenso](/zh/post/vps-documenso-selfhosted-docusign-alternative/) 的电子签名、[Mattermost](/zh/post/vps-mattermost-selfhosted-slack-alternative/) 的团队 IM、[Appsmith](/zh/post/vps-appsmith-selfhosted-retool-alternative/) 的内部工具、[Twenty](/zh/post/vps-twenty-selfhosted-crm-alternative/) 的 CRM、[Airbyte](/zh/post/vps-airbyte-selfhosted-fivetran-alternative/) 的数据同步全部搬到了自有机房。还有一张账单藏在开发团队里，它平时「最隐形」、出事时「最要命」——**错误监控与分布式追踪（APM-lite）**，而它的计价方式比按席位更会抽税。

这张账单有三个隐性抽税点：

1. **PAYG（pay-as-you-go）超额计费，且量越大单价越贵的是你**：Team 档 $26/月看着便宜，但只含 5 万 errors + 5M spans + 50 条会话回放 + 5GB 日志；超出部分 errors 按 $0.0003625/条 起、spans 按 $2/百万 起收，流量一涨账单就涨，而且**免费/低配档超额后不是涨价，是直接丢数据**——SaaS 的文档原话：预算耗尽后新数据被 drop，监控静默到下个计费周期；
2. **你的错误 payload 全过供应商云**：堆栈、面包屑、环境变量、会话回放帧——里面常夹着 token、客户手机号、内部服务名。错误监控是所有 SaaS 里数据最敏感的一类，数据主权边界在 Sentry 的机房，不在你的；
3. **免费档（Developer）只有 1 个用户 + 5k errors**：团队第 2 个人进来就得整体升 Team，而 Team 的超额单价（$2/百万 spans）在流量增长期比「买一台 VPS」贵一个数量级。

今天把错误监控也搬上 VPS：**Sentry——开源的错误监控 + 追踪 + 会话回放平台（服务端 AGPL-3.0、全部官方 SDK 是 MIT，GitHub 33k+ stars），16GB 机器、$0 许可、PAYG 概念直接消失，数据丢不丢只取决于你的磁盘。**

## 一、算账：一个 10 人团队在 Sentry SaaS 上花多少

先讲 2026 年的牌价（Sentry 定价页，2026-11-18 读取）：2025 年起 Sentry 把「按席位」改成了**按团队包月 + 超额 PAYG**——Team $26/月（年付，月付 $29）用户数不限，Business $80/月（年付，月付 $89）。每个付费档含「基线量」：

| 档位 | 价格（年付） | 含量/月 | 超额后行为 |
| --- | --- | --- | --- |
| Developer | $0 | 5k errors、5M spans、50 回放、5GB 日志、1 cron + 1 uptime 探针；lookback 30 天 | **无 PAYG，直接丢数据** |
| Team | $26/月 | 50k errors、5M spans、50 回放、5GB 日志、5GB metrics、20 个 metric 探针；lookback 90 天 | 预留量 + PAYG 预算耗尽后**丢数据** |
| Business | $80/月 | 同 Team + 无限自定义看板、SAML + SCIM（另计价）、1,000 个 metric 探针 | 超额单价约为 Team 的 2-3 倍 |
| Enterprise | 销售报价 | 定制量 | 定制 |

Team 档 PAYG 超额单价（2026-11，按事件计）：errors 50k-100k 段 $0.0003625/条、100k-500k 段 $0.0002188/条、500k-10M 段 $0.0001875/条；spans $0.000002/条（即 $2/百万）；回放 $0.00375/条（50-5k 段）；日志与 metrics $0.50/GB；Seer（AI 调试 agent）$40/贡献者另算。

一个常见的中小开发团队：10 名工程师，5 个后端服务 + 2 个移动端 App + 3 个前端，全量开 tracing（10% 采样），月流量 30 万 errors、2 亿 spans、2k 会话回放、10GB 日志：

| 项 | 含量 | 超额量 | 月费 |
| --- | --- | --- | --- |
| 基础（Team 年付） | — | — | $26.00 |
| Errors | 50k | 250k（50k × $0.0003625 + 200k × $0.0002188） | $61.89 |
| Spans | 5M | 195M × $2/百万 | $390.00 |
| 会话回放 | 50 | 1,950 × $0.00375 | $7.31 |
| 日志 | 5GB | 5GB × $0.50 | $2.50 |
| **合计** | | | **$487.70/月 = $5,852/年** |

注意两个反直觉细节：

- **spans 是账单大头（$390/月，占 80%）**：tracing 一开全量，spans 量级比 errors 高三个数量级，「含 5M spans」基本等于没含。流量翻倍 = spans 月费翻倍，而 VPS 账单纹丝不动；
- **丢数据是设计行为不是 bug**：SaaS 的超额逻辑是「含量 + 预留 + PAYG 预算 → 耗尽 → drop」。你的生产错误监控在你最忙、流量最大的那个月静默——这恰恰是监控存在的意义反着来的时刻。

自托管口径：

```
OVH Advance VPS-4（8 vCPU / 16GB / 160GB SSD，≈ $27/月）≈ $324/年
+ R2 备份（Postgres dump + ClickHouse parts + SeaweedFS 附件）≈ $10/年
+ 域名摊销 ≈ $10/年
= 一年 $370 上下
+ license $0（AGPL-3.0 自用，内部监控无任何计费）——PAYG 与丢数据概念直接不存在
```

**Sentry SaaS Team $5,852/年 → 自托管 ~$370/年，省 94%。** 而且边际成本逻辑成立：spans 涨到 2 亿/月、20 亿/月，VPS 上只是磁盘涨（ClickHouse 列式压缩，spans 压缩比通常 10-20×），不是单价表涨。这台 16GB VPS 如果同时跑着 [VictoriaMetrics](/zh/post/vps-victoriametrics-selfhosted-metrics-store/) 或 [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/)，Sentry 是同一张机器的增量业务。

## 二、Sentry 是什么，能不能替代

[Sentry](https://sentry.io) 定位是「error monitoring, performance, and user feedback」：

- **事件模型**：SDK 抓异常 → 堆栈聚合（fingerprint）→ 按 issue 聚合（新 issue 告警、已有 issue 计数 + 最近用户）；全平台 SDK（JS/Python/Go/Java/Ruby/Rust/Flutter/React Native/.NET 等 20+ 语言）都是 **MIT 许可**，换 DSN 即迁，零代码改动；
- **分布式追踪（OpenTelemetry 对齐）**：spans 按 trace 聚合，看瀑布图、慢请求分布、release 健康度；
- **会话回放（Replay）**：Web 端用户操作录屏级回放，定位「用户说复现不了」的那类 bug；
- **自托管架构**：Relay（Rust 摄取网关）→ Kafka → Snuba 消费者（Rust）→ **ClickHouse**（事件/span 列式存储）；Postgres + PgBouncer（项目/组织/issue 元数据）；Redis（缓存 + 限流）；Symbolicator（符号解析）；SeaweedFS（S3 兼容，存附件与 profile 桶）——**全组件 OSS，docker compose 一把起**；
- **数据保留**：`SENTRY_EVENT_RETENTION_DAYS` 自定（默认 90 天；SaaS 免费档 30 天、付费档 90 天 + Business 才有采样延长保留）。

**许可证是本篇重点，商业用户必读**：Sentry 服务端是 **AGPL-3.0**，SDK 是 MIT。AGPL 的实际约束只有一条与「托管 SaaS 业务」相关——**不得把 Sentry 本身作为竞争性托管服务对外售卖**（想做「Sentry 云」要买 Sentry 的商业许可）。自用、给内部监控用、跑在自己的 VPS/K8s 上完全没问题，没有传染性。这与 Airbyte（ELv2）的约束口径一致：内部使用零摩擦。

资源口径（官方 self-hosted 文档 2026）：最低 **4 vCPU / 16GB RAM + 16GB swap / 20GB 磁盘**，推荐 32GB；Docker Compose v2；x86-64 主机上 ClickHouse 26.6+ 官方镜像**必须**跑在支持 x86-64-v3（含 AVX2）的 CPU 上。注意：这是全系列里第二重的应用（仅次于 Airbyte 的 kind-in-docker），绝大多数帖子跑 2C4G，Sentry 必须上 16GB，原因见第五节坑 1。

版本/价格档位对照（2026，Sentry 定价页 + 官方 self-hosted 文档口径）：

| 档位 | 价格 | 关键特征 |
| --- | --- | --- |
| **Sentry 自托管（AGPL）** | $0 | 全功能 OSS（错误/追踪/回放/符号化/指标），自己运维，无 PAYG、无丢数据 |
| Sentry SaaS Developer | $0 | 1 用户、5k errors/月、30 天 lookback，**超额直接丢** |
| Sentry SaaS Team | $26/月（年付） | 用户不限、50k errors + 5M spans 含量，超出 PAYG，预算耗尽丢数据 |
| Sentry SaaS Business | $80/月（年付） | SAML + SCIM、1,000 metric 探针、超额单价 2-3× Team |
| Sentry SaaS Enterprise | 销售报价 | 定制量、TAM |

判断一句话：**错误监控 + tracing 的标准场景（几十个项目、百万到亿级 spans）自托管全够且无 PAYG；团队要 Seer AI 自动定位（SaaS 独占）、99.9 SLA、SOC2 报告、供应商 on-call，上 SaaS Team/Business——而不是被 PAYG 单价抽税。**

## 三、30 分钟部署：16GB VPS + self-hosted 26.11.0

### 3.1 机器准备

OVH Advance VPS-4（8 vCPU / 16GB / 160GB，≈$27/月）或同档 16GB 机器（Hetzner CCX13 等）。**买机前一条命令：`grep -o avx2 /proc/cpuinfo | head -1`**——无 AVX2（老代 Xeon E5-26xx v1/v2、部分共享 vCPU 套餐）的机器 ClickHouse 官方镜像起不来（坑 2）。目录 `/opt/self-hosted`，磁盘 20GB 起步装镜像与数据（高流量 90 天保留需要 100GB+，见坑 3）。**这台机器不要再跑别的大应用**——16GB 是全系列的硬底线，没有余量。

### 3.2 安装（钉版本 26.11.0）

```bash
git clone --depth 1 --branch 26.11.0 https://github.com/getsentry/self-hosted /opt/self-hosted
cd /opt/self-hosted
./install.sh                        # 生成 .env（随机 secret key + 超管口令），构建镜像 ~15-30 分钟
docker compose up --wait            # 全部服务 healthcheck 通过才返回
# 浏览器打开 http://127.0.0.1:9000
```

首次登录 → 创建 organization → add project（选 platform：JavaScript / Python / Android / iOS …）→ 拿到项目 DSN。

### 3.3 回环反代（Caddy 边缘，本系列标准）

前端走内网 nginx 的 **9000** 端口。生产口径绑回环 + Caddy ACME 自动证书：

```
sentry.example.com {
    reverse_proxy 127.0.0.1:9000
}
```

SDK 侧零改动：`SENTRY_DSN=https://<public key>@sentry.example.com/<project-id>`，SDK 协议与 SaaS 完全一致（Relay 就是 SaaS 同款摄取层）。移动端的 symbolication（DSYM / proguard map）照旧走 SDK 上传端点，符号文件存进 SeaweedFS。

### 3.4 16GB 调优（必须做两件）

**16GB swap**（官方明写 16GB + 16GB swap 是最低口径，Kafka/ClickHouse 尖峰吃 swap 比 OOM 好）：

```bash
fallocate -l 16G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

**保留期砍半**（20GB 磁盘只够装系统，90 天高流量会撑爆）：`.env` 里 `SENTRY_EVENT_RETENTION_DAYS=30`，30 天换 2/3 磁盘，错误数据 30 天后物理清除；要 90 天就换 100GB+ 盘或把冷数据落 [R2](/zh/post/cloudflare-r2-zero-egress/)。

## 四、监控 + 备份三件套

监控自己监控（本系列口径：监控系统的探活交给 Uptime Kuma，不用 Sentry 监控 Sentry 形成循环依赖）：

**三告警**：

| 告警 | 规则 |
| --- | --- |
| Kuma HTTP | `https://sentry.example.com/` == 200，连续 2 次失败报警（9000 nginx 活着 ≠ 全栈活着，`/api/health` 更准） |
| 磁盘 | `/opt/self-hosted/data`（ClickHouse parts + SeaweedFS）>80% critical（保留期 × spans 量是最大变量，涨起来比直觉快） |
| Healthchecks 死信 | 每日备份 job 跑完 ping 一次，26h 未 ping 报警（备份挂 ≠ 平台挂，必须独立死信） |

**夜间备份**（restic → R2，$0 出口。Postgres 是命：项目、DSN、issue 元数据全在；ClickHouse 是事件本体；SeaweedFS 是附件与符号文件）：

```bash
# Postgres（元数据）
docker compose -f /opt/self-hosted/docker-compose.yml exec postgres \
  pg_dump -Fc -U postgres sentry > /opt/self-hosted-backup/pg_$(date +%Y%m%d).dump
# ClickHouse 数据目录 + SeaweedFS（parts 目录追加式写入，文件级备份基本安全；严格场景换 clickhouse-backup 工具做逻辑快照）
restic backup /opt/self-hosted-backup /opt/self-hosted/data/clickhouse /opt/self-hosted/data/seaweedfs
```

**月度恢复演练**（干净 16GB 机器）：`./install.sh` 重装 → `pg_restore` 灌回元数据 → restic 恢复 CH/SeaweedFS → `docker compose up` → 发一条测试事件 → UI 里确认聚合与 DSN 正常。单节点无 HA（坑 4），这套剧本就是你的 HA。

## 五、五个坑

1. **8GB 是死局，16GB 是硬底线，官方推荐 32GB**：Relay + Kafka + ClickHouse + Snuba + Postgres + Redis + Memcached + Symbolicator + SeaweedFS 全常驻，idle 就 6-8GB，一次错误尖峰（发版事故）Kafka/CH 同时吃内存——8GB 机器的表现是「装完很稳，第一次事故 OOM kill → 消费者断档 → 错误静默丢失」。这是全系列第二重的应用，升档前先读这一条；预算够直接上 32GB，CH 查询延迟会舒服一个量级。
2. **没有 AVX2 的 VPS，ClickHouse 直接起不来**：ClickHouse 26.6+ 官方镜像硬性要求 x86-64-v3（含 AVX2）指令集，老代 Xeon E5-26xx v1/v2、部分共享型 vCPU 是 v2 指令集——容器一启动就 crash。买机/迁移前 `grep -o avx2 /proc/cpuinfo` 一秒确认；ARM64 机器（Ryzen 嵌入式、Apple Silicon 自研）要设 `DOCKER_PLATFORM=linux/arm64` 重编镜像。
3. **「超额丢数据」没了，保留期 × 磁盘还在**：自托管消灭的是 PAYG 单价表，2 亿 spans/月 × 90 天 ≈ ClickHouse 压缩后 50-100GB（压缩比 10-20×，随 span 属性多少浮动），20GB 基础盘只够「装完 + 低流量 90 天」。对策：`SENTRY_EVENT_RETENTION_DAYS=30` 砍半、tracing 采样率从 10% 降到 2%（spans 量级同降）、盘按 `日 spans 量 × 保留天数` 规划；官方文档的磁盘判据是 `iowait` 超过 CPU 时间 10% 就是磁盘跟不上了。
4. **单节点 = 无 HA，异地备份 + 重建剧本必配**：Kafka/ClickHouse/Postgres 全部单节点，官方文档明说「不指导如何扩集群」。VPS 挂 = 全团队监控失明数小时——唯一正解是 R2 异地备份（第四节）+ 30 分钟重建剧本（install.sh 幂等 + pg_restore + restic 恢复）。监控自己挂这件事，用 [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/) 从外部探活 + [Healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 死信兜底。
5. **功能差距 + 升级节奏**：Seer AI 调试 agent（自动读堆栈给修复建议，$40/贡献者）是 SaaS 独占；SAML/SCIM 属 Business 档特性（自托管 SAML 可用但 SCIM 无）；4 周滚动版本（26.11 → 下一轮）升级 = 切 tag + `./upgrade.sh` + 数据库迁移窗口，节假日前不升级。团队如果重度依赖 AI 定位 → 保留一个 SaaS Developer 免费账号当 fallback，双 DSN 分流。

## 六、版本注

钉 **26.11.0**（2026-11 版，ClickHouse 基座钉 26.8.36.3，要求 Docker Compose v2 + x86-64-v3 CPU）；升级 = 备份 PG/CH → `git fetch --tags` 切新 tag → `./upgrade.sh`；上一版 tag 留 7 天可回滚。发布节奏 4 周一轮，升级前先看 GitHub releases 的 changelog（Snuba/ClickHouse schema 变更是主要风险点），有 breaking change 就跳一个周期再动。

## 七、边界：什么时候留在 SaaS

- **≤5k errors/月、1-2 名开发** → Sentry Developer 免费档就够（含 5M spans、30 天 lookback），养一台 16GB VPS 的钱比 SaaS 贵——和 Fivetran Free 的逻辑一样，量不够就不搬；
- **要 Seer AI 调试 / 99.9 SLA / SOC2 审计 / 供应商 on-call** → SaaS Team/Business，或自托管 + SaaS 双轨（fallback 账号）——自托管省的是 PAYG 与数据主权，买不回 SLA；
- **流量大但团队 <3 人运维、VPS 无法 7×24 看护** → 自托管的省只有「钱」的一半，另外一半是运维负担（升级、CH 调参、单节点故障），算总账再决定；
- **「只是想看」而不是「依赖它」**（不接告警、不看 release 健康、不做值守联动）→ 更轻的组合够了：[VictoriaMetrics](/zh/post/vps-victoriametrics-selfhosted-metrics-store/)（指标）+ [Loki](/zh/post/loki-promtail-grafana-log-aggregation/)（日志）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/)（探活），2C4G 全跑下；错误监控真要依赖了，再搬 Sentry。

错误监控是「数据最敏感、账单最会涨」的那一类 SaaS——PAYG 单价表每次收紧都说明它比按席位更会抽税。搬回自己机房的收益：$5,852 → $370，加上堆栈、面包屑、回放帧再也没进过别人的机房。

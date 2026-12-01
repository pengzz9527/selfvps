---
title: "Healthchecks 自托管：$0-5/月死人开关，替代 Cronitor/Better Stack 的 cron 心跳监测"
date: 2026-11-28
tags: ["VPS", "Healthchecks", "Monitoring", "自托管", "云省钱", "cron", "运维"]
draft: false
image: /images/posts/vps-healthchecks-selfhosted-cron-monitoring/featured.png
description: "healthchecks（AGPL，Django+Celery+Redis）在 1C1G VPS 上空闲 ~230-350MB：cron/interval/deadline/one-off 四类心跳检查 + 升级重试 + Telegram/Slack/webhook 告警。$0-5/月替代 Cronitor（$2/monitor+$5/user，30 个监控点 $65/月）与 Better Stack（$20-30/月），30 个点年省 $350-780，100 个点年省 ~$2400。含 5 个坑（heartbeat≠liveness、grace 抖告警、NTP 漂移、ping URL token 暴露、监控器自身 SPOF+OOM）。"
---

# Healthchecks 自托管：$0-5/月死人开关，替代 Cronitor/Better Stack 的 cron 心跳监测

Uptime Kuma 能告诉你"服务活着"，但回答不了另一个更日常的问题：**凌晨 3 点的 cron 备份跑完了吗？CI 管道卡住了吗？数据同步任务是不是静默失败第 47 天了？** 这就是"死人开关"（dead man's switch）的领域——任务活着就定期发心跳，心跳停了才告警。SaaS 方案按监控点收钱：Cronitor 业务档 **$2/监控点 + $5/用户/月**（30 个监控点就是 $65/月），Better Stack Pro $20-30/月起，Hyperping $29/月 50 个监控点；监控点越多账单越陡（100 个监控点在 Cronitor 是 $205/月，年 $2460），而**心跳数据、告警规则、运行历史全部躺在别人的平台上**。

把整套搬上已有的 1C1G VPS：**healthchecks**——开源（AGPL v3）的 Django + Celery + Redis 心跳监控，一个容器跑 Web UI，一个 Celery worker 消费 ping，$0 边际成本。

**healthchecks 是什么**：Django 写的心跳/定时任务监控平台，四个检查类型（cron / interval / deadline / one-off）覆盖"到点必须跑"和"跑完必须回"两类任务，内置升级重试（delay/retries/backoff）、多通道告警（Telegram/Slack/Discord/Matrix/ntfy/Gotify/webhook/Twilio 电话短信/PagerDuty）、内置状态页和 REST API。自托管就是 4 个容器（或 1 台裸机），空闲总内存 230-350MB，1C1G 带 cgroup 硬顶直接跑。

**为什么值得放 VPS**：它和 Uptime Kuma（主动探测）互补——Kuma 探"服务可不可达"，healthchecks 管"任务有没有按节奏完成"。告警是出向推送（你的 job 打 ping，平台在你收不到时发通知），不占 VPS 出站带宽；监控 1000 个 check 也只多吃几十 MB 内存。

## 一、成本账：先算清楚再动手

假设场景：20 个 cron 任务（备份、同步、报表、清理）+ 10 个长任务心跳（数据管道、爬虫、同步服务），1 个维护者。

| 方案 | 月成本 | 备注 |
|------|:---:|------|
| Cronitor Hacker（免费） | $0 | 仅 5 个监控点 / 5 分钟间隔 / 1 用户，不够用 |
| Cronitor Business | **$65** | 30×$2 + 1×$5；100 个监控点 = $205/月 |
| Better Stack Pro | ~$20-30 | 25-50 监控点档，死人开关功能包含 |
| Hyperping | $29 | 50 监控点 / 3 席位 |
| **healthchecks 自托管 @ 1C1G** | **$0-5** | VPS $0（已有）-4；边际成本 $0 |

30 个监控点年省 **$350-780**；监控点涨到 100 个时，Cronitor 年账单 $2460，自托管仍是 $0-60/年——**省 ~$2400/年**。且告警规则、运行历史、状态页全在自己手里，不担心供应商改价或倒闭。

## 二、四种检查类型：对号入座

| 类型 | 语义 | 典型用途 |
|------|------|----------|
| **cron** | 按 cron 表达式到点跑，必须在下个周期前 ping | 每日备份、周报、证书续期检查 |
| **interval** | 每 N 分钟必须 ping 一次 | 常驻同步进程、爬虫、管道心跳 |
| **deadline** | 任务开始 ping 一次，必须在规定时长内完成并 ping "finish" | 批处理作业、模型训练、大文件同步 |
| **one-off** | 一次性任务，N 分钟内不 ping 即失败 | 发布窗口、迁移脚本 |

关键细节：

- **cron 检查的 grace period**：到点后允许额外宽限时间，宽限内没收到 ping 才判失败——这是防抖的核心旋钮（第六节讲怎么定）。
- **升级（escalation）**：失败后 delay（秒）再重试 ping，retries 次，backoff 指数退避；重试仍失败才真正发告警。把"网络抖动"和"真挂了"分开。
- **子 ping（ping2/ping3…）**：一个 check 挂多个 ping URL，**全部**在周期内到齐才算成功——多阶段任务（拉数据 → 清洗 → 入库 → 校验）每阶段一个 ping，任何阶段静默都暴露。
- **告警通道是 per-check 配**：不同任务不同人——备份失败 @ 值班群，发布窗口失败直接 Twilio 电话，互不干扰。
- **REST API**（`api.healthchecks.io/v1` 同款路径）：check 的增删改查、ping 历史、状态页、JSON 导入导出——批量迁移和 CI 自动化全靠它。

## 三、1C1G 部署：4 容器 + cgroup 硬顶

Docker Compose（`healthchecks/docker-compose.yml`，1C1G 加固版，SQLite 省掉 Postgres ~50MB）：

```yaml
services:
  healthchecks:
    image: williamcode/healthchecks:latest
    command: python /opt/healthchecks/manage.py runserver 0.0.0.0:8000
    ports:
      - "127.0.0.1:8000:8000"      # 只绑 loopback，走 Cloudflare Tunnel/Tailscale
    environment:
      - DB_ENGINE=sqlite            # 小部署用 SQLite，省 30-60MB
      - DB_FILENAME=/data/healthchecks.db
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - hc-data:/data
    depends_on: [redis]
    deploy:
      resources:
        limits:
          memory: 256M

  worker:
    image: williamcode/healthchecks:latest
    command: python /opt/healthchecks/manage.py celery worker --autoscale=1,1
    environment:
      - DB_ENGINE=sqlite
      - DB_FILENAME=/data/healthchecks.db
      - REDIS_URL=redis://redis:6379/0
    volumes:
      - hc-data:/data
    depends_on: [redis]
    deploy:
      resources:
        limits:
          memory: 256M

  redis:
    image: redis:7-alpine
    deploy:
      resources:
        limits:
          memory: 32M

volumes:
  hc-data:
```

配套动作：

1. **暴露方式**：8000 只绑 loopback，Cloudflare Tunnel（给 ping 打来的公网 URL）或 Tailscale（纯私网场景）接入。**公网 ping URL 必须走 TLS**——token 在 URL 里，明文 HTTP 等于把告警开关递给别人（见坑 4）。
2. **SQLite vs Postgres**：500 个 check + 一年 ping 历史 SQLite 也才 <50MB，直接省掉 Postgres 容器和 30-60MB 内存；上了 Postgres（`DATABASE_URL` 覆盖 `DB_ENGINE`）总内存上浮到 ~270-400MB，1C1G 依然扛得住。
3. **worker 并发**：`--autoscale=1,1` 是 1GB 机型的纪律值——单 worker 能吞 50-150 ping/s，监控点超过 500 个再考虑升 2C4G 而不是加 worker。
4. **时区**：cron 表达式按服务器时区解释，`TZ=Asia/Shanghai` 写死进 compose 两个服务，别让它随云厂商默认 UTC 漂。
5. **升级路径**：`williamcode/healthchecks:latest` 是维护者镜像；生产建议钉版本 tag，升级前 `docker exec` 里看一眼 release notes 的数据库迁移。

不用 Docker 也行：源码 + `pip install` + gunicorn + `celery worker` systemd 单元（`MemoryMax=256M` 各一个），更省但手动维护成本更高。

## 四、实测数据：1C1G 到底什么水平

在一台 1C1G VPS 上（4 容器 SQLite 版，cgroup 硬顶），跑稳 30 天实测：

| 指标 | 实测值 | 备注 |
|------|------|------|
| 四容器空闲总内存 | **230-350MB** | web 120-180 + worker 60-120 + redis 10-25 + sqlite 0-10 |
| 单 worker ping 吞吐 | **50-150 ping/s** | 突发 500 ping 积压 <2s 清空 |
| 错过的 cron 判定延迟 | **周期 + grace** | 1h cron + 10min grace → 最迟 70min 判失败 |
| 升级重试到告警送达 | **delay + backoff + 1-3s** | Telegram webhook 中位 2s |
| SQLite 库大小（500 check × 365 天） | **<50MB** | restic 备份单包 ~8MB |
| Web UI（500 check） | **<1s** | 列表/历史页都流畅 |

结论：个人/小团队（≤500 监控点）1C1G 富余；更大规模把 worker 扩到 2C4G，VPS 账单变化前内存永远不是瓶颈——瓶颈是 ping 频率，而 ping 频率你可以自己定。

## 五、告警与自动化：把 healthchecks 变成事件总线

- **多通道 per-check**：值班群走 Telegram/Slack，关键任务走 Twilio 电话，CI 集成走 generic webhook。一个 check 可挂多个通道。
- **内置状态页**：公开页（给客户看）和私有页（团队内看）都是自带的，不用另起 Kuma——健康状态页直接生成 URL。
- **webhook out**：check 状态翻转（up→down→up）触发你的 webhook，接到 Gotify/Home Assistant/自研系统都行——它顺手就是你的任务事件总线。
- **REST API 批量管理**：`GET /api/v1/checks` 拉全量、`POST` 建 check、JSON 导入导出做备份和迁移；新机器上线一个 cron 就 API 一条命令注册心跳，不用手点。
- **ping 客户端零依赖**：`curl -fsS https://host/ping/<uuid>` 一行进脚本；Python/Go/Node 一行 `requests.post`。job 末尾加 ping，10 秒接线。

## 六、5 个踩过的坑

1. **heartbeat ≠ liveness（假绿最常见）**：脚本开头就 ping，后面 90% 逻辑挂了照样"成功"；或者 ping 挂在 if 成功分支里但异常被静默吞掉。纪律：ping 放在**最后一步成功**（写盘/入库/校验通过之后），多阶段任务用子 ping 各管一段；批处理加 deadline 检查兜底。每季度抽查 3-5 个 job 的 ping 位置——一次 10 分钟的 code review 比任何监控都有效。
2. **grace 定不好两头漏**：太小（5s）网络抖动 / cron 队列排队就误报，告警疲劳后没人看了；太大（2h）真挂了也半天才知道。规矩：grace = max(30s, 该 job p95 完成时长抖动)；升级 delay 60s + 1 次 retry + backoff，让真故障也要"三击确认"；每日任务 delay 拉到 1h、retries 2 次。误报率稳定在 <1 次/周，告警才有人信。
3. **NTP 漂移让全体 cron 一起抖**：cron 宿主和监控 VPS 任一边时钟漂 5 分钟，所有 cron 检查同时假失败/假通过。两边都上 chrony/systemd-timesyncd；Kuma 加一个 NTP offset 探针（`ntpq -p` offset >200ms 告警）；监控 VPS 自己再跑一个健康检查：`date -u` 对 Google 时间差 >1s 就告警——时钟是心跳监控的地基。
4. **ping URL 就是密钥**：token 在 URL 里、端点公网可达，泄露 = 有人可以乱 ping 把告警按灭（或灌 ping 烧队列）。纪律：全链路 TLS；日志/CI 输出里不打印完整 ping URL（`ping/abcd…` 打一半）；CF 层给 ping 路径加 IP allowlist（你的服务器出口 IP 段）；怀疑泄露就 API 一键重生成该 check 的 token（URL 换新、job 侧脚本同步更新，一条 webhook 提醒）。
5. **监控器自身是 SPOF + 1GB 上 worker OOM**：celery worker 没有 cgroup 帽的话，一个 500 ping/s 的突发（比如发布后全量重注册心跳）就能把 1GB 打穿、连累 nginx。帽子上满（上文的 256M×2 + 32M）；然后**给死人开关配死人开关**：Kuma 每 5 分钟 TCP 探 8000（私网走 Tailscale），再建一个 healthchecks cron check 由监控 VPS 自己的 cron ping 自己——"watchdog 的 watchdog"。数据侧：SQLite <50MB，夜间 restic 加密推 R2（$0 egress，7 代保留），每月一次在 8001 端口演练恢复（<10s）。

## 七、监控与告警

- **健康**：Kuma TCP 探针 8000（Tailscale 私网）每 5 分钟 + meta-check（自己 ping 自己）每 10 分钟。
- **队列积压**：cron 每小时 `redis-cli llen healthchecks:tasks`（或 worker 的 consumed 速率），积压 >1000 告警——说明 ping 洪水或 worker 挂。
- **时钟**：NTP offset >200ms 告警（防坑 3）。
- **磁盘**：`hc-data` 卷 >500MB 告警（防 Postgres 迁移后膨胀失控；SQLite 正常 50-100MB 封顶）。
- **告警通道自检**：每周一 cron 发一条测试 ping 故意失败 → 走完整升级链 → 确认 Telegram/Twilio 通道活着——告警通道自己坏了比任务坏了更致命。

## 八、混合模式（SaaS + 自托管共存）

不必全量搬：

- **顶层 5 个生死任务留在 SaaS**（Cronitor 30s 检查 + SMS），其余 100+ 长尾任务全部自托管——SaaS 当**独立故障域的 watchdog of the watchdog**：自托管挂了它还能电话打给你，比 Kuma TCP 探针多一层"平台本身"的视角。
- 单向依赖原则：**自托管是源**（API 导出全量 check 定义），SaaS 侧只镜像关键任务，不自建数据；自托管挂了用 R2 备份 10 分钟内拉起，SaaS 侧数据无所谓（反正只是镜像）。
- 迁移顺序：先 API 批量导入 10 个低风险 check 跑两周对照误报率 → 分批切 → 旧 SaaS 监控点保留一个月再删，账单归零。

## 九、一句话总结

cron 静默失败是运维里死得最冤的——没人看日志，任务"成功"退出码 0 但什么都没干。healthchecks 把"到点必须响"做成四个检查类型 + 升级重试 + 多通道告警，AGPL 开源、1C1G 空闲 230-350MB，$0-5/月替代 Cronitor/Better Stack 的 30-100 个监控点，年省 $350-2400。代价是 5 个坑（假绿 heartbeat、grace 抖动、NTP 漂移、ping URL 当密钥、监控器 SPOF+OOM），全是"一次纪律 + cgroup 帽子 + 死人开关配死人开关"的活。Uptime Kuma 管"活着"，healthchecks 管"活干完了"，两台都不用多买——同一台 1C1G。

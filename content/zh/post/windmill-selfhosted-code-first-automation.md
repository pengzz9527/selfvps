---
title: "Zapier 太贵、n8n 太重？Windmill 代码优先自动化平台 30 分钟上 1C1G VPS"
date: 2026-11-29
tags: ["VPS", "Windmill", "工作流自动化", "自托管", "云省钱", "DevOps", "PostgreSQL"]
draft: false
image: /images/posts/windmill-selfhosted-code-first-automation/featured.png
description: "Windmill 把脚本变 webhook、定时任务、内部应用和 AI Agent，Rust 核心 + Postgres 存状态与队列（无需 Redis），1C1G VPS 压到 ~550MB 闲时内存。替代 Zapier（$20-70/月）/ Make / n8n 云版 / Retool，$0-4/月，年省 $360-1800。含 1C1G cgroup 限额、队列深度告警、5 个坑与混合模式。"
---

# Zapier 太贵、n8n 太重？Windmill 代码优先自动化平台 30 分钟上 1C1G VPS

团队里的自动化需求通常是三块：**定时任务**（每天 9 点拉数据、周五清日志）、**事件驱动**（Webhook → 转发 → 调 API）、**内部小工具**（一个表单收数据、一个按钮批量改配置）。Zapier/Make 前两者很强，但按"任务数"计费——跑 10 万次数据清洗就是天价；n8n 云版不限次数但 $20-70/月起，且节点拖拽对"工程师"是降维打击；Retool 能做内部应用但 $10/人/月起。

**Windmill** 把这三块收进一个平台：代码优先（20+ 语言脚本直接存库里、Git 同步、沙箱执行），脚本可以一键变 scheduled job、webhook、flow（多步骤编排）、app（表单/按钮 UI）甚至 AI Agent。开源社区版自托管**不限量执行**，全部状态放在一个 Postgres 里——**没有 Redis**。

## 一、成本账：先算清楚再动手

场景：小团队（2-5 人）自运维 VPS + 几个 SaaS，每月跑 5k-50k 次自动化任务，另有 2-5 个内部小应用（收表单、批量操作、审批）。

| 方案 | 月成本 | 备注 |
|------|:---:|------|
| Zapier（Team 档） | $69 | 50k tasks/月，超量更贵；按任务计费是大跑量硬伤 |
| Zapier（Professional） | $20 | 2k tasks/月，跑 5k 次直接超档 |
| Make（Pro） | $9-50 | 按 scenario 次数计费，高并发跑批容易爆 |
| n8n 云版（Starter→Pro） | $20-70 | 不限次数但按席位+执行量阶梯涨价 |
| Retool（Team）×5 人 | $50-75 | 内部应用，$10-15/人/月 |
| **Windmill 社区版 @ 现有 1C1G VPS** | **$0-4** | 不限执行次数，3 工作区，50 用户 |

结论：**$0-4/月 替代 $80-145/月的组合拳，年省 $840-1740**；哪怕只替代 Zapier Professional 一档，也是 $240/年起。前提是 VPS 内存压得住（下节解决）。

## 二、Windmill 是什么：架构决定它比 n8n 轻

Windmill（2026-11 版）的官方栈只有 5 类组件，且**没有 Redis**（不少旧教程让你加 Redis，那是错的——Postgres 同时是状态库和任务队列）：

| 组件 | 作用 | 说明 |
|------|------|------|
| `db`（Postgres 18） | 全部状态 + 任务队列 | 唯一有状态的服务；datatable、DuckLake 等库也在这 |
| `windmill_server`（Rust） | API + Web UI，端口 8000 | 无状态，可多副本 HA |
| `windmill_worker` | 跑任务，`MODE=worker` | 多个 worker 通过 Postgres 协调，横向扩展 = 加容器 |
| `windmill_extra`（端口 3000） | 语言服务器 / 多人协作 / 调试器 | 浏览器内编辑器用 |
| `caddy` | 反向代理 | `/ws*` 路由到 extra，其余到 server；还接管 25→2525 邮件触发 |

社区基准（16GB 大机器上全套 8 容器）：**闲时合计 ~633MB**——server 216MB、Postgres 210MB、extra 55MB、普通 worker 各 ~33MB、native worker 39MB、caddy 11MB，CPU 峰值仅 0.35 核。砍到 1C1G 配置后，闲时约 **450-550MB**，可控。

安全模型也值得说一句：任务默认跑在 nsjail + PID 命名空间沙箱里，worker 内存超限的任务被杀（exit 137）但 worker 本身活着——一个坏任务带不垮平台。

## 三、1C1G 内存预算：先改 compose 再 up

官方 compose 默认 **3 个 worker × 2048M + Postgres shm_size=1g**——在 1C1G 上直接 `docker compose up` 等于给内核 OOM killer 发邀请函（被杀的往往是 nginx）。部署前必须改三处：

```yaml
# docker-compose.yml（1C1G 版关键 diff）
db:
  image: postgres:18
  deploy:
    resources:
      limits:
        memory: 384M
  shm_size: 256m            # 官方默认 1g，1G 机器上砍到 256m

windmill_server:
  deploy:
    resources:
      limits:
        memory: 384M

windmill_worker:
  deploy:
    replicas: 1            # 3 → 1
    resources:
      limits:
        memory: 512M       # 2048M → 512M，够单任务 99% 场景
        cpus: "0.75"

windmill_extra:
  deploy:
    resources:
      limits:
        memory: 192M

# windmill_indexer 整段删除（任务历史全文搜索，1C1G 阶段用不上）
# windmill_worker_native 保留但同样加 256M 上限（轻量 native 任务 ~0.1 核/128MB）
```

再给系统兜底（512MB zram 或 1GB swap 文件 + OOM 保护顺序）：

```bash
# 兜底交换：优先 zram，没有就 1G swapfile
fallocate -l 1G /swapfile && chmod 600 /swapfile \
  && mkswap /swapfile && swapon /swapfile
echo -10 > /proc/sys/vm/swappiness   # 尽量不碰 swap，只是最后防线

# OOM 保护顺序（cgroup v2）：保护 db/server，worker 先死
# 容器 cgroup 路径形如 /sys/fs/cgroup/system.slice/docker-<容器ID>.scope
# 用 docker inspect -f '{{.Id}}' <容器名> 取 ID，例如：
#   echo -500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' db)/memory.z
#   echo -500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' windmill_server)/memory.z
#   echo  500 > /sys/fs/cgroup/system.slice/docker-$(docker inspect -f '{{.Id}}' windmill_worker)/memory.z
# 开机生效写进 systemd 单元或 /etc/rc.local
```

预算表：

| 组件 | 上限 | 闲时估计 |
|------|:---:|:---:|
| Postgres 18 | 384M | 150-210M |
| windmill_server | 384M | ~200M |
| worker ×1 + native ×1 | 512M/256M | ~70M |
| extra + caddy | 192M | ~65M |
| **合计** | **~1.3G 上限** | **~450-550M 闲时** |

上限总和超过 1GB 没关系——cgroup 是上限不是预留，实际闲时 ~500MB + zram 兜底就稳了。跑重型任务（大内存跑批）时把单任务上限提到 1G、关掉 native，或走第八节混合模式。

## 四、30 分钟部署

```bash
# 1. 三文件安装（官方命令）
mkdir -p ~/windmill && cd ~/windmill
curl -fsSL -o docker-compose.yml https://raw.githubusercontent.com/windmill-labs/windmill/main/docker-compose.yml
curl -fsSL -o .env https://raw.githubusercontent.com/windmill-labs/windmill/main/.env
curl -fsSL -o Caddyfile https://raw.githubusercontent.com/windmill-labs/windmill/main/Caddyfile

# 2. 改 .env（必改三项）
sed -i 's/changeme/<强随机密码>/' .env
# .env 中：WM_IMAGE=ghcr.io/windmill-labs/windmill:main  ← 生产请钉住具体版本号，别用 main
# 管理账号默认 admin@windmill.dev / changeme ← 进系统第一件事改掉

# 3. 按第三节改 compose（限额 + 删 indexer），然后
docker compose up -d
docker compose ps          # 全绿后浏览器开 https://windmill.你的域名/
```

域名与 TLS 直接复用现有的 Caddy/Traefik 规则，把 80/443 转发到本机 8000 与 3000 即可；注意 `/ws/*`、`/ws_mp/*`、`/ws_debug/*` 三条 WebSocket 路由必须落到 `windmill_extra`（3000）容器，漏了的话浏览器内编辑器和调试器会直接卡死。

## 五、把脚本变成平台：四个能力层

1. **Script（脚本库）**：20+ 语言（Py/JS/Go/Rust/Ruby…）直接写在工作区里，Git 双向同步。`fetch_orders()` 这类函数存成 script，任何 flow、job、app、API 都能引用——替代散落在各处的 cron 脚本 + shell 片段。
2. **Schedule/Webhook（触发层）**：每个 script/flow 一键挂 cron（`0 9 * * *`）或生成 webhook URL。`curl -X POST https://wd.wm/trigger/xxx -d @payload.json` 就是整个集成层，出站流量走 Cloudflare Tunnel 还能顺带省出口费。
3. **Flow（编排层）**：多步骤 + 分支 + 循环 + 人工审批节点（HITL）。"拉数据 → 清洗 → 写库 → 失败告警"四步编排，每步独立重试与超时——这是 n8n 节点拖拽的工程师版。
4. **App（内部工具层）**：表单/按钮/表格 UI 绑定 flow，替代 5 人版 Retool 的 $50/月。App 还能挂到 Slack/网页按钮里，"一键清缓存"、"灰度发布"变成按钮而不是 runbook。

AI 层：脚本里可直接调 LLM，把 LLM 当 flow 的一个工具节点（检索、分类、生成），配合第七节监控，一条 flow 同时管"AI 判断 + 人工兜底"。

## 六、可观测：Postgres 里挖三条告警

队列就在 Postgres 里，监控不用引入新组件——`cron 每 5 分钟` 查库写 Prometheus textfile：

```bash
#!/usr/bin/env bash
# /usr/local/bin/windmill-metrics.sh → metrics/windmill.prom
DB="postgresql://wm:$(cat /root/.wm/dbpass)/db?host=db&dbname=windmill&port=5432"
P="docker exec -i db psql -U wm -d windmill -tAc"

# 1) 队列积压（任务名以版本 \d queue 为准）
BACKLOG=$($P "SELECT count(*) FROM queue;" 2>/dev/null || echo 0)
# 2) 最近 1h 失败任务数
FAILED=$($P "SELECT count(*) FROM job_run WHERE finish_time > now()-interval '1 hour' AND state='failed';" 2>/dev/null || echo 0)
# 3) 磁盘水位（任务日志 + WAL 增长）
DISK=$(df -P / | awk 'NR==2{gsub("%","",$5);print $5}')

cat > /var/lib/prometheus-node-textfile/windmill.prom <<EOF
windmill_queue_backlog $BACKLOG
windmill_jobs_failed_1h $FAILED
windmill_disk_percent $DISK
EOF
```

三条 Prometheus 告警：

```yaml
- alert: WindmillQueueBacklog
  expr: windmill_queue_backlog > 50 for 5m        # 积压 = worker 跟不上，任务在烂尾
- alert: WindmillJobFailures
  expr: increase(windmill_jobs_failed_1h[1h]) > 10 for 10m   # 批量失败，多半是上游 API 挂了
- alert: WindmillDiskPressure
  expr: windmill_disk_percent > 80 for 10m        # WAL + 任务日志会把 40G 盘吃满
```

再加 Uptime Kuma 一条 HTTP 探测 `https://windmill.你的域名/health`（或首页 200），覆盖平台级宕机。

> 表名/字段名（`queue`、`job_run`）随版本演进，部署后先 `docker exec -it db psql` 里 `\d` 核对一遍再进生产。

## 七、预期数字（社区基准折算，非本 VPS 实测）

- 闲时内存 450-550MB（1 worker 配置，社区 8 容器基准 633MB 折算）
- 单 worker 顺序执行：轻任务（HTTP + 解析 + 写库）~10-50ms/步；跑批吞吐 ≈ 任务本身耗时，worker 一次跑一个任务，**加 worker 优先于加内存**
- 队列延迟：worker 在线时 <1-2s（Postgres 轮询拉取）
- 升级窗口：`docker compose pull && up -d` 滚动，Postgres 16→18 必须 `pg_dumpall` 整集群（见坑 3）

## 八、五个坑

1. **默认 compose 直接 up**：3×2048M worker + 1G shm 在 1C1G 上 = OOM 连环杀，被杀的多半是 nginx。永远先改限额再启动。
2. **exit 137 误诊**：worker 内存上限触发的 kill 表现为"任务随机失败、平台正常"，`docker logs` 里是 137。解法：该任务单独提高 memory limit 或拆分任务，而不是全局抬上限（抬了又回到坑 1）。
3. **Postgres 16→18 升级只 dump 一个库**：Windmill 在同一个集群里还放有 datatable、DuckLake、`wm_fork_*` 多个库，RLS 策略挂在**集群级角色**上——单库 dump 会静默丢权限。必须 `pg_dumpall` 整集群迁移。
4. **裸奔暴露公网**：默认账号 `admin@windmill.dev / changeme`，社区版允许 50 用户。公网暴露前先接 SSO/OIDC（Google 即可），App 的 guest 访问设限；Caddyfile 里 25→2525 的邮件触发端口若不用就在防火墙关掉。
5. **拿它当 n8n 用**：Windmill 是代码优先，纯业务同学上手有摩擦，且**Postgres 单点**——DB 挂 = 全平台停。定位要摆正：工程侧（脚本/跑批/CI 触发/内部工具）上 Windmill，纯无代码 SaaS 互连保留 n8n/Make；Postgres 必须进你的 restic 备份链（可复用本站 R2 备份流水线文章）。

## 九、混合模式：两种逃生路线

- **把最重的内存搬出去**：`.env` 里设 `DATABASE_URL` 指向托管 Postgres（RDS/Neon/Cloud SQL），compose 中 `db` 的 `replicas: 0`。1C1G 直接省回 200-350MB，worker 上限可以放开到 1G 跑真跑批——数据库托管费（$5-15/月）仍远低于 Zapier/Retool 组合。
- **横向加 worker**：任务队列在 Postgres 里，加一台 $5/月 的 2C2G VPS 跑 `MODE=worker` 指向同一 DB，吞吐直接翻倍，无需改任何配置——这是"1 worker 1 vCPU"规则最自然的用法。

## 十、一句话总结

Windmill 用 **Rust 核心 + 一个 Postgres（无 Redis）** 把"脚本 → 定时/webhook/flow/内部应用/AI Agent"收进一个开源平台，1C1G VPS 压到 ~500MB 闲时 + 三条 Postgres 告警即可稳跑；社区版**不限执行次数**，替代 Zapier/Make/n8n 云版/Retool 组合拳省 **$360-1800/年**，且队列在数据库里，扩容只是"再加一个 worker 容器"。

> 相关阅读：[n8n 自托管](/post/n8n-ai-automation-workflows/) · [Activepieces 无代码自动化](/post/activepieces-selfhosted-workflow-automation/) · [restic 备份到 R2](/post/vps-restic-automated-backup-s3/) · [Postgres 连接池 Pgbouncer](/post/vps-pgbouncer-postgres-connection-pooling/)

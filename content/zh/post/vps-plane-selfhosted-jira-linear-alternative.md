---
title: "$950-9,800/年 → ~$170/年：VPS 自托管 Plane 开源项目管理，替代 Jira/Linear 按人头税 + 年度档位合同，4C8G 单机覆盖 10-50 人团队冲刺与看板，省 82-98%"
date: 2026-12-27T10:20:00+08:00
lastmod: 2026-12-27T10:20:00+08:00
slug: vps-plane-selfhosted-jira-linear-alternative
tags:
  - "plane"
  - "jira-alternative"
  - "linear-alternative"
  - "project-management"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-plane-selfhosted-jira-linear-alternative/featured.png
description: "Plane（makeplane/plane，AGPL-3.0，~64k stars，开源项目管理套件：Issues + Cycles 冲刺 + Modules 版本模块 + 5 视图 + Pages 文档，官方 Jira/Linear/ClickUp/Asana 导入器）在 4C8G VPS 上 $0 许可替代项目管理 SaaS 按人头税：Jira 2026-12 牌价（Atlassian 官方 2026-12-07 快照，2026-10-13 已涨价 +7.2%：Free $0 但 10 人封顶，Standard $9.70/人/月月付、年付按档位 1-10 人 $950/年、50 人档 $4,850/年，Premium 50 人档 $9,800/年，Enterprise 1000 人 $179,000/年），Linear 2026-12 牌价（linear.app/pricing，2026-12-26 快照：Free 不限成员但 2 teams/250 issues 封顶，Basic $10/人/月年付，Business $16/人/月年付，Enterprise SAML/SCIM 定制）——10 人团队 Jira Standard ≈ $950/年，50 人 Premium ≈ $9,800/年；自托管 = Hetzner 4C8G（~$150/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $170/年全含，省 82-98%。30 分钟部署：官方 setup.sh 一键安装器（Community Edition，9 容器：PG + Redis + MinIO + api + worker + beat-worker + web + space + proxy，官方 2C4G 起 / 8GB 推荐，安装菜单自带 Upgrade/Backup Data）。4 个诚实限制（Community = Cloud Free 档：SSO/SCIM/治理/审计在闭源 Commercial Edition，AGPL 网络 copyleft 改造后对外服务须开源；无官方移动端 App，plane-mobile 仓库已归档，移动 = PWA；worker/beat-worker 任务队列挂掉 = 页面 200 但 webhook/自动化静默堆积，告警必须覆盖 worker 心跳；升级 = Django DB 迁移，钉版本 + 升级前备份 + staging 先演练）。4 条团队路线（官方导入器一键迁 Jira/Linear/ClickUp/Asana 存量数据；GitHub/GitLab webhook 双向同步 commit→关 Issue；开源 MCP server 接入 AI agent 自动分诊 Issue；先自托管、要 SSO 再原地升 Commercial Edition）。边界：≤10 人 → Jira Free/Linear Free 够用不自托管；11-50 人内部研发 → 自托管；>50 人 / SAML SSO + SCIM + 审计 + SLA / HIPAA → Jira Premium/Enterprise；重度 Atlassian 生态（Confluence/Rovo）→ 留在 Atlassian 栈。"
---

# $950-9,800/年 → ~$170/年：VPS 自托管 Plane 开源项目管理，替代 Jira/Linear 按人头税 + 年度档位合同，4C8G 单机覆盖 10-50 人团队冲刺与看板，省 82-98%

这个系列拆 SaaS 人头税拆到这里，剩下最痛的一笔是**项目管理的按座合同**——[Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 替掉了 Okta，[Supabase](/zh/post/vps-supabase-selfhosted-backend-as-a-service-alternative/) 替掉了 Neon，[PostHog](/zh/post/vps-posthog-selfhosted-product-analytics-alternative/) 替掉了 Mixpanel，但研发团队每天开的 Jira/Linear/ClickUp 没动：10 人团队年付 $950 起步（Jira Standard 年付档），50 人上 Premium 就是 $9,800/年，还是**年度档位合同**——买 50 人档只用 41 人，也付满 50 人的钱。Plane（makeplane/plane，AGPL-3.0，~64k stars）是同一类能力的开源实现：Issues + Cycles（冲刺）+ Modules（版本模块）双维度 + 5 视图 + Pages 文档，官方还带 Jira/Linear/ClickUp/Asana 导入器。$0 许可，4C8G VPS 一台全含 ~$170/年。

## 一、算账：Jira / Linear / ClickUp 2026-12 牌价怎么收钱

场景：一个 10-50 人的研发/产品团队，现在付的是：

- **Jira 2026-12 牌价**（atlassian.com/software/jira/pricing，Atlassian 官方 2026-12-07 快照，2026-10-13 涨价 +7.2% 后）：
  - **Free $0**：10 人封顶（硬上限，第 11 个用户整站转付费）、2GB 存储、150 条自动化/月（整站共享）
  - **Standard $9.70/人/月（月付）**：250GB 存储、400 条自动化/人/月；**年付按档位卖**：1-10 人 $950/年、16-25 人 $2,450/年、26-50 人 $4,850/年、51-100 人 $9,700/年——买的是档位，人没填满也付满档
  - **Premium $19.60/人/月（月付）**：无限存储、跨团队规划、750 条自动化/人/月；年付 1-10 人 $1,950/年、50 人档 $9,800/年
  - **Enterprise 报价制**：1000 人 $179,000/年，多实例 + Atlassian Access
  - 付费档每 1 个付费用户带 5 个免费外部访客（Free 没有）
- **Linear 2026-12 牌价**（linear.app/pricing，第三方 2026-12-26 快照）：
  - **Free $0**：不限成员，但 **2 个 team / 250 个 issue / 10MB 上传**封顶——按 issue 量不按人头卡
  - **Basic $10/人/月（年付）/ $12（月付）**：5 个 team、issue 无限
  - **Business $16/人/月（年付）/ $18（月付）**：无限 team、私有 team、Triage/Code Intelligence、15 条 release pipeline
  - **Enterprise 定制**：SAML/SCIM、审计日志、HIPAA
- **ClickUp / Asana / Monday**：同一套按座模型，$8-19/座/月区间，年付都有档位合同，不逐一展开

算账（Jira 年付档位 / Linear 年付价 × 人数 × 12）：

| 团队规模 | Jira Standard（年付档） | Jira Premium（年付档） | Linear Basic（年付） | 自托管 Plane（全含） |
|---|---|---|---|---|
| 10 人 | **$950/年** | $1,950/年 | $1,200/年 | **~$170/年** |
| 25 人 | $2,450/年 | $4,900/年 | $3,000/年 | **~$170/年** |
| 50 人 | $4,850/年 | **$9,800/年** | Business $9,600/年 | **~$170/年** |

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner 4C8G VPS（~$12-13/月 ≈ $150/年）**：Plane 官方要求 2C4G 起、生产推荐 8GB——PG + Redis + MinIO + Django api + 两个 celery worker + 前端，9 个容器全在 4C8G 上；2C4G（~$80/年）能跑单人/5 人轻用量
- **R2 备份 ~$8/年**（pg_dump + uploads 桶复制）
- **域名 ~$15/年**（plane.example.com 一条 A 记录）

**合计 ≈ $170/年 → 10 人省 82%（$950→$170），50 人省 98%（$9,800→$170）**。人数从 10 涨到 50，Jira 档位价翻 4 倍，自托管账单不动——项目数据是过程资产，档位合同是这里最不合理的计费方式。

## 二、Plane 是什么：AGPL 的开源项目管理套件

- **Cycles + Modules 双维度**：Cycles = 时间维度的冲刺（双周/月度），Modules = 版本维度的功能模块（跨周期规划 v2.0/v3.0），一个 Issue 可同时挂在两边——这是 Plane 和 Linear（纯时间轴 + initiative）最大的结构差异，也是它比 Linear 更像"Jira 平替"的原因
- **5 视图一套数据**：列表 / 看板 / 电子表格 / 日历 / 时间线（Gantt），同一个 issue 集一键切换，排期会开 Gantt、冲刺会开看板
- **Pages 内嵌文档**：Markdown 轻文档，产品决策、评审记录直接挂在项目里，少开一个 Confluence/Notion 标签页
- **官方导入器**（Workspace settings → Imports）：Jira Cloud + Jira Server/Data Center、Linear、ClickUp、Asana 四个导入器，issue/状态/标签/优先级/附件/评论/人员全量迁移，Linear 的 team 文档还会转成 Pages——迁移不是"导出 CSV 手工灌"
- **集成**：GitHub/GitLab/Bitbucket webhook 双向同步，commit 到 main 自动关关联 Issue；开源 [MCP server](https://github.com/makeplane/plane-mcp-server)（stdio 连接），AI agent 可以直接读 Issue 板做分诊/指派
- **背书**：~64k stars（2026-12），2022 年开仓，v1.4.2（2026-09-29）发版节奏稳定，GitHub org makeplane 持续维护

## 三、30 分钟部署：官方 setup.sh + Caddy

基线：Ubuntu 24.04、Hetzner 4C8G、域名 `plane.example.com`（A 记录）、防火墙开 `80/443`、Docker + docker compose 已装。

**1. 官方一键安装器（官方 docs 原样，Community Edition）**

```bash
mkdir plane-selfhost && cd plane-selfhost
curl -fsSL -o setup.sh https://github.com/makeplane/plane/releases/latest/download/setup.sh
chmod +x setup.sh
./setup.sh   # 选 1) Install：自动生成 docker-compose.yaml + plane.env
```

安装菜单 7 项：`1) Install / 2) Start / 3) Stop / 4) Restart / 5) Upgrade / 6) View Logs / 7) Backup Data`——升级和备份都是官方菜单项，不用自己写脚本。

**2. 改 plane.env（最小 4 个键）**

```bash
LISTEN_HTTPS_PORT=443                      # 内置 proxy 做 TLS 终结
WEB_URL=https://plane.example.com
CORS_ALLOWED_ORIGINS=https://plane.example.com
LISTEN_HTTP_PORT=8080                      # 如果 80/443 已被 Caddy 占，改小端口给反代
```

**3. 启动 + 验证**

```bash
./setup.sh   # 2) Start：9 个容器（plane-db / plane-redis / plane-minio / api / worker / beat-worker / web / space / proxy）
```

- 开 `https://plane.example.com` → 注册建 workspace → 建 project → 加一个 Cycle（双周冲刺）+ 一个 Module（v2.0）
- 项目设置 → Integrations 接 GitHub，commit 到 main 验证 Issue 自动关闭
- 邀请一个队友（邮箱）→ 登录拖卡片，看板实时同步

已有 Caddy/Authentik 边缘的机器：Plane 小端口跑 origin（`LISTEN_HTTP_PORT=8080`），Caddy 反代 + [Authentik](/zh/post/vps-authentik-selfhosted-sso-gateway/) OIDC 挡公网，`WEB_URL` 填公网域名（具体端口行为以安装菜单提示为准）。

## 四、4 条团队落地路线（Community 版的诚实边界）

Community Edition = Plane Cloud Free 档的能力集；SSO/SCIM/治理/审计在闭源 Commercial Edition（自托管 Commercial 每 workspace 12 个免费席位，license key 解锁付费档）。四条路线按需求递增：

**路线 A：官方导入器一键迁移（零额外组件，10-50 人团队直接可用）**
Workspace settings → Imports 选 Jira/Linear/ClickUp/Asana，PAT（或实例开了 OAuth 就走 Connect）连源系统，全量拉 issue/状态/附件/人员。Jira Server/Data Center 有独立 connector 且支持断点续传（Resume）。迁移 ≈ 1-2 天工作量：导数据、验一遍状态映射、配 webhook、发新 URL 到群里、取消年度合同。

**路线 B：GitHub/GitLab 集成 + 自动关闭（中等复杂度）**
webhook 双向同步：PR 合入自动关 linked issue、issue 评论 @repo 出代码上下文。配合 [GitLab CI](/zh/post/gitlab-cicd-selfhosted-guide/) 的流水线，"代码状态与 issue 状态"单一事实来源，项目经理不再人肉对账。

**路线 C：MCP server 接入 AI agent（进阶）**
`makeplane/plane-mcp-server`（开源，stdio）让 Claude Code/Cursor/自建 agent 直接查 Issue 板：自动分诊（新 issue → 归类 + 指派 + 标优先级）、周报 agent 自动汇总 Cycle 燃尽。替掉的是"PM 每天手动分 ticket"这段隐性成本。

**路线 D：先自托管，要 SSO 再升 Commercial Edition（原地升级，不重新迁移）**
内部先用 Community 白嫖；规模上来或外部客户接入要 SAML SSO/审计时，同实例激活 Commercial Edition license（官方 upgrade-from-community 文档，原地升级），存量数据不动。

## 五、4 个坑

1. **Community ≠ Commercial，"open-core"写在盒子上**。SSO/SCIM/高级 RBAC 治理/审计日志全在闭源 Commercial——内部需要 SAML SSO 就用 [Authentik](/zh/post/vps-authentik-selfhosted-sso-gateway/) 或 [Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 自建 OIDC 对接，别等一个版本里没有的功能。AGPL-3.0 是网络 copyleft：原样内部使用零影响；**改造后对外提供服务必须开源修改**，公司若严格管 copyleft 走采购 Commercial 更干净。
2. **无官方移动端 App，只有 PWA**。`makeplane/plane-mobile` 仓库已是 public archive——移动端 = 浏览器加主屏 PWA，离线与推送都远不如 Jira/Linear 原生 App。团队有"在路上/现场管项目"场景的，迁移前先评估接受度，别上线后发现"手机上没法用"。
3. **worker/beat-worker 静默堆积：告警必须覆盖任务队列**。Celery + Redis 队列扛着 webhook 同步、自动化、邮件通知——Redis 挂或 worker 崩 = **页面 200 但 webhook 不进来、自动化不触发**，症状是"迟了"不是"挂了"。监控三层：[Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/) 探 web、[Healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 心跳探 worker（定时任务 ping）、pgdata/uploads 卷 >80% 磁盘告警。
4. **升级 = DB 迁移，钉版本 + 先演练**。setup.sh 5) Upgrade 跑 Django 数据库迁移 + 前端资产切换，迁移失败是自托管 Django 项目的经典死法。纪律：安装即钉住当时 release（升级时重新拉下一个 release，别混版本）；每次升级前 7) Backup Data（pg + uploads）+ `.env` 随 restic→R2；staging 机先升、冒烟（建 issue、拖看板、webhook 自动关）再切生产。

## 六、版本注与边界

**版本注**：钉 v1.4.2（2026-09-29 release，第三方 2026-09 对仓库验证）。官方两条产品线：Community Edition（AGPL，本文对象）与 Commercial Edition（闭源，可原地升级）；setup.sh 安装时下载的是当时的 release，**没有 `:latest` 滚动渠道**（这点比 Excalidraw 好管），升级走安装菜单。MCP server 独立仓库（makeplane/plane-mcp-server），无独立版本线，跟随主仓兼容。

**边界（什么时候别自托管）**：

- **≤10 人** → Jira Free（$0，10 人封顶 + 2GB 存储）或 Linear Free（不限成员但 2 team/250 issue 封顶）够用，先别自托管
- **11-50 人内部研发、低 SLA、数据主权有要求** → 自托管 Plane，~$170/年全含，本文方案
- **>50 人 / SAML SSO + SCIM + 审计 + 厂商 SLA / HIPAA** → Jira Premium/Enterprise（50 人 Premium 档 $9,800/年、1000 人 Enterprise $179,000/年）或 Linear Enterprise；治理能力是 Commercial Edition 的卖点，别拿自托管硬扛合规
- **重度 Atlassian 生态（Confluence/Bitbucket/Rovo AI/400 自动化条/人/月）** → 留在 Atlassian 栈，Plane 的自动化与 AI 深度替代不了 Rovo
- **移动原生强需求（现场/通勤高频操作）** → Jira/Linear 原生 App 更强，自托管只能 PWA 兜底

迁移成本 ≈ 1-2 天：Jira/Linear/ClickUp/Asana 数据全可经官方导入器迁入，真实成本是团队习惯 + webhook 重配——把 `plane.example.com` 发群里、年度合同到期不续，~$170/年收工。

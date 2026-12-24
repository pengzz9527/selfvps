---
title: "$850-1,700/年 → ~$180/年：VPS 自托管 Jitsi Meet 开源视频会议，替代 Zoom 按人头税 + 40 分钟限时免费版，5-10 人团队一台 4C16G 跑全 SFU 栈，省 79%-89%"
date: 2026-12-24T10:20:00+08:00
lastmod: 2026-12-24T10:20:00+08:00
slug: vps-jitsi-selfhosted-zoom-meeting-alternative
tags:
  - "jitsi"
  - "webrtc"
  - "sfu"
  - "video-conferencing"
  - "coturn"
  - "docker"
  - "selfhosted"
  - "zoom-alternative"
draft: false
image: /images/posts/vps-jitsi-selfhosted-zoom-meeting-alternative/featured.png
description: "Jitsi Meet（jitsi/jitsi-meet，LGPL-2.1，WebRTC + XMPP 信令 + JVB SFU，一台机全栈）在 4C16G VPS 上 $0 许可替代视频会议按人头税：Zoom 2026-12 牌价（Pro $14.16/座/月年付、$16.99月付，Business $18.33年付、$21.99月付，Basic 免费但会议 40 分钟封顶），Teams M365 Business Standard $12.50/座/月年付，Google Meet 走 Workspace Business Standard $14.40/座/月年付——5 人团队 Zoom Pro ≈ $850/年、10 人 ≈ $1,700/年；自托管 = Hetzner CX42（~$150/年）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $180/年全含，省 79%-89%。30 分钟部署：jitsi-meet-git-install 一键 docker compose（meet/prosody/jicofo/jvb/jigasi/turnserver）+ Let's Encrypt 双域名证书 + coturn TURN。5 坑（无 TURN/ICE = 局域网桌面通但 4G/5G 和 CGNAT 进不来，TURN 中继流量翻倍先查提供商 egress；Jibri 录像塞主箱 = ffmpeg 常驻吃光内存，录像独立节点；房间名可猜 = 拿到链接就能进，生产开 lobby + JWT 或 internal MUC 认证；双域名证书 90 天续期必须 cron + reload，否则全 WebRTC 断；SFU 上行 ~2.5Mbps/人、10 人会议 ≈ 25Mbps，带宽封顶 VPS 会卡成 PPT，AV1 浏览器支持参差混编浏览器基线钉 VP8）。版本注：钉 jitsi/jitsi-meet_11653（2026-12-21 stable，jitsi-meet 1.0.9754，lobby 一次性回复 + prejoin TURN 预检 + SDK 原生视频帧处理器钩子；上一个 stable 2.0.10655 是 2025-11-24，13 个月空窗，按渠道升级别钉死）。边界：≤30 并发 / 内部团队 / 无 carrier-grade SLA → 自托管；>100 并发或 99.9 SLA 或 SIP/PSTN 拨入 → 多节点 JVB 集群（~$600-1,200/年）或商用；面向 C 端客户 → 公有云 TURN + CDN 更划算。"
---

# $850-1,700/年 → ~$180/年：VPS 自托管 Jitsi Meet 开源视频会议，替代 Zoom 按人头税 + 40 分钟限时免费版，5-10 人团队一台 4C16G 跑全 SFU 栈，省 79%-89%

这个系列已经把 SaaS 人头税拆了大半：[Authentik](/zh/post/vps-authentik-selfhosted-sso-gateway/) 和 [Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 管住了身份层，[Supabase](/zh/post/vps-supabase-selfhosted-backend-as-a-service-alternative/) 管住了数据层。剩下的一笔大头是**视频会议的按座人头税**——Zoom Pro 一年 10 个人就是 $1,700，而且免费版 40 分钟就掐断。Jitsi Meet（jitsi/jitsi-meet，LGPL-2.1）是完整的开源视频会议栈：浏览器直进、无需装客户端、SFU 架构水平扩展，Web 应用 + XMPP 信令 + 视频桥 + TURN 一台 docker compose 全装下。人头税直接归零，5-10 人团队全含成本 ~$180/年。

## 一、算账：Zoom / Teams / Meet 2026-12 牌价怎么收钱

场景：一家 5 人或 10 人的团队，日常站会 + 客户会议，现在付的是：

- **Zoom Workplace 2026-12 牌价**（zoom.com/pricing，第三方 2026-11/12 快照交叉核对）：
  - **Basic 免费**：1 个组织者，但**单场会议 40 分钟封顶**、100 人——日常站会经常卡到 40 分钟线
  - **Pro $14.16/座/月（年付）/ $16.99/座/月（月付）**：30 小时会议、100 人、云录制
  - **Business $18.33/座/月（年付）/ $21.99（月付）**：300 人、30 小时
  - Enterprise 报价制；年付账单一次性付全年，减座要到期满
- **Microsoft Teams**：不单独卖，走 M365 **Business Standard $12.50/座/月（年付）**——为视频会议买整套 Office 全家桶
- **Google Meet**：不单独卖，走 Workspace **Business Standard $14.40/座/月（年付）**（Starter $7.20 也能开 Meet 但 100 人上限 + 无高级管理）

算账（年付价 × 人数 × 12）：

| 团队规模 | Zoom Pro | Zoom Business | Teams (M365 BS) | Google Meet (WS BS) |
|---|---|---|---|---|
| 5 人 | **$849.60/年** | $1,099.80/年 | $750/年 | $864/年 |
| 10 人 | **$1,699.20/年** | $2,199.60/年 | $1,500/年 | $1,728/年 |

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner CX42（4 vCPU / 16GB，~$12.5/月 ≈ $150/年）**：Jitsi 全栈（Web + Prosody + Jicofo + JVB + Jigasi + TURN）
- **R2 备份 ~$8/年**（Prosody 用户库 / .env / 证书）
- **域名 ~$15/年**（meet.* + turn.* 两条 A 记录）

**合计 ≈ $180/年 → 5 人省 79%（$850→$180），10 人省 89%（$1,700→$180）**。并发从 5 涨到 20，商业账单线性翻 4 倍，自托管账单不动——这是 SFU 架构 + 无人头税的真实优势。

## 二、架构：为什么是 SFU 不是 MCU

Jitsi 栈五个组件，全部容器化：

- **jitsi-meet**：React Web 应用（+ React Native 移动壳），浏览器 WebRTC 客户端，`meet.example.com`
- **Prosody**：Erlang XMPP 服务器，负责信令（房间、成员、属性），轻，几百 MB
- **Jicofo**：Conference Focus（Java，轻），跟踪每个会议的桥节点分配、管理录像任务
- **JVB（Jitsi Videobridge）**：Java 视频桥，**SFU 核心**，重头，吃内存和上行
- **Jigasi**：SIP 网关，可选，接 PBX/电话线拨入
- **coturn（turnserver 容器）**：STUN/TURN，NAT 打洞 + 中继

**SFU vs MCU 是成本模型的关键**。MCU（传统会议桥）在服务器端把所有流混成一路再编码——CPU 随人数平方级增长，商业方案卖得贵的根本原因。Jitsi 用 **SFU（选择性转发单元）**：每人把一路全量流发给 SFU，SFU 不重编码（simulcast 场景选档位转发），只转发。结果：

- **上行瓶颈在客户端不在服务器**：每人 ~2.5Mbps（720p），10 人会议 ≈ 25Mbps，VPS 网卡直接扛
- **simulcast**：客户端同时传 3 档（低/中/高）分辨率，SFU 按每个观看者带宽挑档位——弱网的人看低档，强网看高档，服务器不转码
- **横向扩展**：会议间独立，Jicofo 把会议分配到多台 JVB（XMPP MUC 协调），单机扛不住就加节点，不用换架构

**TURN 的位置**：STUN 只能帮公共 IP + 普通 NAT 打洞。**移动 4G/5G（很多是 CGNAT）、对称 NAT、企业防火墙**下 WebRTC 直连不通，媒体流必须走 TURN 中继（TLS 5349）。代价：走 TURN 的流量 = 双跳（客户端→JVB 再 客户端→TURN 实际是 客户端→TURN→JVB 路径），**出站流量接近翻倍**——选 VPS 前先看提供商 egress 政策（Hetzner 不限流量，部分云按 $0.12/GB 收 egress 会吃掉省钱优势）。

## 三、30 分钟部署：4C16G + docker compose + TURN

基线：Ubuntu 24.04、Hetzner CX42（4C16G）、域名 `meet.example.com`（A 记录）+ `turn.example.com`（A 记录）、防火墙开 `80/443/tcp`、`3478/udp`（STUN/TURN）、`5349/udp+tcp`（TURN TLS）、`10000-20000/udp`（WebRTC 媒体直连，可选）。

**1. 一键安装（官方 docker compose 栈）**

```bash
git clone --depth=1 https://github.com/jitsi/jitsi-meet-git-install.git
cd jitsi-meet-git-install
./configure --domain=meet.example.com --subdomain
./provisioner
```

provisioner 生成 `/opt/jitsi/` 下的 docker compose 栈（prosody / jicofo / jvb / jigasi / web / turnserver）和 `.env`，首次启动自动签证书。

**2. .env 关键项**

```bash
DOMAIN=meet.example.com
SUBDOMAIN=meet.example.com          # 子域名会议（可选）
ENABLE_IPV6=false
CONFIG_VISIBILITY=public            # 只暴露会议需要的键
# TURN：固定凭据对（turnserver 容器与 web 共享）
TURNSERVER_USERNAME=jitsi
TURNSERVER_PASSWORD=<openssl rand -base64 24>
# 新模板支持 TURNSECRET（time-based 凭据，客户端不再带明文密码），以 .env 注释为准
```

**3. Let's Encrypt 双域名证书 + 自动续期**

```bash
certbot certonly --standalone -d meet.example.com -d turn.example.com
# 90 天续期钩子：reload prosody 让新证书生效
echo '0 3 * * * certbot renew --quiet --deploy-hook "docker exec jitsi-prosody xmppctl reload"' >> /etc/cron.d/jitsi-cert
```

**4. 验证**

- 浏览器开 `https://meet.example.com/test`（房间名随意）→ 进会 → 看自己音视频正常
- **真机验证 TURN**：手机关 WiFi 走 4G/5G 进同一个房间——通 = STUN/TURN 配置正确；桌面通手机不通 99% 是 TURN 没配或 5349 没开
- `xmpp health-check`（prosody 容器内）看各组件连接状态

## 四、5 个坑

1. **没有 TURN/ICE = 局域网能用、移动网络全灭**。桌面办公网到办公网走 STUN 打洞没问题，4G/5G（尤其 CGNAT 的运营商网络）直连不通。验收标准必须是**真机 4G/5G 进会**，不是办公室 WiFi 双开。顺带：走 TURN 的出站流量接近翻倍，Hetzner 不限流量无所谓，AWS/GCP 按 egress 计费的会吃掉一半省下的钱。
2. **Jibri 录像塞主箱 = 内存吃光**。Jibri 跑 ffmpeg 常驻转码，4C16G 上 JVB 给 8G 堆（容器环境传 `_JAVA_OPTIONS=-Xmx8g`，JDK 标准变量必生效）后剩不下给 ffmpeg 的空间。录像要么**独立 4C8G 节点**跑 Jibri（Jicofo 通过 Jibri XMPP 别名分配），要么干脆不录像（Jitsi 会内录制是客户端浏览器本地录，服务端零成本）。
3. **房间名可猜 = 谁拿到链接谁进会**。Jitsi 默认公开房间，`https://meet.example.com/weekly` 这种短名字泄露一次链接会议就裸奔。生产环境三选一：房间名用长随机串、开 **lobby（等候室）** 主持人逐人放行、或 **JWT 认证**——`.env` 开 `JWT_ENABLED=true` + `JWT_SECRET`（HS256，小团队最简）或 `JWT_AUTH_DOMAINS` + JWKS（从 [Keycloak](/zh/post/vps-keycloak-selfhosted-okta-sso-alternative/) 发 RS256 token，员工登录 SSO 才能进会，会议链接本身无权限）。
4. **双域名证书 90 天续期必须 cron + reload**。meet 和 turn 两张证书，LE 90 天到期，不续 = 全量 WebRTC 客户端拒连（浏览器证书校验），而且 turn 证书断了移动用户全灭但桌面还通（走 meet 域）——故障会伪装成「部分人进不来」。上面第三节 3 的 cron 钩子必须验：`certbot renew --dry-run` 通 + 手动 `xmppctl reload` 通。
5. **带宽封顶 + 编解码规划**。SFU 上行 ~2.5Mbps/人（720p 档），10 人会议 ≈ 25Mbps、30 人 ≈ 75Mbps——Hetzner 不限流量无感，但按流量计费的 VPS 一个月能烧出几百刀 egress。编解码：Safari 不编 AV1，混编团队基线钉 **VP8**，别强推 AV1（省带宽有限还掉兼容）；H.264 硬解普及后才值得开。

## 五、版本注与边界

**版本注**：钉 `jitsi/jitsi-meet_11653`（2026-12-21 stable，jitsi-meet 1.0.9754：lobby 一次性回复多条管理员询问、iframe API 开放 openPolls、prejoin 只做 TURN 可达性预检、SDK 原生视频帧处理器钩子、Prosody voice-agent 特性）。上一个 stable `2.0.10655` 是 2025-11-24——**13 个月空窗**，Jitsi 发版节奏明显放缓，升级策略 = 跟 stable 渠道（Jenkins 自动打标），别钉死旧 tag 半年不动。

**边界（什么时候别自托管）**：

- **≤30 并发、内部团队、无 carrier-grade SLA** → 自托管，$180/年全含，本文方案
- **>100 并发 / 99.9 SLA / 要 SIP-PSTN 电话拨入** → 多节点 JVB 集群（~$600-1,200/年：4 台 4C8G + 负载均衡）或直接用 Zoom Business / Teams 拿 SLA
- **面向 C 端客户（客户要开你的会）** → 客户端 TURN 体验 + 移动端壳 + 客服成本远超 VPS 省的钱，回公有云（Zoom / 腾讯会议 API）
- **要云录制归档 / 合规审计** → Jibri 独立节点起步，或直接商用（录像托管是 Zoom 的护城河）

迁移成本 ≈ 0：员工装 0 个客户端，浏览器开链接即用（Jitsi 的卖点就是 no-install）；已有的电话会议需求走 Jigasi 接现有 PBX。把 Zoom 账单取消、`meet.example.com` 发群里，30 分钟收工。

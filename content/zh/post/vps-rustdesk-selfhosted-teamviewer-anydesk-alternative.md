---
title: "$455-2,951/年 → ~$100-180/年：VPS 自托管 RustDesk 开源远程桌面，替代 TeamViewer / AnyDesk 免费版仅限个人 + 商用按连接/按人头计费（2026-12 美区牌价：TV Business $50.90 / Premium $120.90 / Corporate $245.90 每月；AD Solo $37.90 / Standard $63.90 / Advanced $138.90 每月），2C4G 单机不限并发连接数，省 78-95%"
date: 2026-12-30T10:20:00+08:00
lastmod: 2026-12-30T10:20:00+08:00
slug: vps-rustdesk-selfhosted-teamviewer-anydesk-alternative
tags:
  - "rustdesk"
  - "teamviewer-alternative"
  - "anydesk-alternative"
  - "remote-desktop"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-rustdesk-selfhosted-teamviewer-anydesk-alternative/featured.png
description: "RustDesk（rustdesk/rustdesk，AGPL-3.0，2020-09 起 6 年维护，135,000+ stars（2026-12 快照 133k-138k），v1.5.5 2026-12-08 发布、近 90 天 5 个 release、1.5.5 发布文件 3,032,913 次下载、每日 nightly，Rust 核心 + Flutter 客户端，服务端 = hbbs（ID/rendezvous/信令）+ hbbr（relay）两个 Rust 二进制，官方 rustdesk/rustdesk-server 镜像 host 网络两容器跑全含，官方口径『一台最基础云服务器的最低配置就够、树莓派也能跑』，relay 流量 30 K/s - 3 M/s（1080p），办公场景 ~100 K/s）是 TeamViewer / AnyDesk 的自托管替代：两家免费档都仅限个人使用（TV 明确商用要买牌，并会标记疑似商用账号——『connection timeout』报错可能是标记而非故障，申诉要填表列 ID、7 个工作日回复；AD 免费版会话超时、商用可被限制/暂停），商用牌价（美区，2026-12 核对）= TV Remote Access $24.90/月（1 用户/3 受管设备）、Business $50.90/月（1 用户/200 设备，$610.80/年）、Premium $120.90/月（15 用户/3 通道/300 设备，$1,450.80/年）、Corporate $245.90/月（30 用户/500 设备，$2,950.80/年）、Tensor 仅报价，新客首年 8 折；AD Solo $37.90/月（1 连接/100 设备，$454.80/年）、Standard $63.90/月（1 连接/20 用户/500 设备，$766.80/年）、Advanced $138.90/月（2 连接/100 用户/1000 设备，$1,666.80/年）、加购连接 +$29.90/月每条、仅年付、新客首年 8 折。自托管 = Hetzner 2C4G（~$80/年）+ 域名（~$15/年）+ R2 备份（~$8/年）≈ $103/年全含，4C8G 全栈 ~$180/年，1 人省 78-84%、10 人省 88-95%、30 人省 89-94%，单实例不限并发连接数（TV/AD 并发连接是核心计费单位）。15 分钟部署：官方一行命令 wget rustdesk.com/oss.yml + docker compose up -d（hbbs 21115/21116 + hbbr 21117 三个端口 + UDP，Web 客户端 21118/21119 不用就关），客户端 Settings > Network 填 ID server + Key 即接入；无值守 = 逐机密码 + 开机自启；headless Linux 需 Xvfb/Xorg 虚拟显示。4 个诚实限制（AGPL-3.0 网络 copyleft——自用免费，对外提供修改版需开源；2FA / Web 控制台 / OIDC / LDAP / 审计日志是官方 Server Pro 收费项：Individual ~$143/年 1 用户 20 设备、Basic ~$287/年 10 用户 100 设备，仍只有 TV 的 1/10；无厂商 SLA，VPS 即你的 NoC，升级回滚要手动；relay 带宽受 VPS 出口约束）。4 条路线（TV 商用用户：客户端指向自建 ID server + 并行 2 周 + 续期日前取消；AD 免费版商用被标记者：迁移后无超时无风险；零迁移个人：先用默认公共 rendezvous，无值守再加 2C4G；4C8G 全栈：RustDesk + Tailscale + Uptime Kuma ~$180/年）。边界：SSO + 2FA + 审计 + 电话支持 SLA → TV Premium/Corporate 或 RustDesk Pro。"
---

# $455-2,951/年 → ~$100-180/年：VPS 自托管 RustDesk 开源远程桌面，替代 TeamViewer / AnyDesk 免费版仅限个人 + 商用按连接/按人头计费（2026-12 美区牌价：TV Business $50.90 / Premium $120.90 / Corporate $245.90 每月；AD Solo $37.90 / Standard $63.90 / Advanced $138.90 每月），2C4G 单机不限并发连接数，省 78-95%

这个系列拆 SaaS 人头税拆到现在，轮到运维工具里最"理所当然"的一行——**远程桌面（remote access）**。几乎所有支持工程师的机器上都装着 TeamViewer：它免费——但"免费"只覆盖个人使用（帮家人朋友），**任何直接或间接获客的使用都被定义为商用，要买牌**。而且这两家最近都在收紧：TeamViewer 会标记疑似商用的免费账号（"connection timeout" 报错可能不是故障，是风控；申诉要填表列设备 ID，7 个工作日回复），AnyDesk 免费版会话超时、商用可被限制。真正商用起来，价格牌是这样的（美区，2026-12 核对）：TeamViewer 最低商用档 Business $50.90/月 = $610.80/年（1 个用户 + 200 台受管设备），Premium $120.90/月（15 用户/3 并发通道）= $1,450.80/年，Corporate $245.90/月（30 用户/500 设备）= $2,950.80/年；AnyDesk Solo $37.90/月（1 条并发连接）= $454.80/年，Standard $63.90/月，Advanced $138.90/月，**加购并发连接 +$29.90/月/条**。自托管的替代是 [RustDesk](https://github.com/rustdesk/rustdesk)（rustdesk/rustdesk，AGPL-3.0，135,000+ stars，v1.5.5 2026-12-08）——$0 许可，2C4G VPS 全含 ~$103/年，单实例**不限并发连接数**：[Tailscale](/zh/post/vps-tailscale-zero-config-remote-access/) 解决了"私有网络"，[WireGuard](/zh/post/wireguard-vps-vpn-guide/) 解决了"VPN"，远程桌面是最后这块拼图。

## 一、算账：TeamViewer / AnyDesk 2026 牌价怎么收钱

场景：一个 1-30 人的支持团队 / MSP，要无值守（unattended）访问 100-500 台设备（客户机、自家 VPS、现场设备），现在付的是 TeamViewer 或 AnyDesk：

- **TeamViewer 2026-12 美区牌价**（teamviewer.com，2026-12-19 核对，均 /月、年付、不含税）：
  - **免费档：仅个人使用**（家庭朋友间互助）——商用（"直接或间接获客"）必须买牌
  - **Remote Access $24.90/月**（$298.80/年）：1 个持证用户、1 个通道、**3 台**受管设备——够用度极低
  - **Business $50.90/月**（**$610.80/年**）：1 个持证用户、1 通道、**200 台**受管设备、Google Meet 集成、每月 25 个 TeamViewer AI 额度；移动设备支持是加购
  - **Premium $120.90/月**（**$1,450.80/年**）：15 个持证用户、3 并发通道（每通道 tab 内 15 会话）、300 台受管设备、DEX、33 语种电话支持、50 AI 额度/月
  - **Corporate $245.90/月**（**$2,950.80/年**）：30 用户、3 通道、500 台受管设备、15 条设备策略
  - **Tensor（企业版）：仅报价**，SSO + 定制
  - **新客首年 8 折**（webshop 新购），续约恢复全价；**加购项**：额外并发连接、AI 额度包（250 次/年）、移动支持、企业集成包
  - **风控细节**：TeamViewer 会标记疑似商用的免费账号——"connection timeout" 可能是风控而非网络故障；申诉要提交设备 ID（每表最多 10 个），7 个工作日内答复
- **AnyDesk 2026-12 美区牌价**（anydesk.com，2026-12 核对，/月、**仅年付**、不含税）：
  - **免费版：仅个人使用**，会话超时、3 台受管设备、可文件传输；AnyDesk 会检查使用方式，**疑似商用可被限制/暂停**
  - **Solo $37.90/月**（**$454.80/年**）：1 用户、**1 条并发连接（不可加购）**、3 台注册设备、**100 台**受管设备、远程打印、WOL、会话录制、手机 App
  - **Standard $63.90/月**（**$766.80/年**）：1 条连接、最多 20 用户、**500 台**受管设备、工单/在线客服、用户管理、定制品牌 App
  - **Advanced $138.90/月**（**$1,666.80/年**）：2 条连接、最多 100 用户、最多 50 连接、**1,000 台**受管设备、电话支持、CLI、MSI 批量部署、GPO、MDM
  - **加购并发连接 +$29.90/月/条**（Standard/Advanced；Solo 不可加购）——5 个技术员同时开工 = Standard + 4 条加购 = $766.80 + $1,435.20 = **$2,202/年**
  - **新客首年 8 折**（2026-09 美区牌面 $30.32/$51.12/$111.12 每月），第二年起恢复牌价

算账（牌价 × 12 vs 自托管，均取首年全价、不含 8 折促销）：

| 团队规模（并发连接） | TeamViewer（2026-12 牌价） | 年成本 | AnyDesk（2026-12 牌价） | 年成本 | 自托管 RustDesk（全含） | 省 |
|---|---|---|---|---|---|---|
| 1 人（≤200 台设备） | Business $50.90/月 | **$610.80/年** | Solo $37.90/月（100 台封顶） | **$454.80/年** | **~$103/年** | 84% / 78% |
| 10 人（3-5 并发） | Premium $120.90/月（15 用户/3 通道） | **$1,450.80/年** | Standard + 4 加购连接 | **$2,202/年** | **~$180/年** | 88% / 92% |
| 30 人（500 台设备） | Corporate $245.90/月 | **$2,950.80/年** | Advanced $138.90/月（2 连接/100 用户） | **$1,666.80/年** | **~$180/年** | 94% / 89% |

注意两点：其一，**两家都是"并发连接"计费核心**——不是按人头，是按"同时几条会话"：5 个技术员 4 条加购连接，AD 账单直接从 $766.80 跳到 $2,202；TV 则从 Business 直接跳 Premium 档。自托管 RustDesk 单实例**不限并发连接数**（官方 Pro 档甚至把"unlimited concurrent connections"写进 $11.88/月的卖点里，OSS 版天然就没有这个计费维度）。其二，**两家的促销都是首年 8 折、第二年起全价**，而自托管账单固定 ~$103-180/年，不随续约涨价。

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner 2C4G VPS（~$80/年）**：官方口径"一台最基础云服务器的最低配置就够，树莓派也能跑"；relay 流量 1080p 屏幕最高 ~3 M/s、办公场景 ~100 K/s，2C4G 的 20 TB+ 出口带宽对 1-10 人团队绰绰有余
- **R2 备份 ~$8/年**：每日 `./data`（hbbs 的 ID 映射 + 密钥对）加密上传
- **域名 ~$15/年**：rd.example.com 一条 A 记录，客户端 ID server 填域名
- **$0 许可**：AGPL-3.0 自托管商用免费（代价见"诚实限制"第 1 条）

**合计 ≈ $103/年（2C4G）→ 1 人省 78-84%、10 人省 88-92%、30 人省 89-94%**。团队从 1 人涨到 30 人，TV 账单从 $610.80 涨到 $2,950.80（+383%），自托管账单从 $103 涨到 $180（+75%，换 4C8G）。

## 二、RustDesk 是什么：hbbs + hbbr 双二进制的 Rust 远程桌面栈

- **rustdesk/rustdesk，AGPL-3.0**（OSI 开源，网络 copyleft——见限制 1）。2020-09 创建，**6 年维护**；**135,000+ stars（2026-12 多源快照 133,328-138,192）、22,800+ forks**，是 Rust 生态 star 数 Top 4 的项目（仅次于 flutter / codex / cc-switch 这类）
- **最新版 v1.5.5（2026-12-08 发布，第 43 个 release）**：近 90 天 5 个 release、每日 nightly 构建、1.5.5 发布文件总下载 **3,032,913 次**（Windows x64 exe 单文件 110 万+）；发布节奏 = 小版本按月、修主题/翻译/数据库这类细节
- **Rust 核心 + Flutter GUI**：客户端 4 平台（Windows / macOS / Linux / Android / iOS）+ **Web 客户端**（浏览器 tab 里直接开工）+ F-Droid / Flathub 渠道；核心拆 6 个 crate（hbb_common / base / scrap / enigo / clipboard + 主程序），渲染走 libvpx + aom + opus
- **服务端只有两个 Rust 二进制**：**hbbs**（ID 注册、NAT 类型测试、rendezvous 信令、TCP 打洞）+ **hbbr**（P2P 打洞失败时的 relay 中转）——没有数据库、没有消息队列、没有 K8s，`./data` 目录里是 ID 映射和密钥对，官方 `rustdesk/rustdesk-server` 镜像 host 网络两容器全搞定
- **连接模型**：客户端先尝试 P2P 直连（UDP 打洞，不走你的 VPS 流量），打洞失败才走 relay（流量 30 K/s - 3 M/s 取决于分辨率和屏幕刷新）；relay 流量是这家方案里**唯一与 VPS 带宽挂钩**的成本项
- **厂商的 Pro 线**：rustdesk.com 另售 RustDesk Server Pro（**非 SaaS，自托管软件许可证**）——Individual $11.88/月（年付 ≈ $143/年）：1 登录用户、20 受管设备、**2FA、Web 控制台、审计日志、ID 变更、访问控制、集中策略、分布式 relay**；Basic $23.88/月（≈ $287/年）：10 用户、100 设备、**+ OIDC/SSO、LDAP**、跨组访问、定制客户端生成器；Custom 在此基础上 +$1.20/用户 +$0.12/设备。注意：**这些集中管理特性在 OSS 版里都不存在**，但即便买了 Pro，也比 TV 同规模便宜一个数量级

## 三、部署：2C4G 单机的 compose（~15 分钟）

Hetzner 2C4G（~$80/年）+ Docker，官方一行命令路径：

```sh
# 1. 装 Docker（已有则跳过）
bash <(wget -qO- https://get.docker.com)

# 2. 官方 compose（hbbs + hbbr 两容器，host 网络，./data 持久化）
wget rustdesk.com/oss.yml -O compose.yml
sudo docker compose up -d
```

等价的手写 compose（版本钉住 + relay 策略）：

```yaml
services:
  hbbs:
    container_name: hbbs
    image: rustdesk/rustdesk-server:latest   # 官方文档用 :latest；版本化 tag 核实到 1.4.5（2026-12-30），1.5.x 走 latest，建议钉 digest
    command: hbbs
    environment:
      - ALWAYS_USE_RELAY=N   # 默认打洞优先；全 NAT 环境可改 Y 强制 relay
    volumes:
      - ./data:/root
    network_mode: "host"
    depends_on: [hbbr]
    restart: unless-stopped

  hbbr:
    container_name: hbbr
    image: rustdesk/rustdesk-server:latest
    command: hbbr
    volumes:
      - ./data:/root
    network_mode: "host"
    restart: unless-stopped
```

端口与防火墙（UFW）：

| 端口 | 协议 | 用途 | 不用就关 |
|---|---|---|---|
| 21115 | TCP | NAT 类型测试 | — |
| 21116 | TCP | ID 注册 / TCP 打洞连接 | — |
| 21116 | UDP | ID 注册与心跳 | — |
| 21117 | TCP | hbbr relay 中转 | — |
| 21118 | TCP | Web 客户端 | **不用 Web 客户端就关** |
| 21119 | TCP | Web 客户端 relay | **不用就关** |
| 21114 | TCP | Web 控制台 | **仅 Server Pro 功能，OSS 不用** |

```sh
ufw allow 21115:21119/tcp
ufw allow 21116/udp
sudo ufw enable
```

**安全细节（官方文档明确警告）**：开 21118/21119 时，hbbs/hbbr **信任 `X-Real-IP` / `X-Forwarded-For` 请求头**判断真实客户端 IP——直接暴露这两个端口的话，任何能到达的人都能伪造 IP 头绕过限流/封禁、污染日志。要用 Web 客户端就走反向代理（代理自己设 X-Real-IP，防火墙只放行代理来源到 21118/21119），不用就保持关闭。

客户端接入（Settings > Network > ID/Relay server）：

1. **ID server** 填 `rd.example.com`（或 VPS IP），**Key** 填 hbbs 首次启动打印的服务端公钥——客户端与服务端配对完成，之后所有信令都走你自己的基础设施（不再经过 TV/AD 云）
2. **无值守访问**：在被控机上设置逐机密码 + 开机自启服务（Windows 装完即服务；Linux 需自启）；被控方接受会话不需要任何许可，**许可只算在发起会话的一方**（TV/AD 同样如此——这就是它们的计费单位）
3. **headless Linux（裸 VPS 无 GUI）**：装轻量桌面 + 虚拟显示（Xvfb 或 Xorg + XFCE），RustDesk 服务挂在虚拟帧缓冲上才能截屏——这是限制 3 的具体代价
4. **全 NAT 环境**（双端都在 NAT 后打洞必失败）：`ALWAYS_USE_RELAY=Y` 强制走 relay，代价是屏幕流量全走 VPS 出口
5. **备份**：每日 `./data` 目录（ID 映射 + 密钥对）加密上传 R2；升级 = 换镜像 tag 重新 `compose up -d`，`./data` 不动即保留全部设备注册

## 四、4 个诚实限制

1. **AGPL-3.0 网络 copyleft + Pro 功能切分**：OSS 服务端自托管、内部商用免费；但**2FA、Web 控制台、OIDC/SSO、LDAP、审计日志、访问控制全部是 Server Pro 收费项**（Individual ≈ $143/年 / 1 用户 20 设备；Basic ≈ $287/年 / 10 用户 100 设备；Custom +$1.20/用户 +$0.12/设备）——OSS 版的访问控制粒度 = 逐机密码，没有集中 SSO/审计。AGPL 意味着如果你把**修改过的** RustDesk 作为网络服务提供给外部用户，须公开修改部分源码；纯自用无此义务。
2. **无厂商 SLA，VPS 就是你的 NoC**：VPS 挂 = 远程访问挂。把服务端放在**与目标设备不同的 provider / region**（同一机房全灭则两头皆黑）；支持只有 Discord 社区，没有电话支持；OSS 镜像官方用 `:latest`，版本化 tag 核实到 1.4.5（2026-12-30），回滚要手动钉 tag/digest。
3. **headless Linux 无值守不是开箱即用**：裸 VPS 没有 GUI，要自己搭虚拟显示（Xvfb/Xorg + 轻量桌面）+ 系统级自启；Windows 装完即服务，macOS/Linux 桌面机开箱即用。
4. **relay 带宽受 VPS 出口约束**：P2P 直连流量不过 VPS；打洞失败走 relay，1080p 单会话最高 ~3 M/s（≈ 2.4 GB/月/会话），办公场景 ~100 K/s。2C4G 的 20 TB+ 出口够用；高并发 1080p 视频流场景要按出口预算或上 4C8G。

## 五、4 条迁移路线

- **路线 1：TeamViewer 商用用户（1-30 人）**：自建服务端 → 客户端 Settings > Network 指向自己的 ID server + Key → 逐机密码 + 自启 → **并行跑 2 周**（确认打洞/relay 行为、带宽曲线）→ 在 TV **续期日前取消**（TV 年订阅不按剩余月份退款，错过窗口 = 白付一年）。首年 8 折窗口别追：第二年全价 $610.80-2,950.80 vs 自托管 $103-180。
- **路线 2：AnyDesk 免费版商用用户（被标记/超时风险）**：AD 免费版仅限个人、会话超时、商用可被限制——迁移后无超时、无许可证风险、无加购连接费；5 并发场景省 $2,202 → ~$180/年（92%）。
- **路线 3：零迁移个人开发者**：先用 RustDesk 默认公共 rendezvous 服务器（免费、P2P 直连、无需 VPS）；有**无值守**需求或双 NAT 环境时再加 2C4G VPS（~$80/年），10 分钟接入。
- **路线 4：4C8G 全栈运维后厨（~$180/年）**：RustDesk（远程桌面）+ [Tailscale](/zh/post/vps-tailscale-zero-config-remote-access/)（零信任组网）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/)（状态页），三件套全挂在一台 4C8G 上，比 TV 最低商用档还便宜。

## 六、什么时候留在 SaaS

- 要 **SSO + 2FA + 审计日志 + 访问控制**：买 RustDesk Server Pro（Basic ~$287/年，仍是 TV Premium 的 20%）或直接 TV Premium/Corporate——合规与集中管理值这个钱
- 要**厂商 SLA + 33 语种电话支持**：TV Premium 及以上；自托管 = Discord 社区 + 自己值守
- 设备分布在**多 region 且要求低延迟**：TV 全球 relay 网络仍占优；自托管可买 RustDesk 的"分布式 relay"（Pro 功能）或自建多节点 hbbr
- 纯**个人家庭使用**：免费 TV/AD 合法覆盖，不用花钱

**数字回顾**：1 人 $454.80-610.80/年 → ~$103/年（省 78-84%）；10 人 $1,450.80-2,202/年 → ~$180/年（省 88-92%）；30 人 $1,666.80-2,950.80/年 → ~$180/年（省 89-94%）。远程桌面这条线，是运维软件账单里最后一块"免费所以没人动"的骨头——免费只对个人，商用从来不是免费的。

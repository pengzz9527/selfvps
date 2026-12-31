---
title: "$10,247-177,100/年 → ~$160-210/年：VPS 自托管 Wazuh 开源 SIEM/XDR，替代 Splunk Cloud 按 GB/天 阶梯计费 + QRadar 按 EPS 计费（2026-12 核对：Splunk Cloud 最低 5 GB/天 档 $2,049.30/GB/天/年 = $10,247/年，50 GB/天 = $63,250/年，100 GB/天 = $101,200/年，加 Enterprise Security Essentials = $177,100/年；QRadar 单台 500 EPS + 10K FPM = $12,074/年），4C8G 单机 / 8C16G 多节点跑全栈，省 98-99.9%"
date: 2026-12-31T10:20:00+08:00
lastmod: 2026-12-31T10:20:00+08:00
slug: vps-wazuh-siem-selfhosted-splunk-qradar-alternative
tags:
  - "wazuh"
  - "siem"
  - "xdr"
  - "splunk-alternative"
  - "qradar-alternative"
  - "selfhosted"
draft: false
image: /images/posts/vps-wazuh-siem-selfhosted-splunk-qradar-alternative/featured.png
description: "Wazuh（wazuh/wazuh，2015 起 11 年维护、OSSEC 分叉，18,000+ stars（2026-12 多源快照 18,025-18,508），4.14.11 为当前稳定版（2026-11-25，2026 全年 3-8 周一 patch）、5.0.0 GA 2026-12-15 新引擎，许可 = GPLv2（4.x 主体）+ 5.0 分析引擎 AGPL-3.0-or-later + OpenSearch/OpenSearch Dashboards Apache-2.0，自托管无付费功能层、厂商只卖 Wazuh Cloud / Professional CTI feed / 商业支持）是 Splunk Cloud / IBM QRadar 的自托管替代。SIEM 是安全账单里最贵的"理所当然"一行：两家都按量计费且最低计费单位远高于小团队实际用量——Splunk Cloud 按 GB/天/年阶梯（G-Cloud 15 牌价 2026-01-27）：5-9 GB/天档 $2,049.30（最低 5 GB/天 = $10,247/年）、50-99 档 $1,265（= $63,250/年）、100-199 档 $1,012（= $101,200/年），SIEM 应用层 Enterprise Security Essentials 另按 $759/GB/天（100 GB/天全含 = $177,100/年）；QRadar 按 EPS+FPM 不按 GB：单台 500 EPS + 10K FPM = $12,074.40/年（社区版免费但 100 EPS 封顶）。自托管全含 = Hetzner 4C8G 单机（CX33 ~$97/年，官方最低 4 vCPU/8GB/50GB、1-25 代理 90 天保留 = 120GB）或 8C16G 多节点（CX43 ~$185/年，3 indexer + 2 manager 高可用）+ R2 备份（~$8/年）+ 域名（~$15/年）≈ $160/年（≤25 代理）→ $210/年（26-100 代理），1 人省 98%、50 台省 99.7%、100 台含 SIEM 应用层省 99.9%，账单不随日志量增长。30 分钟部署：官方 wazuh-docker 单机 compose（indexer + manager + dashboard 三容器）+ vm.max_map_count=262144 + 一行 curl 装 agent（-m 域名 -p 55000）；4 个检测能力一个 agent 全覆盖（FIM who-data / 漏洞检测 / COW 云配置审计 / 日志检测 + MITRE ATT&CK 映射）。4 个诚实限制（5.0 才 GA 两周且 4.x 无原地升级、需新栈迁移；RAM 硬下限 8GB 非树莓派级；AGPL-3.0 引擎网络 copyleft + 无厂商 SLA；检测规则价值 = 自己调、付费 CTI feed 才是"更快情报"）。4 条路线（Splunk 90 天内续期者：自建 + 并行 2 周 + 续期日前取消；QRadar 在保者：新 fleet 先上 Wazuh 续期再迁；零迁移小团队：agent 先跑 + Loki 并行；8C16G 全栈：Wazuh 多节点 + Uptime Kuma + Cloudflare Tunnel ~$210/年）。边界：要 24/7 SOC + 预置内容 + 电话支持 → Splunk/Sentinel；>500 代理 / >500 GB/天 企业量 → 云厂商 per-GB 折扣反超。"
---

# $10,247-177,100/年 → ~$160-210/年：VPS 自托管 Wazuh 开源 SIEM/XDR，替代 Splunk Cloud 按 GB/天 阶梯计费 + QRadar 按 EPS 计费（2026-12 核对：Splunk Cloud 最低 5 GB/天 档 $2,049.30/GB/天/年 = $10,247/年，50 GB/天 = $63,250/年，100 GB/天 = $101,200/年，加 Enterprise Security Essentials = $177,100/年；QRadar 单台 500 EPS + 10K FPM = $12,074/年），4C8G 单机 / 8C16G 多节点跑全栈，省 98-99.9%

这个系列拆 SaaS 账单拆到现在，轮到安全里最贵也最"藏"的一行——**SIEM（安全信息与事件管理）**。几乎所有中规模团队说"我们有 SIEM"时，背后都是 Splunk 或 QRadar 在按 **GB/天** 或 **EPS** 收钱——这是"账单休克"重灾区：最低计费单位就 5 GB/天（$10K/年），日志量每上一个档，账单跳一个档，想真当 SIEM 用（Enterprise Security 应用层）还得再买一份许可证。自托管的替代是 [Wazuh](https://github.com/wazuh/wazuh)（wazuh/wazuh，GPLv2 + 5.0 引擎 AGPL-3.0，2015 起 11 年维护、OSSEC 分叉、18,000+ stars、4.14.11 为当前稳定、5.0.0 于 2026-12-15 发布）——$0 许可，一台 4C8G VPS 全含 ~$160/年，一个 agent 同时覆盖 FIM + 漏洞检测 + 配置审计 + 日志检测 + MITRE 映射，**账单不随日志量增长**：[Loki](/zh/post/vps-loki-selfhosted-log-aggregation/) 解决了"日志聚合"，[Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/) 解决了"状态页"，SIEM 是安全账单里最后一块"贵得理所当然没人动"的骨头。

## 一、算账：Splunk / QRadar 2026 牌价怎么收钱

场景：一个 10-100 台端点（VPS、容器、CI runner、办公机）的团队，要集中日志 + FIM + 漏洞检测，现在付的是 Splunk Cloud 或 QRadar：

- **Splunk Cloud 2026-12 牌价**（Splunk 端客户牌价，经 G-Cloud 15 文件 2026-01-27，USD、按 GB/天/年、年约、按每日峰值计费）：
  - **最低计费单位 = 5 GB/天**（5-9 档 $2,049.30/GB/天/年）——就算你只灌 1 GB/天，也得按 5 GB/天 买 = **$10,246.50/年**
  - 10-19 档 $1,745.70；20-49 档 $1,518.00；**50-99 档 $1,265 → 50 GB/天 = $63,250/年**；**100-199 档 $1,012 → 100 GB/天 = $101,200/年**；500-999 档 $851 → 500 GB/天 = $425,500/年
  - **SIEM 应用层（Enterprise Security Essentials）另计**：100-199 档 +$759/GB/天/年 → 100 GB/天 = $1,012 + $759 = $1,771/GB/天 = **$177,100/年**（含 ES）
  - 含 90 天可搜索存储；加购可搜索 $690/500GB/年、归档 $276/block（恢复要 ≤24h、再搜索限 30 天）
  - **每个新数据源 / 噪声日都会把你顶到下一档**——这是"账单休克"的本质
- **IBM QRadar SIEM 2026-12 牌价**（AWS Marketplace，各渠道仅报价、无公开 per-GB）：
  - **按 EPS（events/sec）+ FPM（flows/min）计费，不按 GB**：1 台 SIEM unit = **500 EPS + 10,000 FPM = $12,074.40/年**；量大就加 unit
  - 社区版免费（100 EPS 封顶）——够单机 demo，但没保留、没中央 dashboard
- **Microsoft Sentinel**（参考）：50 GB/天 促销档 = $58,856/年，100 GB/天 承诺档 = $108,040/年

算账（牌价 × 年约 vs 自托管，均取首年全价、不含任何折扣）：

| 车队规模（端点数） | 日日志量 | Splunk Cloud（2026-12 牌价） | 年成本 | 自托管 Wazuh（全含） | 省 |
|---|---|---|---|---|---|
| 1-25 台 | ~1-5 GB/天 | 最低 5 GB/天 @ $2,049.30/GB/天 | **~$10,247/年** | **~$160/年** | 98% |
| 26-50 台 | ~5-50 GB/天 | 50 GB/天 @ $1,265/GB/天 | **~$63,250/年** | **~$210/年** | 99.7% |
| 51-100 台 | ~50-100 GB/天 | 100 GB/天 @ $1,012/GB/天 | **~$101,200/年** | **~$210/年** | 99.8% |
| 51-100 台 + SIEM 应用层 | 100 GB/天 | + ES Essentials $759/GB/天 | **~$177,100/年** | **~$210/年** | 99.9% |

QRadar 同表：26-50 台（~500 EPS）= 单台 **$12,074.40/年** vs 自托管 Wazuh ~$160/年 → 省 98.7%。

注意两点：其一，**Splunk 是"日峰值 GB × 年约" + "SIEM 应用层"双份计费**——你不只为存日志付钱，还为"用 SIEM"付钱；其二，**最低计费单位（5 GB/天、500 EPS）远超小团队实际用量**——账单休克的本质不是"用得多贵"，而是"用得少也贵"。自托管 Wazuh 账单固定 ~$160-210/年，不随日志量涨，也没人给你的日志计量。

自托管全含成本（Hetzner 2026-12 牌价，4 月 / 6 月涨价后）：

- **Hetzner 4C8G VPS（CX33，~$97/年）**：官方单机最低 = 4 vCPU / 8 GB / 50 GB；1-25 代理 + 90 天保留 = 120 GB 盘（加 ~$40/年 卷）
- **Hetzner 8C16G VPS（CX43，~$185/年）**：26-100 代理 / 多节点高可用 = 3 indexer + 2 manager + dashboard
- **R2 备份 ~$8/年**：每日 OpenSearch 快照 + `./etc`（规则 / 代理 / 密钥）加密上传
- **域名 ~$15/年**：wazuh.example.com，dashboard 走 nginx 反代
- **$0 许可**：GPLv2（4.x）/ AGPL-3.0 引擎（5.0）商用自托管免费（代价见"诚实限制"第 3 条）

**合计 ≈ $160/年（4C8G，≤25 代理）→ 26-100 代理 ≈ $210/年（8C16G）**。车队从 25 台涨到 100 台：Splunk 账单从 $10,247 跳到 $101,200-177,100（10-17×），自托管账单从 $160 涨到 $210（+31%）。

## 二、Wazuh 是什么：四件套的开源 SIEM + XDR 栈

- **wazuh/wazuh，GPLv2（4.x 主体）+ 5.0 引擎 AGPL-3.0-or-later + OpenSearch/Dashboards Apache-2.0**（全是 OSI 批准的开源——注意 5.0 引擎是 AGPL 网络 copyleft，见限制 3）。2015 从 OSSEC（进入维护模式的 HIDS）分叉，**仓库 11 年维护**，**18,000+ stars（2026-12 多源快照 18,025-18,508）、2,700-2,900 forks**
- **当前稳定 4.14.11（2026-11-25）**，2026 全年 4.14 线每 3-8 周一 patch；**5.0.0 GA 2026-12-15**（新引擎、检测移入 indexer、agent 协议升 HTTPS + token 注册、**4.x 无原地升级**）
- **四个组件**：**agent**（Linux/Windows/macOS/容器，轻量 C 二进制）→ **manager**（归一化、告警关联、FIM、漏洞检测）→ **indexer**（OpenSearch，存储 + 检测规则执行，JVM heap 默认 2 GB）→ **dashboard**（OpenSearch Dashboards，可视化 + MITRE 映射）
- **一个 agent 四项检测**：**FIM**（文件完整性 + who-data，谁改了什么、什么时候）、**漏洞检测**（OS + 包 + 应用 CVE 匹配）、**COW / 云配置审计**、**日志检测**（syslog / Windows 事件 / JSON，内置数千规则 + MITRE ATT&CK 映射）
- **厂商变现方式**：自托管**没有付费功能层**——Wazuh Inc. 卖 **Wazuh Cloud**（托管）、**Professional CTI feed**（付费威胁情报、内容更新更快）、商业支持；自托管版功能完整，没有"付费解锁"

## 三、部署：4C8G 单机 compose（~30 分钟）

Hetzner 4C8G（CX33，~$97/年）+ Docker，官方 wazuh-docker 快速上手路径：

```sh
# 0. 内核参数（OpenSearch indexer 硬要求，Linux 默认 65530 不够）
sudo sysctl -w vm.max_map_count=262144
echo 'vm.max_map_count=262144' | sudo tee -a /etc/sysctl.d/99-wazuh.conf

# 1. 装 Docker（已有则跳过）
bash <(wget -qO- https://get.docker.com)

# 2. 官方单机 compose（indexer + manager + dashboard 三容器，/etc + /var 持久化）
git clone --depth 1 --branch v4.14.11 https://github.com/wazuh/wazuh-docker
cd wazuh-docker
sudo sh install.sh wazuh-single
```

端口与防火墙（UFW）：

| 端口 | 协议 | 用途 | 不用就关 |
|---|---|---|---|
| 55000 | TCP | agent ↔ manager 通信（4.x） | — |
| 1514 / 1515 | TCP | agent 通信 / 注册 | — |
| 514 | UDP | syslog 远程输入 | **不用就关** |
| 9200 | TCP | indexer（OpenSearch），**仅内网** | **不要对公网暴露** |
| 443 | TCP | dashboard（nginx 反代） | — |
| 5601 | TCP | dashboard 直连 | **用 443 反代就关** |

```sh
sudo ufw allow 443/tcp
sudo ufw allow 55000/tcp
sudo ufw allow 1514:1515/tcp
sudo ufw deny 9200
sudo ufw enable
```

**安全细节**：9200（indexer）是**数据面**——对公网暴露 = 任何人可读全部安全日志 + 可删索引。生产里 dashboard + 55000 走反代（nginx / Caddy）+ **IP 白名单或 mTLS**，用 [Cloudflare Tunnel](/zh/post/vps-cloudflare-tunnel-zero-trust/) 把 55000 放进零信任网络；5601 不要暴露。

Agent 接入（一条命令）：

```sh
curl -so wazuh-agent.sh https://packages.wazuh.com/4.14/wazuh-agent.sh
sudo sh wazuh-agent.sh -m wazuh.example.com -p 55000
```

1. **首次注册**会打印 manager auth key，存好，每个 agent 复用；5.0 起升级为 **token 注册 + HTTPS 1517**，不再共用密码（安全改进之一）
2. **FIM**：在 dashboard 配受监控目录（如 `/etc`、`/root/.ssh`、web 根目录），who-data 记录谁在何时改了什么
3. **漏洞检测**：首次 feed 加载 15 GB → 几分钟到 ~2h，日志显示 feed 加载完之前 Vulnerability tab 是空的（正常现象，不是坏了）
4. **备份**：每日 OpenSearch 快照 + `./etc`（规则 / 代理 / 密钥）加密传 R2；升级 = 钉版本 tag 重装，**5.0 需新栈安装**（无原地升级）

## 四、4 个诚实限制

1. **5.0 才 GA 两周 + 4.x 无原地升级**：5.0.0（2026-12-15）是新引擎（AGPL-3.0），**4.x → 5.0 不能原地迁移**，要新栈重建 + agent 重新接入；4.x 的自定义规则 / 解码器迁 5.0 要重写（检测规则改 Sigma 格式 YAML）。生产钉 **4.14.11**（久经考验），5.0 放 lab 验证。
2. **不是"树莓派"工具，RAM 是硬下限**：官方单机最低 = 4 vCPU / 8 GB / 50 GB，indexer JVM heap 2 GB，`vm.max_map_count` 必须调到 262144；1-25 代理 + 90 天保留 = 120 GB 盘。这是本系列里**资源吃得最狠**的一个——2C4G 跑不动。
3. **AGPL-3.0（5.0 引擎）网络 copyleft + 无厂商 SLA**：自托管内部商用免费；但把**改过的** Wazuh 作为网络服务对外部客户提供，须公开修改部分源码（纯自用无此义务）。无电话支持，社区 + Wazuh Cloud；VPS 就是你的 NoC，把 indexer 放**与 agent 不同的 provider / region**（同机房全灭则两头皆黑）。
4. **检测规则的价值 = 你的活**：Wazuh 内置数千规则 + MITRE 映射，但"Professional CTI feed"（更快情报）是付费加购；误报调优、runbook、值守都是你自己的事。你放弃的是 Splunk / Sentinel 的预置内容 + 24/7 SOC。

## 五、4 条迁移路线

- **路线 1：Splunk Cloud 90 天内续期（最省钱）**：自建 Wazuh → 并行 2 周（确认 FIM / 漏洞 / 日志检测都接上、调误报）→ **续期日前取消**（Splunk 年约不按剩余月份退款，错过窗口 = 白付一年）。首年 5 GB/天 档 $10,247 → ~$160（省 98%）。
- **路线 2：QRadar 在保（企业报价）**：500 EPS / 10K FPM 单台 $12,074/年，自托管 ~$160-210/年；企业合同在保就先把新 fleet 上 Wazuh，续期时再迁，别动在保 appliance。
- **路线 3：零迁移小团队（≤25 端点）**：先在现有 VPS + [Loki](/zh/post/vps-loki-selfhosted-log-aggregation/) 上装 Wazuh agent 免费跑 2 周（agent 是轻量 C 二进制，CPU <1%）；觉得值再补一台 4C8G 跑 indexer。
- **路线 4：8C16G 全栈安全后厨（~$210/年）**：Wazuh 多节点（3 indexer + 2 manager，高可用）+ [Uptime Kuma](/zh/post/vps-uptime-kuma-monitoring/)（状态页）+ [Cloudflare Tunnel](/zh/post/vps-cloudflare-tunnel-zero-trust/)（零信任入口），三件套全挂一台 8C16G，比 Splunk 最低档还便宜一个数量级。

## 六、什么时候留在 SaaS

- 要 **24/7 SOC + 预置内容 + 电话支持**：Splunk Cloud / Microsoft Sentinel——合规与外包监控值这个钱；自托管 = 社区 + 自己值守
- 多 region + 要求**全球日志聚合 / 低延迟**：Splunk 的全球 ingest 网络仍占优；自托管可加多 region indexer + R2 跨区复制
- **>500 端点 / >500 GB/天 企业量**：自托管多节点 indexer 的规模效应有限，Splunk 的 per-GB 牌价随量下降（500-999 档 $851/GB/天），临界点就在这附近
- 纯**单机 demo / 测试**：QRadar 社区版（100 EPS 免费）或 Wazuh agent 单机就够，不用起整栈

**数字回顾**：1-25 台 $10,247/年（Splunk 最低档）→ ~$160/年（省 98%）；50 台 $63,250/年 → ~$210/年（省 99.7%）；100 台含 SIEM 应用层 $177,100/年 → ~$210/年（省 99.9%）。SIEM 是安全账单里最"贵得理所当然"的一行——per-GB 账单休克的本质是"用得少也贵"，自托管 Wazuh 是第一个"日志量不涨账单"的选项。

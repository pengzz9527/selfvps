---
title: "$480-2,400/年 → ~$100/年：VPS 自托管 Excalidraw 开源白板，替代 Miro 按人头税 + FigJam 坐席捆绑，2C4G 单机从单人用到团队实时协作，省 80%-96%"
date: 2026-12-26T10:20:00+08:00
lastmod: 2026-12-26T10:20:00+08:00
slug: vps-excalidraw-selfhosted-miro-whiteboard-alternative
tags:
  - "excalidraw"
  - "whiteboard"
  - "miro-alternative"
  - "figjam-alternative"
  - "docker"
  - "selfhosted"
draft: false
image: /images/posts/vps-excalidraw-selfhosted-miro-whiteboard-alternative/featured.png
description: "Excalidraw（excalidraw/excalidraw，MIT，开源虚拟白板：手绘风格 + 无限画布 + 端到端加密协作 + local-first）在 2C4G VPS 上 $0 许可替代白板 SaaS 按人头税：Miro 2026-12 牌价（miro.com/pricing，第三方 2026-10/12 快照交叉核对：Free 0 美元但 3 块可编辑白板封顶，Starter $8/座/月年付 = $96/座/年，Business $20/座/月年付 = $240/座/年，Enterprise 报价制 30 座起），FigJam 不单独卖、绑 Figma 坐席制——5 人团队 Miro Starter ≈ $480/年、Business ≈ $1,200/年，10 人 Business ≈ $2,400/年；自托管 = Hetzner 2C4G（~$80/年）+ R2 备份（~$5/年）+ 域名（~$15/年）≈ $100/年全含，省 80%-96%。15 分钟部署：官方 excalidraw/excalidraw 镜像一条 docker run（无 analytics/tracking，内置 PWA 离线）+ Caddy 反代。4 个诚实限制（官方预构建镜像 = 单人 local-first：无账号/无共享链接/协作需另跑 excalidraw/excalidraw-room；E2EE 双刃剑 = 服务端备份救不回板面内容，真实恢复靠 .excalidraw 开放 JSON 导出 + MinIO/R2 桶复制；浏览器 localStorage 配额 ~5MB = 大图 base64 撑爆，贴前压缩或开 S3 持久化；无账号层 = 拿到 URL 就能看，内部图必须 Tailscale 或 Caddy basic auth/Authentik 挡在公网外）。4 条团队路线（.excalidraw 开放格式文件交换 + Obsidian 插件；官方 room server pm2 cluster；社区 excalidraw-docker 全家桶 client+room+json+MinIO；先自托管后按需切 Excalidraw+）。边界：≤20 人内部图 / 低 SLA → 自托管；外部客户上板 + SSO/审计 → Miro Business/Excalidraw+；要 AI 特征（text-to-diagram 50 credits/座/月）→ 商用。"
---

# $480-2,400/年 → ~$100/年：VPS 自托管 Excalidraw 开源白板，替代 Miro 按人头税 + FigJam 坐席捆绑，2C4G 单机从单人用到团队实时协作，省 80%-96%

这个系列把 SaaS 人头税拆到这里，剩下的一笔是**白板/协作画的按座税**——架构评审、设计冲刺、onboarding 培训，团队每周在 Miro 上画几百张图，账单却按人头收：Miro Business 10 个人一年 $2,400。Excalidraw（excalidraw/excalidraw，MIT）是开源虚拟白板：手绘风格（降低"画得丑"的心理门槛）、无限画布、**端到端加密**实时协作、local-first 自动存浏览器。核心功能 $0 许可，2C4G VPS 一台跑下单人到团队全场景，全含成本 ~$100/年。

## 一、算账：Miro / FigJam 2026-12 牌价怎么收钱

场景：一个 5-10 人团队，日常架构评审 + 设计工作坊，现在付的是：

- **Miro 2026-12 牌价**（miro.com/pricing，第三方 2026-10/12 快照交叉核对）：
  - **Free $0**：不限成员，但**只有 3 块可编辑白板**——超过 3 个并行项目就得买座
  - **Starter $8/座/月（年付）/ $10/座/月（月付）**：无限白板、私有板、访客可编辑，25 AI credits/座/月
  - **Business $20/座/月（年付）/ $25（月付）**：无限 workspace、SAML SSO、4,700+ 形状库（UML/AWS/BPMN）、Jira/Asana/Linear 双向集成，50 AI credits/座/月
  - **Enterprise 报价制**：30 座起、SAML + SCIM + 审计日志
- **FigJam**：不单独卖，绑在 Figma 坐席制里——哪怕只需要白板，也得按 Figma 付费席位（editor 级）付钱，免费档限制可新建文件数；只想要白板却买整套 Figma 坐席是纯浪费
- **Mural / Lucidboard / Whimsical**：同一套按人头模型，牌价相近（$10-30/座/月），不逐一展开

算账（年付价 × 人数 × 12）：

| 团队规模 | Miro Starter | Miro Business | 自托管 Excalidraw（全含） |
|---|---|---|---|
| 5 人 | **$480/年** | $1,200/年 | **~$100/年** |
| 10 人 | $960/年 | **$2,400/年** | **~$100/年** |

自托管全含成本（Hetzner 2026-12 牌价）：

- **Hetzner 2C4G VPS（~$6-7/月 ≈ $80/年）**：Excalidraw 客户端是纯静态前端 + Node，空载 <100MB 内存，room server（Socket.IO）再吃 ~200MB，2C4G 绰绰有余；4C8G（~$150/年）留给一次性的 docker build 编译
- **R2 备份 ~$5/年**（.excalidraw 导出 + MinIO 桶复制）
- **域名 ~$15/年**（board.example.com 一条 A 记录）

**合计 ≈ $100/年 → 5 人省 79%（$480→$100），10 人省 96%（$2,400→$100）**。成员从 5 涨到 20，Miro 账单翻 4 倍，自托管账单不动——白板是"画完就走"的过程资产，没有 per-seat 理由收钱。

## 二、Excalidraw 是什么：MIT 的 local-first 白板

- **手绘风格**：图形、箭头、文字都带"手抖"抖动效果，画出来的架构评审图比规整 UML 工具心理门槛低得多——这是它区别于 draw.io/PlantUML 的根本：白板不是出图工具，是**讨论工具**
- **local-first**：自动存浏览器 localStorage，断网可用（PWA），无账号也能单人用；文件是 **`.excalidraw` 开放 JSON 格式**，版本控制直接进 git
- **端到端加密协作**：开协作房间时内容在客户端加密，room server 只转发密文——自托管后你的白板内容不经过任何第三方
- **Mermaid 直接可编辑**：粘贴 Mermaid 定义生成可继续编辑的图形（mermaid-to-excalidraw）；粘贴表格数据出柱状/折线/雷达图
- **公共图形库**：libraries.excalidraw.com（AWS 图标、K8s 拓扑等），团队自建库复用
- **导出**：PNG / SVG / 剪贴板 / .excalidraw，白板进 git 仓库或文档站零成本
- **背书**：Google Cloud Architecture Center、Notion、Obsidian（插件）、Replit 都在集成 Excalidraw 引擎

## 三、15 分钟部署：官方镜像 + Caddy

基线：Ubuntu 24.04、Hetzner 2C4G、域名 `board.example.com`（A 记录）、防火墙开 `80/443`。

**1. 官方镜像一条命令（官方 docs 原样）**

```bash
docker run --rm -di --name excalidraw -p 5000:80 excalidraw/excalidraw:latest
```

镜像**不含 analytics 和任何 tracking**（官方明确说明），自带 PWA（手机浏览器加到主屏可用）。生产用 compose 包一层自动拉起：

```yaml
# docker-compose.yml
services:
  excalidraw:
    image: excalidraw/excalidraw:latest
    container_name: excalidraw
    ports:
      - "127.0.0.1:5000:80"
    restart: always
```

**2. Caddy 反代 + HTTPS（Let's Encrypt 自动）**

```
board.example.com {
    reverse_proxy 127.0.0.1:5000
}
```

**3. 验证**

- 浏览器开 `https://board.example.com/` → 画个框 → 断网重开（PWA 缓存）→ 刷新，图还在（localStorage 自动保存）
- 导出 `.excalidraw` JSON 进 git 仓库验证开放格式
- 手机 4G 打开同一 URL 可看（PWA 可用，手指手绘体验一般，建议平板或桌面为主）

## 四、团队协作怎么落地（官方镜像的诚实边界）

官方文档明说：**当前自托管实例不支持 sharing 和 collaboration 功能**——没有账号、没有共享链接、协作房间在自托管版不生效（团队托管版在 excalidraw.com / Excalidraw+）。四条路线按需求递增：

**路线 A：文件交换（零额外组件，个人/小团队够用）**
`.excalidraw` 是开放 JSON，直接发 git 仓库 / 网盘 / Obsidian（Obsidian Excalidraw 插件白板直接进笔记库）；评审会主持人开 excalidraw.com 协作、结束后导出 JSON 归档到 VPS——混合用法，历史资产沉淀在自己服务器。

**路线 B：官方 room server（实时协作，中等复杂度）**
协作后端是独立仓库 `excalidraw/excalidraw-room`（Socket.IO，官方支持 pm2 cluster 模式水平扩展）。关键点：**官方 Docker 镜像是预构建静态前端，不指向你的 room server**——要用自建 room 需要自己构建 client（repo 根目录 `yarn && yarn build`，把 room 端点写进构建 env）或走路线 C。

**路线 C：社区全家桶（client + room + 文件服务 + MinIO 一键栈）**
`madawei2699/excalidraw-docker` 把 client（S3 持久化 + room 端点构建好）、excalidraw-room、excalidraw-json（S3 文件分享服务）、MinIO、nginx 全装下，S3 变量开箱即用：

```bash
EXCALIDRAW_S3_ENDPOINT=http://minio:3000
EXCALIDRAW_S3_BUCKET_NAME=excalidraw
EXCALIDRAW_S3_ACCESS_KEY_ID=<固定随机串>
EXCALIDRAW_S3_SECRET_ACCESS_KEY=<固定随机串>   # 重启间别改，桶首次启动自动初始化
```

代价：client 要一次性 docker build（~10-20min，建议 4GB+ 内存；2C4G 加 4GB swap 或上 4C8G 构建完再压回去）。

**路线 D：先自托管，规模上来切 Excalidraw+**
官方商业托管团队版（workspace/SSO/审计/呈现模式），编辑器同源；内部图自托管省钱，对外正式交付要 SSO+审计再买 Plus，`.excalidraw` 开放格式两边通用，不锁死。

## 五、4 个坑

1. **官方镜像 ≠ 团队版 Miro**。跑完第三节就是单人 local-first 白板：无账号、无共享链接、无协作房间。想要"团队实时共画"必须路线 B/C——部署前先想清楚要哪档，别上线后发现"协作怎么没了"。
2. **E2EE 是双刃剑：服务端备份救不回板面**。协作流量端到端加密，room server 只存密文，`docker volume` 备份不等于内容备份。真实恢复链 = 定期导出 `.excalidraw`（明文开放 JSON）+ MinIO 桶开 R2 跨区复制（`mc replicate` 一条命令），团队定"重要评审图当天导出归档"的规矩，比任何服务端备份都可靠。
3. **浏览器 localStorage 是隐形容量墙**。local-first 自动保存走 localStorage，单 origin 配额 ~5MB（因浏览器而异）：一张 2MB 截图 base64 后 2.7MB，两块大板就爆配额，症状是"图突然不自动保存了"。对策：贴前压到 500KB 内、走路线 C 的 S3 持久化（大文件存 MinIO 不占浏览器配额）、大板定期导出落盘。
4. **没有账号 = 没有权限层**。自托管版任何人拿到 URL 就能打开画板，内部架构图上公网等于裸奔。挡法三选一：整站进 [Tailscale](/zh/post/vps-tailscale-zero-config-remote-access/) 内网（最简）、Caddy 加 basic auth（够用）、[Authentik](/zh/post/vps-authentik-selfhosted-sso-gateway/) OIDC 代理（和 SSO 体系打通，推荐）。

## 六、版本注与边界

**版本注**：官方镜像跟主仓库 `excalidraw/excalidraw`（app 与编辑器 SDK 同仓），**没有 stable/edge 渠道**，`:latest` 随 release 滚动。建议升级后冒烟（开板、断网恢复、导出）再推全团队；room server 无独立版本线，跟主仓。注意 Excalidraw+ 是另一条产品线，自托管镜像不含 Plus 功能（AI 特征/MCP/呈现模式都在 Plus 里）。

**边界（什么时候别自托管）**：

- **≤20 人内部图、低 SLA、图是过程资产** → 自托管，$100/年全含，本文方案
- **外部客户要上你的板 + SSO/审计/SLA** → Miro Business（$20/座）或 Excalidraw+，别拿自托管扛合规
- **重度依赖 Miro 资产库（4,700+ 形状、Jira/Asana 双向同步）或 AI 特征（text-to-diagram 50 credits/座/月）** → 商用，自托管的公共图形库覆盖不到企业级模板深度
- **白板重度使用（每天 4 小时以上协作）** → 先 Miro Free（3 板）验证使用强度，不够再决定买哪边

迁移成本 ≈ 0：白板是过程资产不是存量资产，Miro 历史板**不迁移**（导出 PNG 归档关键板即可），团队习惯才是真实迁移成本——手绘风格上手 10 分钟，把 `board.example.com` 发群里、取消 Miro 账单，15 分钟收工。

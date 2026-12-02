---
title: "AWS IoT 按设备收钱、HiveMQ 云 $50-250/月？Mosquitto MQTT Broker 30 分钟上 1C1G VPS"
date: 2026-12-02
slug: vps-mosquitto-selfhosted-mqtt-broker
tags: ["VPS", "Mosquitto", "MQTT", "IoT", "自托管", "云省钱", "DevOps"]
draft: false
image: /images/posts/vps-mosquitto-selfhosted-mqtt-broker/featured.png
description: "Mosquitto 是 C 写的单进程 MQTT Broker（~5-30MB 内存），1C1G VPS 扛 1-3 万连接（QoS0/1 小包），$0 边际成本替代 AWS IoT Core / Azure IoT Hub / HiveMQ Cloud（$50-250/月），百台设备场景年省 $480-3000。含 2.x 默认禁匿名的 listener 配置、TLS+ACL+密码库、LWT 设备在线告警、Prometheus 内置指标、桥接 NATS JetStream、HA 双机与 5 个坑。"
---

# AWS IoT 按设备收钱、HiveMQ 云 $50-250/月？Mosquitto MQTT Broker 30 分钟上 1C1G VPS

设备上报、传感器流、边缘网关、内部事件总线——MQTT 是低带宽、高连接数场景的标准答案。但托管 Broker 的账单很难看：**AWS IoT Core 按设备连接数 + 消息量双重计费**（$0.0125-0.025/GB + 消息费），**Azure IoT Hub 按 B 层订阅**（$40 起），**HiveMQ Cloud / EMQX Cloud 起步 $50-250/月**。设备一多，账单随连接数线性涨，而你需要的其实只是一个会 PUBLISH/SUBSCRIBE 的端口。

**Mosquitto** 是 Eclipse 基金会出品的 C 单进程 Broker，一个 ~2MB 的二进制就能跑：百台设备场景内存 **~5-30MB**，1C1G VPS 实测可稳定扛 **1-3 万连接**（QoS0/1、KB 级 payload），边际成本 $0。协议、客户端 SDK、生态（paho、mqtt.js、Node-MQTT、Eclipse Paho Android…）全部不变，你把设备端 URL 指过来就行。

## 一、成本账：先算清楚再动手

场景：自有 1C1G VPS（$3-5/月，跑着其他服务）+ 百台 IoT/边缘设备，上报 ~1-10 条/分钟/设备，QoS1。

| 方案 | 月成本 | 备注 |
|------|:---:|------|
| AWS IoT Core | $10-80+ | 设备连接费 + 数据 $0.0125-0.025/GB + 消息费，双计费；出流量另算 |
| Azure IoT Hub（B1-B2） | $40-120 | 按消息数/设备数分层，超限加价 |
| HiveMQ Cloud | $50-250 | 托管集群，按节点数 |
| EMQX Cloud | $40-200+ | 同上，按 tier |
| **Mosquitto @ 现有 1C1G VPS** | **$0-5** | VPS 边际 $0；带宽按量或 1TB 包 |

结论：百台设备场景 **$40-120/月 → $0-5/月，年省 $480-1380**；千台以上差距拉得更开（托管按设备计费，自托管连接数只是内存里的几 MB/连接）。前提是你接受"VPS 挂了设备短暂断连"——设备端必须有重连 + QoS 保证（下一节的 LWT 还顺带把掉线变成告警）。

## 二、Mosquitto 是什么：架构决定它轻

| 组件 | 作用 | 说明 |
|------|------|------|
| `mosquitto`（C 单进程） | MQTT 3.1.1 + 5.0 Broker，默认 1883 | 2.x 版单线程热路径 + 线程池，1C 上 1-3 万连接无压力 |
| 内存 | 会话、订阅表、retained 消息 | 连接多时 ~50-200B/连接，1 万连接 ≈ 10-20MB |
| 磁盘（可选） | 离线 QoS1/2 队列 + retained（`persistence=true`） | 重启后离线客户端的消息补投 |
| TLS / ACL / 密码库 | 传输加密、主题级授权、`mosquitto_passwd` 文件 | 2.x 默认**禁用匿名**（比 1.x 安全得多） |

关键认知：Mosquitto 是**单节点、无内置复制**的 Broker（这点它不如 EMQX/HiveMQ 的集群版）。对绝大多数"百台设备 + 内部事件总线"场景完全够用，HA 方案在第六节给（双机互桥 + loop 防护），或直接把"事件落地"交给 NATS JetStream（本站有 [NATS 自托管文](/zh/post/vps-nats-jetstream-selfhosted-message-queue/)，Mosquitto 做边缘接入、JetStream 做持久化，各干各的）。

吞吐量边界：单核 ~5-10 万 msg/s（QoS0 小包）；要 100 万级吞吐或原生集群，选 EMQX/NATS，别硬上 Mosquitto。

## 三、30 分钟部署（Debian 12，1C1G VPS）

**1. 安装（apt 或源码，固定版本）**

```bash
apt-get update && apt-get install -y mosquitto    # Debian 12 为 2.0.x
# 需要 2.1+（内置 Prometheus metrics）就源码编译或换发行版源
mosquitto -v
```

**2. 账号 + ACL（`/etc/mosquitto/conf.d/broker.conf`）**

```conf
# 全局：2.x 默认已禁用匿名，这里显式声明
allow_anonymous false
max_inflight_messages 20          # QoS1 单客户端未确认上限（防队列膨胀）
max_queued_messages 1000         # 离线队列上限（防磁盘写满）
persistence true
persistence_location /var/lib/mosquitto/
log_dest stdout
log_dest file /var/log/mosquitto/mosquitto.log

# 主 listener：TLS 8883（设备走这里）
listener 8883 0.0.0.0
protocol mqtt
certfile /etc/ssl/mosquitto/server.crt
keyfile  /etc/ssl/mosquitto/server.key
tls_version tlsv1.2
password_file /etc/mosquitto/passwd.txt

# WebSocket 9001：浏览器客户端（mqtt.js），同样 TLS + 认证
listener 9001 127.0.0.1
protocol websockets
# 9001 只绑 loopback，由 Caddy/Nginx 反代 + TLS 对外
```

```bash
# 建密码库：broker_admin（管理/桥接用）、iot-device（设备默认）
mosquitto_passwd -c /etc/mosquitto/passwd.txt iot-device
mosquitto_passwd /etc/mosquitto/passwd.txt broker_admin
```

ACL（`/etc/mosquitto/acl.conf`，`password_file` 之外加 `acl_file /etc/mosquitto/acl.conf`）：设备只能写自己的命名空间——

```
# 设备 iot-device：只能读写 devices/iot-device/#
user iot-device
topic readwrite devices/iot-device/#

# 管理账号可读全量 + 写 $SYS 之外的一切
user broker_admin
topic read #
```

**3. systemd + cgroup 限额 + 加固**

Debian 的 `mosquitto.service` 已存在，追加 drop-in：

```ini
# /etc/systemd/system/mosquitto.service.d/limits.conf
[Service]
MemoryMax=192M
CPUQuota=80%
```

`systemctl daemon-reload && systemctl restart mosquitto`，`ss -tlnp | grep -E '8883|9001'` 应见 0.0.0.0:8883 与 127.0.0.1:9001。防火墙只放行 8883（TCP），**1883 明文端口默认不开**。

**4. 冒烟测试**

```bash
# 终端 A 订阅，终端 B 发布（paho 或 mosquitto_pub/sub）
mosquitto_sub -h 127.0.0.1 -p 8883 -u iot-device -P *** --cafile /etc/ssl/mosquitto/ca.crt -t 'devices/iot-device/#' -v
mosquitto_pub -h 127.0.0.1 -p 8883 -u iot-device -P *** --cafile /etc/ssl/mosquitto/ca.crt -t 'devices/iot-device/temperature' -m '23.5' -q 1
```

设备端只需把 broker URL 换成 `mqtts://pw.yourdomain.com:8883`（或 wss:// 走 9001）+ 证书 + 账号，SDK 全部不用动。

## 四、设备在线性：LWT 把"掉线"变成告警

MQTT 的 Last Will and Testament 是天然的设备心跳：设备注册时声明 LWT 主题与报文，**异常断连**时 Broker 替它发布——Broker 就是最可靠的"在线判定器"（TCP 半开连接检测不到，LWT 能）。

```python
# 设备端（paho）注册时
client.will_set("devices/iot-device/status", json.dumps({"state":"offline","ts":time.time()}), qos=1, retain=True)
client.on_connect 里发布 {"state":"online"}
```

Broker 侧订阅 `devices/+/status`（`retain=True` 保证新订阅者立刻拿到最后状态），转发给本站 [Healthchecks](/zh/post/vps-healthchecks-selfhosted-cron-monitoring/) 的 heartbeat 或 Kuma 的 push：

```bash
mosquitto_sub -t 'devices/+/status' -v | while read topic payload; do
  case "$payload" in
    *offline*) curl -fsS -X POST "https://hc.yourdomain.com/ping/dev-$(echo $topic | cut -d/ -f2)" ;;
    *online*)  curl -fsS "https://hc.yourdomain.com/pong/dev-$(echo $topic | cut -d/ -f2)" ;;
  esac
done
```

效果：某设备 >2 分钟没 heartbeat → Healthchecks 推 Telegram；全部设备掉线（VPS 网络故障）→ 同时告警，一眼区分"单设备故障"和"Broker 故障"。

## 五、监控与告警（Mosquitto 2.1+ 内置 Prometheus）

2.1+ 内置 metrics，不用 exporter：

```conf
metrics true
metrics_port 9000        # 只绑 loopback，由同机 node_exporter/Prometheus 抓取
```

`curl 127.0.0.1:9000/metrics` 直接有 `mosquitto_clients_connected`、`mosquitto_msgs_received`、`mosquitto_msgs_stored`、`mosquitto_topic_count` 等。告警规则：

| 指标 | 告警 | 级别 |
|------|------|------|
| `mosquitto_clients_connected` 环比 -50%（15min） | 设备群掉线 | critical |
| `mosquitto_msgs_stored`（离线队列）> 10 万 | 队列积压，补投风暴前兆 | warning |
| 磁盘 /var/lib 使用率 | > 80% | critical（persistence 写满即停） |
| `/metrics` 抓取失败 | 服务挂了 | critical（Kuma TCP 8883 兜底） |

## 六、HA 与数据落地（单机的边界与解法）

1. **双机互桥**（零改动方案）：两台 VPS 各跑一个 Mosquitto，互相 `bridge` 指向对方（`remote_hostname` + 独立 bridge 账号，**主题过滤 + 防 loop**：bridge 客户端只转发非本桥发布的话题，配合 `cleansession false`）。任一节点挂，设备自动重连到另一个，秒级切换。
2. **Mosquitto → NATS JetStream**（推荐，本站有专文）：Broker 做边缘接入（TLS/ACL/LWT），事件经 Mosquitto 2.x 的 `outgoing` bridge 或独立 bridge 服务落到 JetStream 持久化流——**MQTT 侧无状态、JetStream 侧有 replay/保留策略**，磁盘预算与保留期都归 JetStream 管。
3. **接受 SPOF + 设备侧重设计**：全部设备 QoS1 + clean_session=false + 本地缓存（掉 Broker 先写设备闪存，恢复补投），Broker 挂了 10 分钟对业务无损。小团队最省事。

## 七、5 个坑

1. **沿用 1.x 教程开 `allow_anonymous true` + 明文 1883 公网**。匿名 MQTT 公网 = 谁都能往你的 `$SYS`/业务主题注入假数据。2.x 默认已禁匿名，但升级时很多人顺手改回去。铁律：8883 TLS + 账号 + ACL 命名空间，1883 不出防火墙。
2. **离线队列写满磁盘**。一个僵尸设备（连着但从不消费 QoS1）+ `max_queued_messages` 不设限 = `/var/lib` 膨胀到 broker 拒绝启动。上面配置的两个上限是保命的；再加磁盘告警。
3. **retained 消息泄漏**。`retain=true` 的报文按主题键驻留内存/磁盘，直到被同主题新报文覆盖或清空。"每请求一个动态 key" 的 retain 用法会无限堆积——retained 只给"last-value"语义的主题，并配定期清理脚本（`mosquitto_pub -t 'x' -m '' -r` 清空）。
4. **桥接 loop**。双机互桥时 bridge 把对方转来的消息又转回去，流量对倒。解法：bridge 客户端只订阅业务主题、不订阅自己发布的，且 `cleansession false` + 独立 bridge 账号 ACL 限定主题。
5. **MQTT 3.1.1/5.0 客户端混战**。老设备只讲 3.1.1、新 SDK 默认 5.0：显式 `protocol_versions 3,5`（或全开 3,4,5），否则部分设备连接被拒且日志只给一句 "connection refused"。升级前用 `mosquitto_sub -v 5` 与新客户端各验一遍。

## 八、边界：什么时候留在托管

- **需要原生集群/百万连接/跨区容灾**：EMQX 集群或 HiveMQ Cloud，Mosquitto 没有内置复制，双桥只是"尽力"。
- **设备固件完全不可控**（只能走某云 IoT 平台 API 的场景）：自托管要求你改设备/网关端点，纯 SaaS 绑定设备改不了。
- **合规**（设备数据必须落在某云某区）：用该云托管 Broker，成本换合规。
- **混合模式（推荐）**：设备默认打 Mosquitto（$0），关键链路双写云端托管（保命通道），云端降为低 QoS 兜底，账单砍到 1/10。

---

*本文基于 Mosquitto 2.1.x / MQTT 3.1.1+5.0 与 2026-12 各云厂商公开定价（约数，以官网为准）。*

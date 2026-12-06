---
title: "Embedding/Rerank API 按量计费、数据出境？BGE 向量 + Reranker 上 1C2G VPS，$0 本地语义检索"
date: 2026-12-06
slug: vps-bge-embeddings-reranker-semantic-search
tags: ["VPS", "BGE", "fastembed", "Reranker", "语义检索", "RAG", "FAISS", "AI", "自托管", "云省钱"]
draft: false
image: /images/posts/vps-bge-embeddings-reranker-semantic-search/featured.png
description: "BGE-small 向量模型（ONNX，~300MB）+ bge-reranker-base（~700MB）+ FAISS flat 在 1C2G VPS 上跑两级语义检索管线，$0 边际成本替代 OpenAI text-embedding-3-small（$0.02/1M tokens）+ Jina/Cohere rerank（按量），语料与查询不出内网。OpenAI 兼容 /v1/embeddings，现有 SDK 一行换 base_url；512 字符分块 + 向量 top-100 召回 + rerank top-20 精排；systemd cgroup 1.8G 硬顶 + Caddy 回环暴露 + API key；5 个坑（bge 查询 instruction 前缀漏加召回崩、FAISS L2 与 IP 搞反、reranker 吃 CPU 并发堆积、索引不落盘、8000 裸跑公网）；边界：>50 万 chunks / 多语强需求 / P99<100ms 实时 → 回 API 或上 GPU。"
---

# Embedding/Rerank API 按量计费、数据出境？BGE 向量 + Reranker 上 1C2G VPS，$0 本地语义检索

做 RAG、语义搜索、日志/工单/文档相似检索，标准姿势是调 **OpenAI embeddings + Jina/Cohere rerank** 两段 API。问题不只在钱：

- **数据出境**：你的内部文档、工单、日志原文被发往第三方 API，合规/安全团队会卡你；
- **按量计费 + 限流**：突发批量（比如一次导入 10 万 chunk）撞 rate limit，账单还随用量线性涨；
- **延迟不稳**：检索质量取决于 rerank 那 20 个 pair 的延迟，API 抖动直接拖垮 P99。

而这条管线其实很吃资源：**两级检索（粗排向量召回 + 精排 cross-encoder）在 1C2G CPU VPS 上就能完整跑**——BGE-small 向量模型 ONNX 量化后 ~300MB，bge-reranker-base ONNX ~700MB，FAISS flat 检索 5 万向量 <5ms。整包 $0 边际成本，语料和查询全程不出内网。

> 诚实说在前面：如果你的月用量在几十万次 token 以内，**钱不是主要动机**——真正的动机是**数据主权（不出内网）+ 无限流 + 离线可用 + 延迟可控**。用量真的大到每月几十美元，自托管才同时省钱。本文按"数据不出内网"为主线写。

## 一、成本账：先算清楚再动手

场景：内部知识库 / 工单 / 日志相似检索，文档库 5-50 万 chunk（512 字符/chunk），日查询 1-5 万次。

| 方案 | 单价（约数） | 100 万 chunk 一次性 embedding | 日 5 万查询 × rerank top-20 | 数据 |
|------|:---:|:---:|:---:|:---:|
| OpenAI text-embedding-3-small | $0.02/1M tokens | ~$10（一次性 + 增量） | — | 出境 |
| Jina rerank（v1 base 档） | 约 $0.05/1M tokens | — | 月 ~$10-25 | 出境 |
| Cohere Rerank | ~$1/1K tokens | — | 月 ~$300+ | 出境 |
| **自托管 BGE-small + bge-reranker-base（挂在现有 VPS）** | **$0** | **$0** | **$0** | **不出内网** |

结论：**月用量 <50 万 token 时成本差是零头，动机是数据主权**；用量上规模或接多团队后，自托管同时省钱。下面的部署默认 1C2G VPS。

## 二、架构：两级检索为什么是标配

单段向量检索的问题是：bi-encoder（两侧独立编码）算得快但**相关性判别弱**，top-10 里混进一堆"沾边但不对"的。标准解法是两级：

1. **粗排（向量召回）**：BGE-small 把 query 和全部 chunk 编码成 512 维向量，FAISS `IndexFlatIP` 暴力内积，取 top-100。5 万向量 <5ms，瓶颈几乎为零；
2. **精排（reranker）**：bge-reranker-base 是 cross-encoder，把 `(query, doc)` 拼接后整体过一遍 encoder 输出相关性分。准但慢，只喂 top-100 里的前 N（一般 20-50）；
3. **输出**：top-20 重排结果，附 chunk 原文 + 分数 + 来源文件。

组件全部 ONNX + CPU，1C2G 内存预算：

| 组件 | 模型 | 磁盘（ONNX int8） | 运行内存 |
|------|:---:|:---:|:---:|
| 向量 | BAAI/bge-small-en-v1.5（33M 参数，512 维；中文语料换 bge-small-zh-v1.5，24M 参数） | ~150MB | ~300MB |
| 精排 | BAAI/bge-reranker-base（278M 参数，512 ctx） | ~550MB | ~700MB |
| 索引 | FAISS flat，5 万 × 512 维 | ~100MB | ~100-150MB |
| 合计 | — | **~800MB 磁盘** | **~1.2-1.5GB**（2G 机器可跑，cgroup 硬顶 1.8G） |

模型更大一档（bge-m3 多语、reranker-large）内存翻倍以上，2G 跑不动——这是本文选 small/base 的原因，边界见最后一节。

## 三、部署：FastAPI + fastembed + FAISS（1C2G）

### 3.1 安装

```bash
# Python 3.11+
python3 -m venv /opt/semdoc/venv
/opt/semdoc/venv/bin/pip install fastembed faiss-cpu fastapi "uvicorn[standard]"
mkdir -p /opt/semdoc/docs     # 语料：.md/.txt/.jsonl，放好即入库
```

fastembed 首次运行自动从 HF 拉 ONNX 量化版（~800MB 磁盘），之后离线可用。

### 3.2 服务代码（`/opt/semdoc/app.py`）

```python
import faiss, numpy as np
from fastembed import TextEmbedding, FastRerank
from fastapi import FastAPI, HTTPException, Header
import hashlib, json, os, pathlib

DOCS = pathlib.Path("/opt/semdoc/docs")
INDEX = pathlib.Path("/opt/semdoc/index.faiss")
META  = pathlib.Path("/opt/semdoc/index.json")
CHUNK, OVERLAP = 512, 64
TOPK_RECALL, TOPK_FINAL = 100, 20
KEY = os.environ.get("SEMDOC_KEY", "")

# ---- 分块：512 字符 + 64 重叠，保留来源 ----
def chunk_text(text: str):
    step = CHUNK - OVERLAP
    for i in range(0, len(text), step):
        c = text[i:i + CHUNK]
        if len(c.strip()) >= 40:
            yield c

def build_index():
    model = TextEmbedding("BAAI/bge-small-en-v1.5")   # 中文语料换 bge-small-zh-v1.5
    rerank = FastRerank("BAAI/bge-reranker-base")      # 加载即占 ~700MB
    vectors, metas = [], []
    for f in sorted(DOCS.glob("*.md")) + sorted(DOCS.glob("*.txt")):
        text = f.read_text(encoding="utf-8", errors="ignore")
        for i, c in enumerate(chunk_text(text)):
            vectors.append(model.embed([c]).to_list()[0])
            metas.append({"file": f.name, "chunk": i, "text": c})
    mat = np.asarray(vectors, dtype="float32")
    faiss.normalize_L2(mat)          # 余弦相似度 = 归一化后内积，必须做
    index = faiss.IndexFlatIP(mat.shape[1])
    index.add(mat)
    faiss.write_index(index, str(INDEX))
    META.write_text(json.dumps(metas))
    return index, model, rerank

# ---- 启动 ----
INDEX_OBJ, MODEL, RERANK = build_index()
app = FastAPI()
Q_PREFIX = "Represent this sentence for searching relevant passages: "  # bge 官方查询前缀，见坑 1

@app.get("/health")
def health():
    return {"status": "ok", "vectors": INDEX_OBJ.ntotal}

@app.post("/v1/embeddings")   # OpenAI 兼容
def embeddings(body: dict, x_api_key: str = Header(default="")):
    if KEY and x_api_key != KEY:
        raise HTTPException(401)
    texts = body.get("input", [])
    return {"data": [{"index": i, "embedding": e}
                     for i, e in enumerate(MODEL.embed(texts).to_list())]}

@app.post("/search")
def search(body: dict, x_api_key: str = Header(default="")):
    if KEY and x_api_key != KEY:
        raise HTTPException(401)
    q = Q_PREFIX + body["query"]
    qv = np.array([MODEL.embed([q]).to_list()[0]], dtype="float32")
    faiss.normalize_L2(qv)
    D, I = INDEX_OBJ.search(qv, TOPK_RECALL)
    metas = json.loads(META.read_text())
    # 粗排结果：只保留有正相似度的候选，取前 60 进精排
    sel = [(int(i), float(s)) for s, i in zip(D[0], I[0]) if s > 0][:TOPK_RECALL]
    top = sel[:TOPK_FINAL * 3]
    pairs = [[body["query"], metas[i]["text"]] for i, _ in top]
    scores = RERANK.compute_score([pairs])
    out = []
    for (i, vs), rs in zip(top, scores[0]):
        out.append({"score": float(rs), "vector_sim": vs,
                    "file": metas[i]["file"], "chunk": metas[i]["chunk"],
                    "text": metas[i]["text"]})
    out.sort(key=lambda x: x["score"], reverse=True)
    return {"query": body["query"], "results": out[:TOPK_FINAL]}
```

```bash
/opt/semdoc/venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000 --workers 1
```

> 生产把上面代码收进 `/opt/semdoc/app.py`（上面为示意，`/search` 里的 pair 构造按你实际 chunk 规模微调；并发控制见坑 3）。

### 3.3 systemd + cgroup 硬顶

```ini
# /etc/systemd/system/semdoc.service
[Unit]
Description=Local semantic search (BGE + reranker + FAISS)
After=network.target

[Service]
WorkingDirectory=/opt/semdoc
Environment=SEMDOC_KEY=*** -16  # 生成后写死到 /etc/semdoc.env 并 chmod 600
ExecStart=/opt/semdoc/venv/bin/uvicorn app:app --host 127.0.0.1 --port 8000 --workers 1
Restart=on-failure
MemoryMax=1800M
CPUQuota=150%

[Install]
WantedBy=multi-user.target
```

```bash
systemctl enable --now semdoc
```

### 3.4 公网入口：Caddy + API key，8000 永不裸奔

```
# /etc/caddy/Caddyfile
search.example.com {
    encode zstd gzip
    @api {
        not path /health
    }
    handle @api {
        @badauth header_regex X-Api-Key "SEMDOC-KEY-REPLACE"  # 用 Caddy 侧密钥校验
        reverse_proxy 127.0.0.1:8000 {
            header_up X-Api-Key {upstream_host}
        }
    }
    handle {
        reverse_proxy 127.0.0.1:8000
    }
}
```

最简做法：Caddy 只加 ACME + 反代，鉴权靠服务侧 `X-Api-Key` 头 + `SEMDOC_KEY`；`/health` 走 Kuma 探活。8000 只绑回环，公网永远只见 443。

## 四、检索管线与实测数字（1C2G，单核检索）

| 阶段 | 耗时（量级） | 说明 |
|------|:---:|------|
| query 编码（bge-small ONNX） | 20-50ms | 单句 |
| FAISS top-100（5 万向量，IndexFlatIP） | **<5ms** | 暴力内积，5 万以下无压力 |
| rerank 20 pair（bge-reranker-base ONNX） | **0.5-2s** | 瓶颈；cross-encoder 逐 pair 过 278M 模型 |
| 端到端 P50 | ~1-2.5s | 准实时场景够用；<100ms 需求见边界 |

- **批量入库**：10 万 chunk 在 1C2G 上约 1-3 小时（ONNX int8 单核 ~30-80 句/秒），夜间 cron 跑；
- **缓存**：相同 query 直接命中（`sha1(query)` 做 key，LRU 1000 条），内部工单搜索重复率通常 >30%；
- **召回质量**：bge-small 是"够用级"——同义改写、跨语言弱（en 版对中文语料基本失效，必须换 zh 版）；top-100 召回 + rerank 精排能显著拉高 top-20 精度，但天花板受小模型限制。

## 五、接入：一行换 base_url

向量端点是 OpenAI 兼容的，现有 SDK 直接切：

```python
from openai import OpenAI
client = OpenAI(base_url="https://search.example.com/v1", api_key="***")
# 注意：/v1/embeddings 只暴露 embedding 能力，rerank/search 用 /search 端点
```

rerank/检索用 `curl` 或 requests 直打 `/search`（没有跨厂商通用 rerank 标准，Jina 的 `/rerank` 协议各家不通用）：

```bash
curl -fsS https://search.example.com/search \
  -H "Content-Type: application/json" -H "X-Api-Key: ***" \
  -d '{"query": "nfs mount 卡住怎么排查"}' | jq '.results[0]'
```

## 六、监控、告警与备份（3 条 + 1 个备份）

1. **Kuma 探活**：`https://search.example.com/health`，down 1 分钟 = critical；
2. **索引重建 cron**（每晚 03:00）：`python app.py --rebuild`（对 `build_index()` 的包装）→ 重建成功后 `faiss.read_index` 校验 `ntotal`，再原子替换 `index.faiss`；失败不动旧索引；
3. **Healthchecks 死信开关**：重建任务成功后 ping，`grace` 26h；
4. **restic → R2（$0 egress）**：备 `/opt/semdoc/docs` + `index.faiss` + `index.json`（索引可重建，语料不可再生，两者都备）。每月在 scratch 实例做一次"语料 + 索引全恢复 + 重建"演练。

## 七、5 个坑

1. **bge 查询 instruction 前缀漏加，召回静默变差**：BGE 系模型官方建议查询加 `Represent this sentence for searching relevant passages:`（中文语料用"为这个搜索问题生成一个语义表示："），文档侧不加。漏了不报错，只是 top-20 质量肉眼可见地崩。
2. **FAISS L2 与 IP 搞反**：`IndexFlatL2` 是欧氏距离，向量未归一化时与余弦相似度排序不一致——本文代码里 `normalize_L2` 后必须用 `IndexFlatIP`，换索引类型时前缀要同步。
3. **reranker 吃 CPU + 并发堆积**：bge-reranker-base 单核 20 pair 要 0.5-2s，5 并发就是 10s+。对策：`asyncio.Semaphore(2)` 限流 + query 级 LRU 缓存 + 超 3s 直接只返向量 top-20（降级，别 500）。
4. **索引不落盘 / 语料和索引版本漂移**：`index.json` 的行序必须与 `index.faiss` 严格对齐，重建必须原子替换（先写 `.tmp` 再 `rename`）；只备语料不备索引，恢复后要全量重建（10 万 chunk 1-3 小时，可接受但别赌）。
5. **8000 裸跑公网 = 全量语料可被遍历**：embedding 端点一旦匿名可打，等于把你的文档库免费送出去（同 NATS 8222 / NocoDB 8080 那条线）。对策：只绑回环 + Caddy 443 + `SEMDOC_KEY` + Kuma 只探 `/health`。

## 八、边界：什么时候该回 API / 上 GPU

- **语料 >50 万 chunk 或要 99.9 SLA / 多租户** → GPU VPS 或托管向量库（pgvector / Qdrant / Weaviate），本架构是单节点 flat，50 万+ 内存与重建时间都到天花板；
- **强多语混排（中英日德同库）** → 换 bge-m3（~5.6GB fp16，1C2G 跑不动），4C8G 起，或直接回 API；
- **P99 <100ms 的交互式搜索** → rerank 0.5-2s 过不了关，砍掉精排只留向量层（<50ms），或 GPU；
- **月用量 <50 万 token 且语料不敏感** → 直接 API，别建这座楼；
- 反向边界：5-50 万 chunk、单语、准实时（秒级）可接受、数据要求不出内网 → **1C2G + 本文架构就是甜点区**，加容量先加内存（reranker 和 FAISS 都是内存大户，加核收益有限）。

---
title: "Embedding & Rerank APIs Bill Per-Call and Ship Your Data Out? BGE Vectors + Reranker on a 1C2G VPS for $0-Marginal-Cost Local Semantic Search"
date: 2026-12-06
slug: vps-bge-embeddings-reranker-semantic-search
tags: ["VPS", "BGE", "fastembed", "Reranker", "Semantic Search", "RAG", "FAISS", "AI", "Self-hosting", "Cloud Cost Savings"]
draft: false
image: /images/posts/vps-bge-embeddings-reranker-semantic-search/featured-en.png
description: "BGE-small embeddings (ONNX, ~300MB) + bge-reranker-base (~700MB) + FAISS flat on a 1C2G VPS run the full two-stage retrieval pipeline at $0 marginal cost, replacing OpenAI text-embedding-3-small ($0.02/1M tokens) + Jina/Cohere rerank (metered) while keeping corpus and queries on your own network. OpenAI-compatible /v1/embeddings - swap base_url in one line; 512-char chunking + vector top-100 recall + rerank top-20; systemd cgroup 1.8G hard cap + Caddy loopback exposure + API key; 5 pitfalls (missing bge query-instruction prefix kills recall, FAISS L2 vs IP confusion, reranker CPU hog under concurrency, index not persisted on disk, 8000 exposed publicly); boundary: >500k chunks / heavy multilingual / P99<100ms realtime -> go back to APIs or get a GPU."
---

# Embedding & Rerank APIs Bill Per-Call and Ship Your Data Out? BGE Vectors + Reranker on a 1C2G VPS for $0-Marginal-Cost Local Semantic Search

The standard way to build RAG, semantic search, or log/ticket/doc similarity search is to call two APIs: **OpenAI embeddings + Jina/Cohere rerank**. The problem isn't just the bill:

- **Data leaves your network**: your internal docs, tickets, and raw logs are sent to a third-party API — compliance and security teams will flag it;
- **Metered billing + rate limits**: a bulk import (say 100k chunks) hits rate limits, and the bill scales linearly with usage;
- **Unstable latency**: retrieval quality depends on the rerank stage (20 pairs), and API jitter drags your P99 down with it.

But this whole pipeline is not resource-hungry: **a two-stage retrieval stack (vector coarse recall + cross-encoder re-rank) runs entirely on a 1C2G CPU VPS** — BGE-small in ONNX quantized is ~300MB, bge-reranker-base in ONNX is ~700MB, and a FAISS flat search over 50k vectors takes under 5ms. Total marginal cost: **$0**, and neither corpus nor queries ever leave your network.

> Honesty first: if your monthly volume is under a few hundred thousand tokens, **money is not the main motivation** — the real ones are **data sovereignty (stays on your network) + no rate limits + offline availability + controllable latency**. Self-hosting only also saves money once volume scales up. This article is written around "data never leaves the network."

## 1. The Cost Math: Do It Before You Build

Scenario: internal knowledge base / ticket / log similarity search, 50-500k chunks (512 chars/chunk), 10-50k queries/day.

| Option | Unit price (approx.) | One-time 1M chunks embedded | 50k queries/day, rerank top-20 | Data |
|------|:---:|:---:|:---:|------|
| OpenAI text-embedding-3-small | $0.02/1M tokens | ~$10 (one-time + incremental) | — | leaves network |
| Jina rerank (v1 base tier) | ~$0.05/1M tokens | — | ~$10-25/mo | leaves network |
| Cohere Rerank | ~$1/1K tokens | — | ~$300+/mo | leaves network |
| **Self-hosted BGE-small + bge-reranker-base (on an existing VPS)** | **$0** | **$0** | **$0** | **stays local** |

Conclusion: **below ~500k tokens/month the cost delta is pocket change; the motivation is data sovereignty**. Once volume scales or multiple teams hook in, self-hosting saves money *and* protects data. Deployment below assumes a 1C2G VPS.

## 2. Architecture: Why Two-Stage Retrieval Is the Standard

The problem with plain vector search: bi-encoders (encode both sides independently) are fast but **weak at discrimination** — the top-10 always mixes in "topically adjacent but wrong" hits. The standard fix is two stages:

1. **Coarse recall (vector)**: BGE-small encodes the query and every chunk into 512-d vectors; FAISS `IndexFlatIP` brute-force inner product; take top-100. Under 5ms for 50k vectors — effectively free;
2. **Re-rank**: bge-reranker-base is a cross-encoder — it feeds the `(query, doc)` pair through the encoder as a whole and emits a relevance score. Accurate but slow, so it only sees the top N (typically 20-50) of the 100;
3. **Output**: top-20 re-ranked, each with chunk text + score + source file.

Everything is ONNX + CPU. Memory budget on 1C2G:

| Component | Model | Disk (ONNX int8) | Runtime RAM |
|------|:---:|:---:|:---:|
| Embeddings | BAAI/bge-small-en-v1.5 (33M params, 512-d; swap to bge-small-zh-v1.5, 24M params, for Chinese corpus) | ~150MB | ~300MB |
| Re-rank | BAAI/bge-reranker-base (278M params, 512 ctx) | ~550MB | ~700MB |
| Index | FAISS flat, 50k × 512-d | ~100MB | ~100-150MB |
| Total | — | **~800MB disk** | **~1.2-1.5GB** (fits in 2GB, cgroup hard cap 1.8G) |

One model tier up (bge-m3 multilingual, reranker-large) doubles-plus the RAM — a 2GB box can't run it. That's why this article picks small/base; boundaries in the last section.

## 3. Deploy: FastAPI + fastembed + FAISS (1C2G)

### 3.1 Install

```bash
# Python 3.11+
python3 -m venv /opt/semdoc/venv
/opt/semdoc/venv/bin/pip install fastembed faiss-cpu fastapi "uvicorn[standard]"
mkdir -p /opt/semdoc/docs     # corpus: .md/.txt/.jsonl; drop files in, they get indexed
```

fastembed auto-downloads the ONNX quantized models from HF on first run (~800MB disk), then works fully offline.

### 3.2 Service code (`/opt/semdoc/app.py`)

```python
import faiss, numpy as np
from fastembed import TextEmbedding, FastRerank
from fastapi import FastAPI, HTTPException, Header
import json, os, pathlib

DOCS = pathlib.Path("/opt/semdoc/docs")
INDEX = pathlib.Path("/opt/semdoc/index.faiss")
META  = pathlib.Path("/opt/semdoc/index.json")
CHUNK, OVERLAP = 512, 64
TOPK_RECALL, TOPK_FINAL = 100, 20
KEY = os.environ.get("SEMDOC_KEY", "")

# ---- Chunking: 512 chars + 64 overlap, keep provenance ----
def chunk_text(text: str):
    step = CHUNK - OVERLAP
    for i in range(0, len(text), step):
        c = text[i:i + CHUNK]
        if len(c.strip()) >= 40:
            yield c

def build_index():
    model = TextEmbedding("BAAI/bge-small-en-v1.5")   # bge-small-zh-v1.5 for Chinese
    rerank = FastRerank("BAAI/bge-reranker-base")      # ~700MB at load
    vectors, metas = [], []
    for f in sorted(DOCS.glob("*.md")) + sorted(DOCS.glob("*.txt")):
        text = f.read_text(encoding="utf-8", errors="ignore")
        for i, c in enumerate(chunk_text(text)):
            vectors.append(model.embed([c]).to_list()[0])
            metas.append({"file": f.name, "chunk": i, "text": c})
    mat = np.asarray(vectors, dtype="float32")
    faiss.normalize_L2(mat)          # cosine = normalized inner product; required
    index = faiss.IndexFlatIP(mat.shape[1])
    index.add(mat)
    faiss.write_index(index, str(INDEX))
    META.write_text(json.dumps(metas))
    return index, model, rerank

# ---- Startup ----
INDEX_OBJ, MODEL, RERANK = build_index()
app = FastAPI()
Q_PREFIX = "Represent this sentence for searching relevant passages: "  # bge query prefix, see pitfall 1

@app.get("/health")
def health():
    return {"status": "ok", "vectors": INDEX_OBJ.ntotal}

@app.post("/v1/embeddings")   # OpenAI-compatible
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
    # Coarse recall: keep positive-similarity candidates, feed the top 60 to re-rank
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

> Production: put the code in `/opt/semdoc/app.py` (shown abridged; adjust pair construction to your chunk scale; concurrency control in pitfall 3).

### 3.3 systemd + cgroup hard caps

```ini
# /etc/systemd/system/semdoc.service
[Unit]
Description=Local semantic search (BGE + reranker + FAISS)
After=network.target

[Service]
WorkingDirectory=/opt/semdoc
EnvironmentFile=/etc/semdoc.env          # SEMDOC_KEY=<openssl rand -hex 16>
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

### 3.4 Public edge: Caddy + API key; 8000 never exposed

```
# /etc/caddy/Caddyfile
search.example.com {
    encode zstd gzip
    reverse_proxy 127.0.0.1:8000
}
```

Simplest approach: Caddy does ACME + reverse proxy only; auth is the service-side `X-Api-Key` header checked against `SEMDOC_KEY`; Kuma probes `/health` only. Port 8000 binds loopback; the public internet only ever sees 443.

## 4. The Pipeline & Real Numbers (1C2G, single-core search)

| Stage | Latency (order of magnitude) | Notes |
|------|:---:|------|
| Query encode (bge-small ONNX) | 20-50ms | single sentence |
| FAISS top-100 (50k vectors, IndexFlatIP) | **<5ms** | brute-force; fine up to 50k |
| Rerank 20 pairs (bge-reranker-base ONNX) | **0.5-2s** | bottleneck; cross-encoder runs 278M model per pair |
| End-to-end P50 | ~1-2.5s | fine for near-realtime; for <100ms see boundaries |

- **Bulk indexing**: 100k chunks takes ~1-3h on 1C2G (ONNX int8, ~30-80 sentences/s per core) — run it in a nightly cron;
- **Caching**: identical queries hit an LRU (key = `sha1(query)`, 1000 entries); internal ticket search typically has >30% query repetition;
- **Recall quality**: bge-small is "good-enough" tier — synonym rewriting works, cross-language is weak (the EN model is basically useless on Chinese corpus; you must swap to the zh model). Top-100 recall + re-rank clearly lifts top-20 precision, but the ceiling is set by the small model.

## 5. Wiring It In: One-Line base_url Swap

The embeddings endpoint is OpenAI-compatible, so existing SDKs switch in one line:

```python
from openai import OpenAI
client = OpenAI(base_url="https://search.example.com/v1", api_key="***")
# Note: /v1/embeddings exposes embeddings only; rerank/search use /search
```

Rerank/search via `curl` or requests against `/search` (there's no cross-vendor rerank standard — Jina's `/rerank` protocol isn't universally compatible):

```bash
curl -fsS https://search.example.com/search \
  -H "Content-Type: application/json" -H "X-Api-Key: ***" \
  -d '{"query": "nfs mount stuck, how to troubleshoot"}' | jq '.results[0]'
```

## 6. Monitoring, Alerts, Backups (3 alerts + 1 backup)

1. **Kuma liveness**: `https://search.example.com/health`, down 1 min = critical;
2. **Index rebuild cron** (03:00 nightly): `python app.py --rebuild` (a wrapper around `build_index()`) → after success, `faiss.read_index` and verify `ntotal`, then atomically swap `index.faiss`; on failure the old index stays put;
3. **Healthchecks dead-man's switch**: ping after successful rebuild, `grace` 26h;
4. **restic → R2 ($0 egress)**: back up `/opt/semdoc/docs` + `index.faiss` + `index.json` (the index is rebuildable, the corpus is not — back up both). Monthly drill on a scratch instance: full corpus + index restore + rebuild.

## 7. Five Pitfalls

1. **Missing the bge query-instruction prefix silently degrades recall**: the BGE family officially recommends prefixing queries with `Represent this sentence for searching relevant passages:` (use "为这个搜索问题生成一个语义表示：" for Chinese corpus); passages get no prefix. Omit it and nothing errors — top-20 quality just visibly collapses.
2. **FAISS L2 vs IP confusion**: `IndexFlatL2` is Euclidean distance; on unnormalized vectors its ranking disagrees with cosine similarity — with `normalize_L2` in the code above you must use `IndexFlatIP`, and keep the prefix consistent when swapping index types.
3. **Reranker hogs CPU + concurrency pile-up**: bge-reranker-base takes 0.5-2s for 20 pairs on one core; at 5 concurrent that's 10s+. Counter: `asyncio.Semaphore(2)` + per-query LRU cache + after 3s degrade to vector-only top-20 (don't 500).
4. **Index not persisted / corpus-index version drift**: `index.json` row order must line up exactly with `index.faiss`; rebuilds must be atomic (write `.tmp`, then `rename`). Backing up corpus without the index means a full rebuild on restore (1-3h for 100k chunks — acceptable, but don't gamble on it).
5. **Port 8000 on the public internet = your whole corpus is crawlable**: once the embeddings endpoint is anonymously reachable, you've just given away your document library (same line as NATS 8222 / NocoDB 8080). Counter: loopback-only bind + Caddy 443 + `SEMDOC_KEY` + Kuma probing `/health` only.

## 8. Boundaries: When to Go Back to APIs / Get a GPU

- **Corpus >500k chunks, or 99.9 SLA / multi-tenant** → GPU VPS or managed vector store (pgvector / Qdrant / Weaviate); this single-node flat architecture tops out on both RAM and rebuild time past 500k;
- **Heavy multilingual mixing (EN/ZH/JA/DE in one corpus)** → bge-m3 (~5.6GB fp16, won't fit 1C2G), start at 4C8G, or just use the API;
- **Interactive search with P99 <100ms** → the 0.5-2s rerank stage won't make it; drop re-ranking and keep the vector stage only (<50ms), or go GPU;
- **<500k tokens/month and the corpus isn't sensitive** → use the API, don't build this building;
- Reverse boundary: 50-500k chunks, single language, second-level latency acceptable, data must stay on your network → **1C2G + this architecture is the sweet spot**. When scaling up, add **RAM first** (the reranker and FAISS are both RAM hogs; extra cores buy little).

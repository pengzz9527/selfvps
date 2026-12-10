---
title: "$9,000/yr to ~$600/yr: Self-Host the Team AI Workspace with AnythingLLM (Glean/Notion AI Alternative)"
date: 2026-12-10
slug: vps-anythingllm-selfhosted-glean-alternative
tags: ["VPS", "AnythingLLM", "RAG", "Glean", "Notion AI", "Self-hosting", "Cloud Cost Savings", "Docker", "Caddy"]
draft: false
image: /images/posts/vps-anythingllm-selfhosted-glean-alternative/featured-en.png
description: "AnythingLLM (Mintplex-Labs, MIT) 'chat with your documents' RAG workspace: multi-user workspaces + built-in LanceDB vector store + built-in embedder + agents + REST API + browser extension, on a 2C4G-4C8G VPS with $0 per-seat, replacing Glean Enterprise Flex (unpublished list price; buyer-reported $50-75/user/mo, ~100-seat minimums = $60k+/yr; Vendr median contract $98,890/yr across 174 deals; 15 users at the low end = $9,000/yr) and Notion AI ($10/user/mo, only indexes Notion-workspace content, $1,800/yr); self-hosted = ~$600/yr on a dedicated 4C8G box ($0 marginal on an existing Ollama/vLLM machine) = ~93% off; three LLM routes: external API (quality) / local Ollama ($0) / your own vLLM ($0 marginal, $0.17-0.35/M numbers); official floor 2GB/2 vCPU (AVX2)/5GB, cloud-VM disk line 10GB+; 30-min deploy: docker compose, 2 containers (anythingllm pinned v1.20.0 2g/2cpu + optional ollama 6g/2cpu, 3001 loopback + Caddy ACME edge, .env: STORAGE_DIR + LLM_PROVIDER + FIRST_ADMIN); 3 alerts (Kuma HTTP, /opt/anythingllm disk >80%, Healthchecks dead-man 26h) + nightly restic of the storage volume (LanceDB + uploads + anythingllm.db, SQLite .backup first) to R2 ($0 egress, keep 7 gens) + monthly clean-box restore drill (verify admin login + old workspace still searchable); 5 pitfalls (bare 3001 = free multi-tenant AI SaaS + your knowledge base becomes a public RAG endpoint, LanceDB single-writer concurrent ingest OOM, swapping the embedder model makes vectors incomparable and search goes blind, no AVX2 = Illegal instruction crash + Ollama model never pulled, :latest upgrade with no rollback + extension/server version drift); version note: pin v1.20.0 (2026-11-17, full-featured browser extension; built-in LLM since v1.19.0), keep prev image 7d; boundary: >50 users / SSO-SCIM / 99.9 SLA / audit -> Glean Enterprise Flex or managed RAG SaaS, 100M+ chunks -> dedicated Qdrant/pgvector + Dify/n8n, pure chat UI -> Open WebUI + Ollama, <3 people no code -> AnythingLLM Desktop. RAM-before-cores."
---

# $9,000/yr to ~$600/yr: Self-Host the Team AI Workspace with AnythingLLM (Glean/Notion AI Alternative)

After putting calendars (Cal.com), wikis (Docmost), project management (OpenProject), GPU inference (vLLM) and support (Chatwoot) on VPS boxes, this post closes the **chat-with-your-documents** loop: **AnythingLLM = RAG knowledge base + multi-user workspace + agents + REST API + browser extension**, in 1-2 containers on a 2C4G-4C8G box, with user seats costing nothing.

What this post solves, and what it doesn't:

- **Solves**: a shared "drop in the docs, ask a question, get an answer with citations" workspace (PDF/Office/URL/Notion/Slack ingestion, built-in LanceDB vector store + built-in embedder, multi-user accounts + per-workspace API keys + agents);
- **Doesn't solve**: 100M-chunk enterprise search (that's Glean proper), SSO/SCIM, 99.9 SLAs, audit logs, heavy workflow orchestration (that's Dify/n8n territory) — see the boundary section.

## 1. The bill: a 15-person team

Scenario: 15 people need a "document Q&A" entry point (internal wiki, API docs, compliance docs, customer case files). Numbers as of 2026-12-10 (Glean publishes no list price — the figures below mix third-party procurement data; round numbers, check the vendors):

| Option | Seats | Notes | Total/mo | Total/yr |
|------|:---:|------|:---:|:---:|
| Glean Enterprise Flex | 15 × ~$50 (buyer-reported $50-75/user/mo, low end) | ~100-seat minimums common (≈$60k+/yr); a small team pays for seats it doesn't have | **$750** | **$9,000** |
| Glean (Vendr median contract, reference) | — | $98,890/yr median across 174 deals ($30k-209k range) | ~$8,240 | $98,890 |
| Notion AI add-on | 15 × $10 | Only indexes content inside your Notion workspace | $150 | $1,800 |
| ChatGPT Team (reference row) | 15 × ~$25 | General assistant — does *not* do your own docs' RAG | ~$375 | ~$4,500 |
| AnythingLLM Cloud Basic (Mintplex-hosted) | — | Official page, two tiers $50/$99/mo | $50 | $600 |
| **Self-hosted (dedicated 4C8G)** | $0 | VPS $50/mo + LLM side $0.4-3/mo | **~$50** | **~$600** |

Self-hosted total: a 4C8G VPS at $50/mo ($0 marginal if your Ollama/vLLM stack already lives on that box) + LLM calls: 15 people × 100 RAG queries/mo = 1,500 × ~3k tokens ≈ 4.5M tokens/mo — through your own vLLM that's ≈ $0.76-1.58/mo (the $0.17-0.35/M numbers from [the vLLM post](/posts/vps-vllm-selfhosted-llm-inference-api)); through a metered external API (DeepSeek or similar) ≈ $0.4-3/mo → **~$600-900/yr total vs $9,000/yr at the Glean low end: ~93% off**.

The structural difference matters more than the numbers: Glean/Notion AI meter **per user** — the 15th person and the 150th cost linearly more (and Glean's ~100-seat minimums mean a 50-person team also pays for seats it doesn't have). Self-hosted it's **$0 per seat**: adding headcount costs a little LLM call money, not a license.

Key judgment (RAM-before-cores, same rule as the Dify/OpenProject/Chatwoot posts): **fix the LLM route first (external API / local Ollama / built-in) → then document volume and concurrency → then RAM, price last**. Official floor: 2GB RAM / 2 vCPUs (AVX2) / 5GB storage; the Docker guide raises the disk line to 10GB+ for cloud VMs (uploads + vector tables grow).

## 2. Why AnythingLLM

Four reasons, all of which save money or prevent a foot-gun:

1. **MIT license + full feature set in the image**: the repo is [Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm), MIT; multi-user, agents, REST API, browser extension, built-in LanceDB vector store and built-in embedder (all-MiniLM-L6-v2, 384-dim, ~25MB model) are all in the image. The paid Cloud is just "hosting for you" ($50/$99/mo) — the image itself carries no license fee;
2. **Docs stay on your machine + swappable LLM**: uploads, vectors and chat history live in a single `storage` volume; the LLM side can be an external API (quality route), local Ollama ($0), or your own vLLM ($0 marginal) — same UI for all three;
3. **Lightest self-hosted RAG entry point**: no external Postgres/Redis (compare Dify's 11 containers); the pure-API route idles at ~0.5-1GB on a 2C4G box;
4. **Out-of-the-box + ecosystem**: first boot creates the FIRST_ADMIN account; ingest/chat/citations are one click inside the workspace; the v1.20.0 browser extension (Chrome) chats with context added from right-click.

## 3. 30-minute deploy (docker compose, 2 containers)

Assume a 4C8G VPS with Caddy at the edge (see the [Caddy post](/posts/caddy-docker-reverse-proxy)).

```bash
mkdir -p /opt/anythingllm/storage /opt/ollama
cat > /opt/anythingllm/.env <<'EOF'
STORAGE_DIR=/app/server/storage
# Pick one of three LLM routes:
# A. External API (quality route)
LLM_PROVIDER=generic-openai
GENERIC_OPEN_AI_BASE_PATH=https://api.deepseek.com/v1
GENERIC_OPEN_AI_API_KEY=sk-xxxx
GENERIC_OPEN_AI_MODEL_PREF=deepseek-chat
GENERIC_OPEN_AI_MODEL_TOKEN_LIMIT=4096
# B. Local Ollama ($0 — comment out section A)
# LLM_PROVIDER=ollama
# OLLAMA_BASE_PATH=http://host.docker.internal:11434/v1
FIRST_ADMIN=you@company.com   # only honored on first boot
EOF
```

`/opt/anythingllm/docker-compose.yml`:

```yaml
services:
  anythingllm:
    image: mintplexlabs/anythingllm:v1.20.0   # pin the version, never latest
    container_name: anythingllm
    restart: unless-stopped
    env_file: /opt/anythingllm/.env
    ports:
      - "127.0.0.1:3001:3001"        # loopback; public access via Caddy
    volumes:
      - /opt/anythingllm/storage:/app/server/storage
    extra_hosts:
      - host.docker.internal:host-gateway   # reach host Ollama/vLLM from inside
    mem_limit: 2g
    cpus: 2

  ollama:                              # optional: only for the local-inference route
    image: ollama/ollama
    container_name: ollama
    restart: unless-stopped
    ports:
      - "127.0.0.1:11434:11434"
    volumes:
      - /opt/ollama:/root/.ollama
    mem_limit: 6g
    cpus: 2
```

```bash
cd /opt/anythingllm
docker compose up -d
docker exec ollama ollama pull qwen2.5:7b      # local route: pull the model before going live (~4.7GB)
```

One Caddyfile stanza (ACME auto-issues the cert):

```
ai.example.com {
    reverse_proxy 127.0.0.1:3001
}
```

After boot: `http://ai.example.com` → initialize with the FIRST_ADMIN email → configure the LLM provider → create a workspace → ingest docs → chat (with citations). Multi-user mode is the default in server/Docker builds; accounts live in the SQLite inside the storage volume.

**RAM ladder (RAM-before-cores):**

| LLM route | Box | Idle footprint | Notes |
|------|:---:|:---:|------|
| Pure external API | 2C4G | ~0.5-1G | Official floor 2GB; leave headroom for embedding batches |
| Ollama + 3B int4 | 4C8G | ~2-3G | Chat speed usable (CPU int4 small models ~5-15 tok/s) |
| Ollama + 7B int4 | 4C8G | ~4-5G | ~1-3 tok/s on 2 vCPUs — slow but $0 marginal; high concurrency → 8C16G or vLLM |
| Self-hosted vLLM (GPU box) | GPU VPS | — | See the vLLM post: $0 marginal + the 32-concurrency 1422 tok/s numbers |

## 4. Three alerts

1. **Kuma**: `http://ai.example.com/` → 200 (critical), plus the `127.0.0.1:3001` loopback endpoint;
2. **Disk**: `/opt/anythingllm` >80% critical (uploads + LanceDB vector tables grow unbounded — Glean's "FlexCredits run out" becomes "disk fills up" here);
3. **Healthchecks dead-man**: the backup cron pings once per 24h with a 26h grace window — a dead backup pipeline with no one noticing is no backup.

## 5. Backup & restore

- **Nightly restic → R2 ($0 egress, keep 7 generations)**: `/opt/anythingllm/storage` (LanceDB tables + uploads + the `anythingllm.db` SQLite) **plus the `.env` file itself** (lose it and your workspace API keys and LLM key orphan every integration — same failure class as losing Chatwoot's SECRET_KEY_BASE);
  - SQLite consistency: run `sqlite3 /opt/anythingllm/storage/anythingllm.db ".backup /tmp/anythingllm.db"` before restic and ship the copy, or stop the container for 30s;
- **Ollama models are not backed up**: re-`ollama pull` on a clean box (only `docker save` the image for offline sites);
- **Monthly clean-box restore drill**: spin up a fresh box → restic restore storage + .env → `docker compose up -d` → verify three things: the admin can log in, an old workspace's documents are searchable, and citations point at the right docs.

## 6. Five pitfalls

1. **Bare 3001 = a free multi-tenant AI SaaS + your knowledge base becomes a public RAG endpoint**: port 3001 has no auth (multi-user relies on the account system, which is empty pre-initialization), so mapping it straight to the public internet gives the UI away; the subtle one is a leaked workspace API key — a holder can ingest/query your entire knowledge base over the REST API (same failure family as naked NATS 8222 or Authentik 9000). Keep 3001 loopback-only + Caddy, gate the admin surface with Tailscale, and rotate API keys quarterly;
2. **LanceDB is single-writer + the built-in embedder is pure CPU**: several people ingesting 1,000 docs at once = concurrent embedding batches; on a 2C4G box that's OOM or write-lock contention, with ingest jobs silently stuck while Kuma stays green. Serialize ingestion and run it in off-peak hours; at volume, move to an external high-dim embedder (metered);
3. **Swapping the embedder model = incomparable vector spaces, search goes blind**: the built-in MiniLM is 384-dim; switch to a 768-dim OpenAI embedder and old and new vectors can't be compared — retrieval quality collapses with **no error**. Rule: pick the embedder once; changing it means wipe and re-ingest;
4. **No AVX2 on an old CPU → LanceDB dies with "Illegal instruction"; Ollama model never pulled / name typo → chat says "model not found"**: check `grep -o avx2 /proc/cpuinfo | head -1` before deploy (common on older cloud CPUs and mixed ARM fleets); put the `ollama pull` step between `up -d` and opening the service to users;
5. **:latest upgrades = storage schema migration with no rollback + extension/server version drift**: the v1.20.0 browser extension is fully functional only against server ≥1.20.0. Pin the tag, keep the previous image for 7 days, restic before upgrading, and validate recall with one fixed question after every upgrade.

## 7. Version note

- Pin **v1.20.0** (2026-11-17, latest release: full-featured browser-extension chat bar; built-in LLM for Docker landed in v1.19.0, LLMman/Vertex sources in v1.16.x);
- Read the changelog before upgrades (vector-store/env names drift), pin the tag in `docker compose`, keep the previous image locally for 7 days, and restic the storage volume before any upgrade;
- The official Cloud and the self-hosted image are the same codebase — there's no "feature lockout" in the open image: API, multi-user and agents stay fully open, always.

## 8. Boundary: when you shouldn't self-host

- **>50 users / SSO-SCIM / 99.9 SLA / audit compliance** → Glean Enterprise Flex (quote-based) or a managed RAG SaaS; self-hosting doesn't carry those;
- **100M+ chunks / fine-grained multi-tenant permissions / multimodal retrieval** → a dedicated vector DB (Qdrant/pgvector) plus the [Dify](/posts/vps-dify-selfhosted-llm-app-platform) or [n8n](/posts/n8n-ai-automation-workflows) workflow route — AnythingLLM is the lightweight entry point, not the enterprise foundation;
- **Just want a chat UI, no docs to ingest** → [Open WebUI + Ollama](/posts/open-webui-ollama-vps-deployment), one fewer component;
- **Hard retrieval-quality requirements (reranking / bilingual / long docs)** → replace the built-in embedder with a [self-hosted BGE embeddings + reranker pipeline](/posts/vps-bge-embeddings-reranker-semantic-search);
- **<3 people and no server appetite** → AnythingLLM Desktop (same MIT license, single binary, free) or Notion AI's free tier.

**In one line: $0 per seat, docs never leave the building, swappable LLM — a "chat with your documents" entry point for a 15-person team starting at ~$600/yr. RAM-before-cores.**

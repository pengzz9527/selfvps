---
title: "Dify Cloud at $59-159/Workspace/Mo with Capped Knowledge Docs? Self-Hosted Dify on Your VPS: a $0-Marginal-Cost RAG + Workflow Engine"
date: 2026-12-08
slug: vps-dify-selfhosted-llm-app-platform
tags: ["VPS", "Dify", "LLM", "RAG", "Workflow", "Agent", "Self-hosting", "Docker", "PostgreSQL", "Weaviate"]
draft: false
image: /images/posts/vps-dify-selfhosted-llm-app-platform/featured-en.png
description: "Dify - the ~162k-star open-source LLM app platform (RAG knowledge base + visual workflow + agents + plugin marketplace) - on a 4C8G VPS at $0 marginal cost, replacing Dify Cloud Professional ($59/workspace/mo: 3 members / 50 apps / 500 knowledge docs / 5GB / 5,000 message credits = $708/yr) and Team ($159/workspace/mo = $1908/yr), with knowledge docs, apps and members no longer capped; official docs list a 2-core / 4GiB minimum (Docker Compose >= 2.35.0 + OpenSSL); 11 containers + one-shot init_permissions: api/worker/worker_beat/web/plugin_daemon/postgres/redis/weaviate/sandbox/ssrf_proxy/nginx; 30-min deploy: git clone --branch 1.20.0 --depth 1 + cp .env.example .env + DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$(openssl rand -hex 32) + DB/Redis passwords and SANDBOX_API_KEY=CODE_E…API_KEY + EXPOSE_NGINX_PORT=3000 loopback + Caddy ACME edge; on low-RAM hosts switch VECTOR_STORE to pgvector and drop the Weaviate container (~1.5G saved); 3 alerts (Kuma /console, /opt/dify disk >80%, Healthchecks dead-man 26h) + nightly pg_dump -Fc + uploads volume restic -> R2 ($0 egress) + monthly weaviate stop-snapshot and 5433 restore drill; 5 pitfalls (bare port 80 leaks the public /install admin-creation page, restart does not pick up .env changes - must up -d, switching the vector store after first boot does not migrate data, missing sandbox tokens, Weaviate OOM under ingest on 2C4G); version note: pin 1.20.0 (latest release, difyctl CLI bundled in release assets), keep the previous image 7d; boundary: SSO-SCIM/audit/SLA -> Dify Enterprise, pure chat UI -> Open WebUI, heavy data pipelines -> n8n. RAM-before-cores."
---

# Dify Cloud at $59-159/Workspace/Mo with Capped Knowledge Docs? Self-Hosted Dify on Your VPS: a $0-Marginal-Cost RAG + Workflow Engine

The standard way to run an "enterprise-grade AI app" is a SaaS platform: provision a **Dify Cloud** workspace, dump your internal knowledge base into RAG, then drag a few workflows wired to OpenAI/DeepSeek. The bill looks like this:

- **Sandbox (free)**: ~200 message credits/month, capped apps and knowledge docs — enough to trial, not to run real work;
- **Professional**: $59/workspace/mo (3 members, 50 apps, 500 knowledge docs, 5GB knowledge storage, 5,000 message credits/mo, 20k trigger events) — $708/yr;
- **Team**: $159/workspace/mo with higher member and item caps — $1908/yr;
- And **both paid tiers are BYOK**: you supply your own model API keys and pay tokens by the meter; the plan fee is just the "workspace container" charge;
- **Data lives elsewhere**: your knowledge base, workflows, and conversation history sit in their database; the exit path is an export.

But Dify itself (~162k stars on GitHub, langgenius/dify) ships self-hosted-first: the official docs declare a **2-core / 4 GiB RAM minimum** (Docker Compose ≥ 2.35.0 + OpenSSL), and the full stack of 11 containers (api, worker, worker_beat, web, plugin_daemon, postgres, redis, weaviate, sandbox, ssrf_proxy, nginx) runs comfortably on a **4C8G VPS** — with knowledge docs, apps, and members **all uncapped**. Total marginal cost: **$0**.

> Honesty first: self-hosted ≠ zero cost — **model tokens still get paid** (OpenAI/DeepSeek metered), unless you wire up local Ollama and drive RAG embedding + inference to $0 (see [Ollama local LLM deployment](/posts/vps-ollama-local-llm-deployment)). What this article saves is: (a) the $708-1908/yr workspace subscription; (b) the triple cap on knowledge docs / apps / members; (c) 100% of your knowledge base, workflows, and conversation data on your own box. This article targets the "**small team + internal knowledge-base RAG + needs multiple LLM vendors + no SSO/SLA**" scenario; if you just want a chat UI around a single model, [Open WebUI](/posts/open-webui-ollama-vps-deployment) is lighter.

## 1. The Cost Math: Do It Before You Build

Scenario: one team workspace, 500-5,000 internal documents (product docs / SOPs / customer FAQ) in a knowledge base, multiple people querying daily, workflows calling 2-3 LLM vendors.

| Option | Unit price (approx.) | Per workspace / yr | Knowledge docs | Apps | Members |
|------|:---:|:---:|:---:|:---:|:---:|
| Dify Cloud Sandbox | $0 (~200 messages/mo) | $0 | capped | 5 | 1 |
| Dify Cloud Professional | ~$59/mo | **$708** | 500 / 5GB | 50 | 3 |
| Dify Cloud Team | ~$159/mo | **$1908** | more | more | more |
| **Dify OSS (your VPS)** | **$0** | **$0** | **uncapped** | **uncapped** | **uncapped** |

Note: LLM token cost is **shared by both sides** — Cloud and OSS are both BYOK (bring-your-own-key); the difference is the platform subscription, the item caps, and where the data lives. Stack another layer: on the OSS side you can move embedding/retrieval to a local [BGE + FAISS semantic-search stack](/posts/vps-bge-embeddings-reranker-semantic-search) or Ollama and drive the entire RAG chain to $0.

Bottom line: **you save $708-1908/yr per workspace, knowledge-base scale is uncapped, and 100% of the data stays in your hands**. A RAG platform is worth more than a wiki, because what it locks in isn't just documents — it's your tuned workflows and plugin configurations.

## 2. Architecture: What the 11 Containers Actually Do

Dify 1.x's docker compose bundles PostgreSQL + Weaviate so nothing needs pre-setup:

| Container | Role | RAM budget (planning figure, not measured) |
|------|------|:---:|
| api (Flask) | request entry, app APIs | ~600M-1G |
| worker / worker_beat | Celery async jobs + scheduled tasks (ingest, indexing) | ~600M |
| web (Next.js) | console + frontend | ~400M |
| plugin_daemon | 1.0+ plugin runtime | ~300M |
| postgres | all app data (pgvector optional) | ~300-500M |
| redis | cache + Celery broker | ~100M |
| weaviate | default vector store | ~1-1.5G |
| sandbox | code execution (agent tools) | ~150M |
| ssrf_proxy | egress proxy, anti-SSRF | ~50M |
| nginx | internal gateway inside the compose (port 80 by default) | ~30M |

Total idle roughly **4-5G**: comfortable on 4C8G; 2C4G is the official floor (concurrent RAG ingest will start swapping). **The big RAM saver**: point `VECTOR_STORE` in `.env` from the default weaviate to **pgvector** and you drop the Weaviate container entirely (~1.5G saved), with vectors served by the already-bundled PostgreSQL. The trade-off is that at 10M+ chunks tuned Weaviate wins on retrieval; for a team knowledge base it's irrelevant.

## 3. Deployment: 30 Minutes, 11 Containers + a Caddy Edge

4C8G VPS (2C4G requires the pgvector switch). Directory `/opt/dify`.

```bash
# 1. Fetch the pinned version (current latest release, ships difyctl CLI)
git clone --branch 1.20.0 --depth 1 https://github.com/langgenius/dify.git /opt/dify
cd /opt/dify/docker
cp .env.example .env

# 2. Required: the agent's local-sandbox shared token (agent sandbox won't start without it)
TOK=$(openssl rand -hex 32)
echo "DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=$TOK" >> .env

# 3. Replace the bundled development credentials
echo "DB_PASSWORD=$(openssl rand -hex 16)" >> .env
echo "REDIS_PASSWORD=$(openssl rand -hex 16)" >> .env
SA=$(openssl rand -hex 32)
echo "SANDBOX_API_KEY=$SA" >> .env
echo "CODE_EXECUTION_API_KEY=$SA" >> .env   # both must be the same strong secret

# 4. Port + remote WebSocket
echo "EXPOSE_NGINX_PORT=3000" >> .env
echo "NEXT_PUBLIC_SOCKET_URL=wss://dify.example.com" >> .env

# 5. (optional, 2C4G) drop the Weaviate container
# echo "VECTOR_STORE=pgvector" >> .env

# 6. Start
docker compose up -d
docker compose ps --all   # long-running services Up/healthy; init_permissions is a task - Exited(0) is normal
```

Create the admin at `http://<ip>/3000/install`, then everything goes through the domain:

```
# /etc/caddy/Caddyfile
dify.example.com {
    tls admin@example.com
    encode gzip
    reverse_proxy 127.0.0.1:3000
}
```

```bash
caddy reload
ufw allow 80,443/tcp && ufw deny 3000/tcp   # 3000 is loopback + Caddy only
```

Two things that matter:

- **Any later `.env` change requires `docker compose up -d` (recreate), never `restart`** — restart keeps the containers' old environment variables; the official docs call this out explicitly;
- Per-service overrides live in `docker/envs/<domain>/<service>.env` (e.g. `envs/infrastructure/nginx.env` with `NGINX_CLIENT_MAX_BODY_SIZE=200M`); shared credentials go in `envs/core-services/api-worker.env`; after changes, validate with `docker compose config --quiet` before `up -d`.

## 4. Wiring a Model and Your First RAG Pipeline

1. **Model**: console → model providers; add OpenAI / DeepSeek / any OpenAI-compatible endpoint; for local Ollama use `http://127.0.0.1:11434` (from inside the compose network use `http://host.docker.internal:11434` or the container name on the same network); pick qwen-embed or a local bge model for embeddings and the whole chain stays on-network;
2. **Knowledge base**: upload 500-5,000 docs; chunking/indexing mode is tuned in the knowledge base settings (default auto-split + top-k recall); ingest runs through the worker queue — watch worker memory on large batch runs;
3. **Workflow**: the visual canvas has 40+ nodes (LLM, code, condition, iterator, knowledge retrieval, question classifier…) — drag "retrieve → assemble context → LLM → citation tagging" into a standard RAG app, or build an agent app with tools from the plugin marketplace;
4. **API**: grab the app's API Key, `POST /v1/chat-messages` (`response_mode: streaming`) and embed it in your own site; `difyctl` (bundled as release assets since 1.20) exports apps/workflows to YAML for Git + CI/CD, so upgrades don't lose configuration.

## 5. Monitoring, Backups, and Alerts

**3 alerts** (the site's standard trio):

1. **Kuma**: `https://dify.example.com/console/` (HTTP 200 = alive);
2. **Disk**: `/opt/dify` usage >80% (Weaviate indexes + `volumes/app/storage` uploads are the growth drivers);
3. **Healthchecks**: dead-man 26h on the nightly backup job.

**Backup** (nightly cron, restic → R2, $0 egress):

```bash
# 1. Consistent DB snapshot (zero downtime)
docker compose -f /opt/dify/docker/docker-compose.yaml exec -T postgres \
  pg_dump -Fc "$DB_USER" > /opt/dify/backups/dify_$(date +%F).pgdump

# 2. Uploads volume (knowledge docs + attachments)
restic -r r2:dify-backup backup /opt/dify/volumes/app/storage

# 3. Monthly: stop-snapshot of Weaviate (~10s window) + full volumes
#    docker compose stop weaviate && tar czf /opt/dify/backups/weaviate.tgz -C /opt/dify/volumes weaviate && docker compose start weaviate
```

**Restore drill**: on the 1st of each month, stand a second instance on `EXPOSE_NGINX_PORT=3001` with a 5433-port Postgres, `pg_restore` + re-attach the uploads volume, run one RAG query end-to-end, close the ticket.

## 6. 5 Pitfalls

1. **Bare port 80**: the compose's internal nginx claims host port 80 by default, and `/install` is a **public admin-creation page** — before you put Caddy/firewalling in front, anyone scanning your public IP can create the admin; keep 3000 loopback-only;
2. **restart ≠ up -d**: after `.env` changes, `docker compose restart` still reads the old variables (the docs call this out explicitly); you must `up -d` to recreate;
3. **Switching vector store/DB doesn't migrate data**: `VECTOR_STORE` and the database type only take effect before the first start; switching after boot yields an empty store — your existing RAG index is not moved;
4. **Missing sandbox token**: `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` / `SANDBOX_API_KEY` unset or weak means the agent code-execution sandbox either won't start or is effectively wide open;
5. **Weaviate OOM on 2C4G**: during concurrent large-doc ingest, Weaviate is the first thing OOM-killed (worker retries mask the failure — it looks like "indexing stuck at 99%"); move to 4C8G or switch to pgvector.

## 7. Version Note and Boundaries

- **Version note**: pin **1.20.0** (current latest release; `difyctl` multi-platform binaries ship as release assets); upgrade = check out the new tag in the same directory + `up -d`, **keep the previous image 7 days** before cleaning it up;
- **Boundaries**: need SSO/SCIM, audit logs, compliance, SLA → **Dify Enterprise** (commercial support); 10M+ chunks or 99.9 retrieval SLA → move PG + Weaviate/Qdrant to a dedicated DB box; **4C8G is the sweet spot for this article**; pure chat-UI needs → [Open WebUI](/posts/open-webui-ollama-vps-deployment); heavy ETL/data-pipeline orchestration → [n8n](/posts/n8n-ai-automation-workflows).

**RAM-before-cores**: of the 11 containers, Weaviate + api/worker are the heavyweights — on a 4G box switch to pgvector, on an 8G box keep default Weaviate; adding cores beats nothing, but adding RAM beats adding cores.

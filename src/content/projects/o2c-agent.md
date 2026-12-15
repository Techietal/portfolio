---
title: O2C Agent
tagline: Multi-agent Order-to-Cash platform with durable Postgres checkpointing, semantic matching, and HITL controls.
order: 1
tech: [Python, FastAPI, Microsoft Agent Framework, PostgreSQL, ChromaDB, GLiNER, XGBoost, Celery, Redis, Docker, React]
links:
  - { label: Source on GitHub, url: "https://github.com/Techietal/Order-To-Cash-Agent" }
highlights:
  - 5 tool-using domain agents with depth-guarded handoffs and primary/fallback LLM routing
  - Custom async PostgreSQL JSONB checkpointing (psycopg3) for durable memory & HITL resume
  - ChromaDB semantic matching (all-MiniLM-L6-v2), GLiNER NER, and XGBoost risk scoring
  - RBAC-secured FastAPI control plane, JWT auth, Celery/Redis queues, Dockerized stack
color: mint
featured: true
---
## What it does
An AI-powered Order-to-Cash (O2C) multi-agent automation platform covering customer KYC onboarding, credit & fraud screening, cash application, dispute resolution, and collections with human-in-the-loop (HITL) escalation.

## What I built
- **5 tool-using domain agents** (KYC, Credit, Cash Application, Disputes, Collections) on **Microsoft Agent Framework** with depth-guarded agent-to-agent handoffs, proactive lifespan monitoring, and primary/fallback LLM routing — automating **90% of order stages**.
- Custom async **PostgreSQL JSONB checkpointing** (`psycopg3`) implementing MAF's checkpoint protocol for durable agent memory and tool-level HITL pause/resume via `audit_log` sentinels.
- Semantic remittance-to-invoice matching and customer deduplication across 6 cosine-indexed **ChromaDB** collections (`all-MiniLM-L6-v2`), paired with **GLiNER** entity extraction and **XGBoost** risk scoring.
- **RBAC-secured FastAPI** control-plane APIs, PostgreSQL run-lifecycle tracking, JWT auth, **Celery/Redis** background queues, and Dockerized deployment with a **React** portal.

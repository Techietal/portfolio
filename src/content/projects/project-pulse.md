---
title: Project Pulse
tagline: LangGraph multi-agent engineering health platform with ChromaDB drift tracking, risk scoring, and guarded CRUD.
order: 2
tech: [Python, LangGraph, ChromaDB, Pydantic, Azure DevOps, Streamlit, Docker]
links:
  - { label: Source on GitHub, url: "https://github.com/Techietal/Project-Pulse" }
highlights:
  - 5-agent LangGraph pipeline with concurrent ThreadPoolExecutor execution & error isolation
  - ChromaDB sprint-baseline persistence for scope-drift tracking & 0–100 weighted risk scoring
  - Guarded LLM structured-JSON action planner with allowlisted fields, dry-run/delete gates & pytest
color: blue
featured: true
---
## What it does
A **LangGraph** multi-agent engineering health platform that ingests Azure DevOps work items, pull requests, and build pipelines to track sprint scope drift, compute deterministic risk scores, and generate per-project and cross-project portfolio digests.

## What I built
- A **5-agent LangGraph pipeline** (Status, Scope, Risk, Report, Cross-Project) over typed shared state (`PulseState`), running projects concurrently via `ThreadPoolExecutor` with per-project failure isolation.
- Stateful **ChromaDB** sprint-baseline persistence to diff mid-sprint additions/removals and compute scope-drift scores, paired with deterministic weighted risk scoring (0–100) backed by **Pydantic**-validated thresholds, `tenacity` exponential backoff retries, and graceful LLM fallbacks.
- A guarded **LLM structured-JSON action planner** for Azure DevOps work-item and sprint CRUD with allowlisted fields, context-bound target ID validation, dry-run/delete gates, **`pytest`** unit tests, a **Streamlit** dashboard, and **Docker Compose** packaging.

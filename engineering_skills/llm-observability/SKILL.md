---
name: "llm-observability"
description: "Use when the user asks to instrument LLM/RAG/agent systems — tracing (LangSmith, Langfuse, Arize, Helicone, Phoenix), spans, token/cost/latency metrics, session replay, or OpenTelemetry for GenAI."
---

# LLM Observability

## Overview
See what your AI system is doing in production. Traces, metrics, logs — adapted for LLMs, agents, and RAG.

## Core Competencies

### 1. Tracing for AI
- OpenTelemetry GenAI semantic conventions
- Span hierarchy: session → trace → LLM call / retrieval / tool / guardrail
- Attributes: model, prompt_tokens, completion_tokens, cost, temperature, tool name, retrieval hits
- Link spans across services (agent → tool service → LLM)

### 2. Platforms
- **LangSmith** (LangChain native, best for LangChain apps)
- **Langfuse** (OSS, self-hostable)
- **Arize / Phoenix** (ML + LLM, strong on evals)
- **Helicone** (proxy-based, easy drop-in)
- **Braintrust** (eval-first)
- **Datadog LLM Obs, New Relic AI, Honeycomb** (APM vendors)
- **Traceloop / OpenLLMetry** (OTel-native)

### 3. Key Metrics
- Request rate, error rate, p50/p95/p99 latency
- TTFT, TPOT for streams
- Tokens in/out per request
- $ per request, per user, per feature
- Cache-hit rate (prompt cache, semantic cache)
- Tool call count and failure rate
- Refusal rate

### 4. Session Replay
- Full conversation reconstruction
- Tool-call timeline
- Retrieved context per turn
- Prompt + response pairs with rendered templates
- PII redaction on capture (see ai-audit-logging)

### 5. RAG Observability
- Retrieved chunk IDs and scores per query
- Reranker contribution
- Empty-result rate
- Citation usage in final answer

### 6. Agent Observability
- Plan tree / reasoning trace
- Step count distribution
- Tool error cascades
- Loop detection (same tool, same args)
- Cost per completed task

### 7. Dashboards & Alerts
- SLO boards: latency, error, quality
- Cost anomaly detection
- Per-tenant breakdowns
- On-call runbooks linked from alerts

### 8. Cost Attribution
- Tag every span with tenant, feature, user
- Roll up to per-tenant $/day
- Alert on outliers (likely abuse or regression)

## Anti-patterns
- Logging raw prompts/responses without redaction (see ai-audit-logging)
- Only span = LLM call (miss retrieval, tool, guardrail)
- No cost attribution — surprise $50k month
- Separate tools for metrics and traces with no correlation

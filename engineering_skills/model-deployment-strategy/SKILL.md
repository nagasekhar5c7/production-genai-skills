---
name: "model-deployment-strategy"
description: "Use when the user asks to roll out prompt or model changes safely — canary, shadow, blue-green, feature flags for AI, kill switches, gradual rollout, or rollback playbooks."
---

# Model Deployment Strategy

## Overview
Ship AI changes without breaking prod. Treat prompts and models as deployable artifacts with the same rigor as code.

## Core Competencies

### 1. Deployment Patterns
- **Shadow** — send traffic to new prompt/model, discard output, compare offline
- **Canary** — 1% → 5% → 25% → 50% → 100% with auto-halt
- **Blue-green** — full swap with instant rollback
- **Feature flags** — per-user, per-tenant, per-segment targeting
- **Ring-based** — internal → beta → GA rings

### 2. What Counts as a "Deploy"
- Prompt text change
- Model version change (even minor)
- Temperature / sampling parameter change
- Tool list or schema change
- Retrieval config (chunk size, k, reranker)
- Guardrail threshold change

### 3. Flag Platforms
- LaunchDarkly, Statsig, GrowthBook, Unleash, ConfigCat
- Self-host: OpenFeature + spec-compliant provider
- AI-specific: PromptLayer, Langfuse prompts, Braintrust

### 4. Gate Criteria
- Eval regression suite: green
- Red-team suite: green
- Cost delta: within budget
- Latency p95: within SLO
- Shadow comparison: no quality regression

### 5. Auto-Rollback Triggers
- Error rate > baseline + X%
- Refusal rate spike
- User thumbs-down rate spike
- p95 latency SLO burn
- Cost anomaly
- Guardrail violation rate

### 6. Kill Switches
- Feature-level disable (serve canned response)
- Tool-level disable (remove from agent's toolkit)
- Model-level failover to backup provider
- Global "safe mode" — most conservative settings

### 7. Prompt Versioning
- Git-tracked or registry-tracked (see prompt-governance)
- Semantic versions for prompts too
- Deploy ID = prompt_hash + model_id + config_hash
- Every response logs deploy ID for postmortems

### 8. Rollout Playbook
1. PR with prompt/model change
2. Offline eval delta in PR comment
3. Shadow in staging 24h
4. Canary 1% with guardrails armed
5. Gradual ramp with dashboards
6. 100% with 7-day observation
7. Remove old flag after stability confirmed

## Anti-patterns
- Editing prompts in prod dashboard with no review
- Deploying model upgrade without shadow
- No kill switch — entire feature must be reverted via deploy
- Flag debt (hundreds of stale flags)

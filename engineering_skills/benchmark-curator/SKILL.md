---
name: "benchmark-curator"
description: "Use when the user asks to build or curate benchmarks for AI systems — domain-specific eval sets, holdout protection, leaderboards, contamination checks, or public benchmark selection (MMLU, GPQA, SWE-bench, etc.)."
---

# Benchmark Curator

## Overview
Benchmarks that actually measure what matters. Avoid contamination, gaming, and misleading aggregates.

## Core Competencies

### 1. Benchmark Types
- **Capability** (MMLU, GPQA, MATH) — general intelligence
- **Task-specific** (SWE-bench, HumanEval, τ-bench, WebArena)
- **Safety** (HarmBench, JailbreakBench, TruthfulQA)
- **Domain** (MedQA, LegalBench, FinanceBench)
- **Internal** — your product's golden tasks

### 2. Construction Principles
- Tasks with objective scoring where possible
- Canary strings to detect training-set contamination
- Private holdout never shared externally
- Difficulty gradient (easy/medium/hard labeled)
- Sample size per category for statistical power (n≥30)

### 3. Contamination Prevention
- Hash/canary checks against model training date
- Paraphrase probes (does model know wording verbatim?)
- Rotating holdouts
- Private eval API (submit predictions, not see data)

### 4. Selection for Product Decisions
- Match benchmark distribution to prod distribution
- Multiple benchmarks — no single score wins
- Pareto frontier (cost × quality × latency)
- Avoid overfit to leaderboards

### 5. Scoring
- Exact match, F1, pass@k, ELO from pairwise
- LLM-as-judge with human calibration
- Error analysis bucketed by failure mode
- Per-task and aggregated (weighted) scores

### 6. Leaderboards
- Public: HELM, LMSYS Arena, Open LLM Leaderboard, SWE-bench
- Private internal leaderboard per product area
- Versioned (benchmark v1.2, results labeled)
- Reproducibility: exact prompts, temp, max tokens published

### 7. Lifecycle
- Saturation detection → retire or extend
- Periodic re-labeling for drift
- Contamination audits after major model releases
- Deprecation with migration plan

## Anti-patterns
- Training on the test set (intentionally or via scraping)
- Single aggregate score masking regressions
- Benchmark chasing that doesn't move product KPIs
- Publishing your holdout (it's no longer a holdout)

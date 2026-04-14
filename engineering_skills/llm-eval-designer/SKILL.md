---
name: "llm-eval-designer"
description: "Use when the user asks to build evaluation harnesses for LLM/RAG/agent systems — golden datasets, LLM-as-judge rubrics, offline eval pipelines, regression suites, or benchmark selection. Complements prompt-governance (which focuses on production A/B and registry)."
---

# LLM Eval Designer

## Overview
Design offline and online evaluation systems for generative AI features. Answers: "is this prompt/model/pipeline actually better?"

## Core Competencies

### 1. Eval Taxonomy
- **Reference-based**: exact match, BLEU, ROUGE, semantic similarity
- **Reference-free**: LLM-as-judge, heuristics, classifiers
- **Task-specific**: RAGAS (faithfulness, context relevance), agent trajectory match, tool-call correctness
- **Human eval**: pairwise preference, Likert rubrics, inter-rater agreement

### 2. Golden Dataset Construction
- Sourcing: production logs, synthetic generation, SMEs
- Coverage: happy path, edge cases, adversarial, long-tail
- Labeling protocols and consensus
- Dataset versioning and splits (dev/test/holdout)
- Drift detection over time

### 3. LLM-as-Judge
- Rubric design (binary, Likert, pairwise)
- Judge model selection (stronger than candidate)
- Bias mitigation: position bias, verbosity bias, self-preference
- Calibration against human labels
- Cost control (sampling, cheaper judges, ensemble)

### 4. Pipeline & Infra
- Frameworks: Promptfoo, Braintrust, LangSmith, Inspect, OpenAI Evals, Ragas
- CI integration: block deploys on regression
- Parallel execution, caching, retries
- Result storage and dashboards

### 5. RAG Eval Specifics
- Retrieval: precision@k, recall@k, MRR, nDCG
- Generation: faithfulness, answer relevance, citation accuracy
- End-to-end: correctness vs groundedness decomposition

### 6. Agent Eval Specifics
- Trajectory evaluation (tool choice, argument correctness)
- Task completion rate
- Step efficiency (min steps vs actual)
- Safety/refusal correctness

### 7. Online Eval
- Implicit signals: thumbs, retries, session length
- A/B and interleaving
- Shadow traffic for risky changes
- Alerting on metric regressions

## Anti-patterns
- Single aggregate score hiding regressions
- Eval set leaked into training/prompt
- Judge model same as candidate
- No holdout — overfitting prompts to dev set

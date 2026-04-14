---
name: "quality-monitoring"
description: "Use when the user asks to monitor AI output quality in production — online faithfulness/relevance scoring, embedding drift detection, hallucination alerts, topic drift, or continuous evaluation of live traffic."
---

# Quality Monitoring

## Overview
Offline evals catch known issues. Quality monitoring catches what you didn't think to test. Continuous measurement of live output quality.

## Core Competencies

### 1. Online Quality Signals
- **Implicit**: thumbs, copy, regenerate, edit, abandon, dwell time
- **Explicit**: CSAT surveys, post-task rating
- **Model-based**: LLM-as-judge on sampled live traffic
- **Rule-based**: citation presence, schema validity, length

### 2. Sampling Strategy
- Random sample (baseline rate e.g. 1%)
- Stratified by tenant / feature / risk
- Uncertainty-triggered (low-confidence responses)
- Disagreement-triggered (two guardrails disagree)
- Budget-aware (expensive judge = smaller sample)

### 3. Drift Detection
- **Input drift**: prompt distribution shift (embedding PSI, KS test)
- **Output drift**: response length, refusal rate, topic mix
- **Retrieval drift**: hit rate, score distribution
- **Embedding drift**: cluster centroid movement
- Compare rolling window vs baseline

### 4. Hallucination Detection
- Groundedness check (NLI model: does context entail answer?)
- Citation verification (cited chunk actually supports claim)
- Self-consistency (sample N, check agreement)
- Known-answer probes (canary questions with fixed right answer)

### 5. Safety Monitoring
- PII leakage rate in outputs
- Toxic output rate (moderation model on sample)
- Off-topic / out-of-scope rate
- Jailbreak success rate (canary attacks)

### 6. Quality SLOs
- Groundedness ≥ 95%
- Thumbs-down rate ≤ 2%
- Refusal accuracy ≥ 98% (refuses when should, answers when can)
- Schema validity ≥ 99.9%
- Budget error burn tracking

### 7. Closed Loop
- Low-quality samples → labeling queue → eval set + fine-tune data
- Alerts wired to on-call and product
- Weekly quality review with PM + eng + RAI
- Postmortems for quality incidents

### 8. Tooling
- Arize / Phoenix, Fiddler, WhyLabs (drift)
- Langfuse, LangSmith (online evals)
- Braintrust, Patronus, Galileo (quality scoring)
- Custom: OTel metrics + judge pipeline

## Anti-patterns
- 100% LLM-judge on all traffic (expensive, noisy)
- No baseline — can't detect drift
- Alerting on raw scores without trend
- Quality signals logged but nobody owns reviewing them

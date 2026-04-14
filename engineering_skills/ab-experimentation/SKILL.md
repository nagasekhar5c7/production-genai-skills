---
name: "ab-experimentation"
description: "Use when the user asks to run online experiments on AI features — A/B test design, sample sizing, interleaving, CUPED variance reduction, or rolling out prompt/model changes behind flags."
---

# A/B Experimentation

## Overview
Online experimentation tailored to AI features — where metrics are noisy, users are heterogeneous, and quality is subjective.

## Core Competencies

### 1. Experiment Design
- Hypothesis → primary metric → guardrail metrics
- Unit of randomization: user, session, request
- Exposure logging (only count exposed users)
- Mutually exclusive vs overlapping layers
- Feature flags as experiment vehicle (LaunchDarkly, Statsig, GrowthBook, Unleash)

### 2. AI-Specific Metrics
- **Primary**: task success, copy-out rate, conversion
- **Quality proxies**: thumbs up/down, regenerate rate, session length
- **Guardrails**: latency p95, cost per request, refusal rate, error rate
- **Retention**: DAU, return-next-day, feature adoption

### 3. Sample Sizing
- Minimum detectable effect (MDE) from product ambition
- Power 0.8, alpha 0.05 baseline
- Variance estimation from pilot / historical data
- Runtime = users needed / daily traffic
- Sequential testing (mSPRT) for early stopping

### 4. Variance Reduction
- **CUPED** — pre-experiment covariates
- Stratified randomization by user segment
- Trigger analysis (analyze only users who saw feature)
- Winsorization for heavy-tailed cost/latency

### 5. Specialized Designs
- **Interleaving** for ranking / retrieval (higher power than A/B)
- **Switchback** for marketplace / shared-resource effects
- **Holdout** (long-running control) for cumulative effects
- **Quasi-experiments** when randomization is impossible

### 6. Non-Inferiority Tests
- Cheaper model not worse than expensive one
- Prompt simplification holds quality
- Reject if regression > epsilon

### 7. Analysis
- Segment cuts (new vs power user, geo, device)
- Novelty and primacy effects (discard first 48h)
- Multiple-comparison correction (Bonferroni / BH)
- Effect size + CI, not just p-value

### 8. Rollout Playbook
- Shadow → 1% → 10% → 50% → 100%
- Auto-rollback on guardrail violation
- Holdout retained for 30d post-launch
- Post-launch monitoring ≠ experiment

## Anti-patterns
- Peeking at p-values daily without sequential correction
- Shipping on directional lift without significance
- No guardrails — shipping quality regression for engagement
- Ignoring Simpson's paradox in segment analysis

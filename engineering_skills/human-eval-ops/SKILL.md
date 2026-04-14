---
name: "human-eval-ops"
description: "Use when the user asks to operationalize human evaluation for LLM outputs — labeling workflows, annotator training, inter-rater agreement, rubric design, vendor management (Scale, Surge, Labelbox), or SME review queues."
---

# Human Eval Ops

## Overview
Humans remain the gold standard for AI quality. Build the machinery to get high-signal, low-bias labels at scale.

## Core Competencies

### 1. Rubric Design
- Binary (acceptable / not) for fast throughput
- Likert (1–5) with anchor examples per level
- Pairwise preference (A vs B, ties allowed)
- Multi-dimensional (helpfulness, harmlessness, groundedness)
- Free-text rationale for disagreement analysis

### 2. Annotator Workflow
- Onboarding + calibration set before live tasks
- Gold questions interleaved (quality gate)
- Disagreement resolution: adjudication by senior annotator
- Feedback loops to rubric (living doc)
- Pay per task + quality bonus

### 3. Inter-Rater Agreement
- Cohen's kappa (2 raters), Fleiss' kappa (n raters)
- Krippendorff's alpha (ordinal/missing data)
- Target >0.7; investigate <0.6
- Per-dimension agreement, not just aggregate

### 4. Task Design
- Atomic tasks (one judgment per screen)
- Context sufficient but not overwhelming
- Reference material linked, not pasted
- Time-per-task tracking (detect rushing)

### 5. Vendor Selection
- **Scale AI, Surge, Invisible, Prolific** — general labeling
- **Labelbox, Label Studio** — platform + own labelers
- **SMEs in-house** — legal, medical, code, domain
- NDA / data residency / PHI constraints

### 6. SME Review Pipelines
- Active learning: route uncertain cases to SMEs
- Disagreement-triggered escalation
- Budget per week (SME time is scarcest resource)
- Outputs feed eval set + fine-tune data

### 7. Bias & Ethics
- Annotator demographics tracking (when appropriate)
- Fair pay (minimum wage + quality bonus)
- Trauma-informed workflows for harmful content
- Rotation to prevent burnout

### 8. Tooling
- Label Studio, Argilla, Lilac, Prodigy
- Braintrust / LangSmith human-review UIs
- Custom: Streamlit/Gradio for rapid internal rubrics

## Anti-patterns
- One annotator = ground truth
- Rubric written once, never revised
- No calibration — labels drift across weeks
- Labeling harmful content without annotator support
- Paying below local minimum wage

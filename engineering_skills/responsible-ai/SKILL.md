---
name: "responsible-ai"
description: "Use when the user asks about responsible AI practices — bias/fairness audits, explainability, transparency reports, human oversight design, accessibility, or sociotechnical risk assessment."
---

# Responsible AI

## Overview
Engineer AI that is fair, accountable, transparent, and safe for people. Combines technical practice with sociotechnical thinking.

## Core Competencies

### 1. Fairness
- Definitions: demographic parity, equal opportunity, equalized odds, calibration
- Acknowledge incompatibility of definitions (can't satisfy all)
- Protected attribute handling (proxies, intersectionality)
- Measurement: Fairlearn, Aequitas, What-If Tool
- Mitigations: re-sampling, re-weighting, post-processing, constrained optimization

### 2. Bias Audits
- Source: training data, RAG corpus, prompts, feedback
- Subgroup performance reporting (not just aggregate)
- Stereotype and representation tests
- Red-team probes for demographic bias
- External audits for high-stakes systems

### 3. Explainability
- Global: how does the system behave overall
- Local: why this output for this input
- Post-hoc: LIME, SHAP, integrated gradients (mostly for classifiers)
- For LLMs: chain-of-thought disclosure, citations, feature attribution (limited)
- User-facing explanations vs auditor-facing

### 4. Transparency
- Disclose AI use to users (per EU AI Act Art. 52)
- Publish model / data cards
- Annual transparency reports (Anthropic, OpenAI precedent)
- Provenance signals (C2PA, watermarks)

### 5. Human Oversight
- HITL for consequential decisions (hiring, credit, medical, legal)
- Override mechanisms visible and easy
- Training for human reviewers (avoid automation bias)
- Workload design (can't meaningfully review 500 cases/hr)

### 6. Accessibility
- WCAG for chat UIs
- Screen reader friendly streaming
- Alternative modalities (voice, simplified text)
- Language coverage and quality by locale

### 7. Sociotechnical Risk
- Stakeholder mapping (who is affected, not just users)
- Failure mode analysis including downstream social effects
- Dual-use consideration
- Consultation with affected communities

### 8. Content Provenance
- C2PA content credentials
- Watermarking for AI-generated media
- Source attribution for RAG

### 9. Tooling
- Fairlearn, AIF360, What-If Tool, Aequitas
- Model card toolkits
- Credo AI, Holistic AI, Fairly AI platforms
- HELM, BOLD, StereoSet, BBQ benchmarks

### 10. Process
- RAI review at design stage (not at launch)
- RAI checklist per PR touching AI behavior
- Diverse review panels
- Post-launch community feedback channels

## Anti-patterns
- Fairness as a checkbox after launch
- Removing protected attributes (proxies still leak)
- Human-in-the-loop with no time to actually review
- Transparency report that omits failures

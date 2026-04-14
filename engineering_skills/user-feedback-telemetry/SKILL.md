---
name: "user-feedback-telemetry"
description: "Use when the user asks to instrument and analyze user feedback on AI features — thumbs up/down, regenerate, copy-out, edit-and-resend, abandonment, CSAT, and closing the loop to evals and fine-tuning."
---

# User Feedback Telemetry

## Overview
User signals are the richest quality data you have. Capture, aggregate, and feed them back into the system.

## Core Competencies

### 1. Signal Taxonomy
- **Positive**: thumbs up, copy, save, share, downstream conversion
- **Negative**: thumbs down, regenerate, edit, abandon, stop button
- **Implicit**: dwell time, scroll, follow-up question as correction
- **Explicit**: inline "why?" dialog, CSAT survey, NPS

### 2. Instrumentation
- Every AI response has a response_id / trace_id
- Feedback events linked to response_id
- Capture context: prompt, output, retrieved docs, tool calls, session
- Client and server-side event consistency

### 3. UX for Feedback
- Low-friction primary (thumbs) visible always
- Secondary reason selector on negative (hallucination / off-topic / unsafe / slow / other)
- Free-text optional, never required
- Thank-you confirmation, no dark patterns

### 4. Aggregation
- Per-feature, per-tenant, per-model, per-prompt-version
- Time series with anomaly detection
- Segmented: new vs returning, geography, device
- Cohort analysis post-deployment

### 5. Closing the Loop
- Negative feedback → eval set candidate queue
- Edit-and-resend → preference pair (original vs edited)
- High-confidence negatives → fine-tune data (with review)
- Positive feedback → golden examples for few-shot

### 6. Preference Data Generation
- Pairwise: thumbs-up vs regenerate-before-it
- Edit deltas as DPO training pairs
- Filter for quality before training (SME review)

### 7. Privacy
- User consent for feedback capture
- PII scrub before storing prompts/outputs
- Retention policy (e.g. 90d raw, aggregates forever)
- Right-to-delete propagation

### 8. Dashboards
- Thumbs-down rate trend
- Regenerate rate per prompt version
- Top failure reasons
- Per-user feedback outliers (for abuse detection)

## Anti-patterns
- Thumbs with no "why" — just noise
- Feedback stored but never reviewed
- Training on feedback without quality gate (users lie / troll)
- No response_id linking — can't correlate feedback to trace

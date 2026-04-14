---
name: "ai-audit-logging"
description: "Use when the user asks to design audit logging for AI systems — immutable logs of prompts/outputs/tool-calls/decisions, retention, redaction, legal hold, tamper-evidence, and regulator-ready log export."
---

# AI Audit Logging

## Overview
Log AI decisions so you can reconstruct, explain, and defend them. Distinct from observability — audit logs are for auditors, regulators, and courts.

## Core Competencies

### 1. What to Log
- Request: user id, tenant, session, timestamp, feature
- Prompt: rendered prompt, variables, retrieved context, tool schemas
- Model: provider, model id, version, temperature, params
- Response: output text, tool calls, structured output
- Decisions: guardrail verdicts, policy checks, escalations
- Actions: tool invocations and their effects
- Feedback: user ratings, corrections

### 2. Integrity & Tamper-Evidence
- Append-only storage (S3 Object Lock, WORM)
- Hash chaining (each log entry hashes previous)
- Signed batches (KMS, HSM)
- Merkle trees for batch proofs
- Blockchain-anchored hashes for high-assurance

### 3. Retention & Legal Hold
- Retention schedule per data class (e.g. 7yr finance, 6yr health)
- Legal-hold API (freeze delete on subset)
- Right-to-erasure (GDPR) with tombstone, not actual delete, where required
- Cross-border data residency

### 4. Redaction & PII
- Redact-at-ingest (can't remove later)
- Reversible pseudonymization with key escrow (for lawful reversal)
- Structured-field redaction vs free-text NER
- Differential privacy for aggregate exports

### 5. Access Control
- Break-glass with 4-eyes approval
- Purpose-binding (why are you reading this?)
- Full access logs (meta-audit)
- Role separation: ops vs audit

### 6. Query & Export
- Trace reconstruction by user / session / incident
- Regulator export formats (CSV, JSON, SARIF-like for AI)
- Subject access request (SAR) workflow
- Evidence packaging for disputes

### 7. Decision Explanation Artifacts
- For each consequential decision: inputs, model, rationale, overrides
- Human-review record where HITL applies
- Retention ≥ appeal window

### 8. Standards & Mapping
- NIST AI RMF Govern/Map/Measure/Manage
- ISO/IEC 42001 AI management system
- EU AI Act Article 12 (automatic logging for high-risk)
- SOC 2 CC7
- HIPAA audit controls, PCI 10.x

## Anti-patterns
- Audit logs in mutable storage
- Logging raw PII "we'll redact later"
- Same system for obs + audit (obs gets pruned, audit needs 7yr)
- No integrity mechanism — logs useless in court

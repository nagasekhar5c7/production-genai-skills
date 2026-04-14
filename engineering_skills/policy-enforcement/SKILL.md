---
name: "policy-enforcement"
description: "Use when the user asks to enforce AI policies as code — allowed models/tools/data per context, tenant isolation proofs, OPA/Rego policies, egress filtering, or runtime policy decisions for agents."
---

# Policy Enforcement

## Overview
Codify "what is allowed" so it's enforced at runtime, not in review docs. Policy-as-code for AI systems.

## Core Competencies

### 1. Policy Domains
- Which models may process which data classes
- Which tools agents may call in which contexts
- Which users/tenants see which features
- Data residency (EU data stays in EU model endpoint)
- Retention (how long can we store this)
- Provider allowlist per data class

### 2. Policy-as-Code Engines
- **OPA / Rego** — most flexible, works for APIs + k8s
- **Cedar** (AWS) — simpler, verifiable
- **Casbin** — RBAC/ABAC
- **AWS Verified Permissions, Google Zanzibar-style**
- Decision APIs exposed as sidecars or libraries

### 3. Enforcement Points
- **Ingress** — validate request against tenant policy before LLM call
- **Retrieval** — filter corpus by ACL / data class
- **Tool-call gate** — check tool × context × user before execution
- **Egress** — redact / block output violating policy
- **Storage** — WORM/retention enforcement

### 4. Tenant Isolation
- Namespace in vector DB per tenant
- Separate API keys / endpoints per residency region
- Formal proofs for regulators (documented flows)
- Testing: cross-tenant probes in CI

### 5. Agent Agency Limits
- Whitelist of tools per task type
- Per-tool rate limits and spend caps
- Multi-party approval for destructive actions (send email, make payment)
- Time-windowed permissions
- Kill-switch per tool

### 6. Data Classification
- Tag data: public / internal / confidential / restricted / regulated
- Automatic tag propagation through pipelines
- Policy references tags, not specific fields

### 7. Egress Controls
- URL allowlist for agent browsing
- Outbound domain filtering
- DLP on tool outputs before sending to LLM
- Screenshot / image egress checks

### 8. Evidence & Audit
- Every policy decision logged with rule id
- Denial reasons surfaced to user (where safe)
- Policy change review like code (PRs, approvals)
- Versioned policy with rollback

### 9. Testing Policies
- Unit tests for Rego / Cedar
- Conformance tests (expected allow/deny table)
- Property tests (no policy allows X for tenant Y)
- Simulation on historical traffic

## Anti-patterns
- Policy in prose docs, not enforced
- Hardcoding tenant isolation in app code (no central proof)
- No deny-by-default — new tool automatically available to all agents
- Policy changes without audit trail

---
name: "incident-governance"
description: "Use when the user asks to handle AI incidents — runbooks for hallucination spikes / provider outages / jailbreak incidents, RCA templates, regulator disclosure, post-mortem practices, and feeding lessons back into the system."
---

# Incident Governance

## Overview
AI systems fail in new ways. Treat hallucination spikes, jailbreak successes, and quality regressions as first-class incidents with their own response playbooks.

## Core Competencies

### 1. AI Incident Taxonomy
- **Quality**: hallucination spike, quality regression, drift
- **Safety**: jailbreak success, harmful output generated, PII leak
- **Availability**: provider outage, rate-limit exhaustion, latency SLO burn
- **Security**: prompt injection success, data exfil, model theft
- **Compliance**: policy violation, unauthorized data use, residency breach
- **Cost**: runaway spend, abuse-driven cost spike

### 2. Severity Matrix
- SEV1: user harm, data leak, regulator-reportable, >$X impact
- SEV2: measurable quality regression, partial outage
- SEV3: degraded experience, workaround exists
- SEV4: cosmetic / self-healed

### 3. Detection Sources
- Quality monitoring (see quality-monitoring)
- User reports (support, social, app store)
- Security findings (red-team, bug bounty, external disclosure)
- Regulator inquiry
- Press / PR

### 4. Response Playbooks
- **Hallucination spike**: identify prompt/model change, rollback, expand eval coverage
- **Jailbreak**: disable affected feature or tighten guardrail, add attack to red-team suite
- **Provider outage**: failover to secondary, queue non-urgent, user comms
- **PII leak**: containment, affected-user enumeration, DPO notification, breach notice
- **Runaway cost**: throttle, identify tenant/prompt, circuit-break

### 5. Roles
- Incident Commander (IC) — coordinates, not hands-on
- Ops lead, Comms lead, RAI/legal lead
- SME on call (model, data, product)
- Scribe (timeline)

### 6. Communication
- Internal: incident channel, status page updates
- User-facing: transparent status, timeline, remediation
- Regulator: within statutory window (GDPR 72h, EU AI Act post-market)
- Press: spokesperson only, approved statement

### 7. RCA & Post-Mortem
- Blameless, timeline-first
- Contributing factors (not single "root")
- Action items with owners and dates
- Shared with org; redacted for external where needed
- Themes tracked across incidents

### 8. Feedback Loops
- Failure → add to regression eval set
- Jailbreak → add to red-team suite + guardrail
- Outage → add to chaos tests
- Policy gap → update policy-as-code

### 9. Regulator-Facing
- AI incident register (per ISO 42001, EU AI Act)
- OECD AI Incident reporting (voluntary but growing)
- Evidence: audit logs, decisions, human oversight records

### 10. Tooling
- PagerDuty / Incident.io / FireHydrant
- Status pages (Statuspage, Instatus)
- War-room (Slack huddle + doc template)
- Post-mortem trackers

## Anti-patterns
- Treating hallucinations as "just model behavior," not incidents
- No distinct AI runbooks (generic ops playbook misses safety/RAI steps)
- Post-mortems without action items
- Same owner for detection and response (no separation)

---
name: "manual-qa-playbook"
description: "Use when the user asks to design manual/exploratory QA for AI features — test charters, bug-report templates for non-deterministic outputs, triage workflows, release sign-off checklists."
---

# Manual QA Playbook

## Overview
Humans catch what automation misses in AI products: tone, hallucinations, edge cultural issues, UX friction. Make manual QA structured, repeatable, and fast.

## Core Competencies

### 1. Test Charters (Session-Based)
- Time-boxed (60–90 min) exploratory sessions with a goal
- Charter format: mission, areas, risks, oracle
- Debrief notes → bug backlog + new automated tests

### 2. Risk-Based Focus Areas
- Hallucination on adjacent-domain queries
- Refusals on legitimate requests
- PII echo-back
- Cross-tenant / ACL leakage
- Tone and persona drift
- Multilingual and locale issues
- Accessibility (screen reader with streaming)

### 3. Bug Reports for Non-Deterministic Systems
- Reproduction: seed, model version, exact prompt, retrieved context
- Frequency estimate (1/10? 1/100?)
- Severity × likelihood matrix
- Full conversation trace, not just last message
- Link to trace ID in observability

### 4. Triage & Routing
- Hallucination → eval team (add to regression set)
- Refusal → policy team
- Latency/UX → engineering
- Content safety → responsible-ai / compliance

### 5. Release Sign-Off Checklist
- Regression eval pass
- Red-team suite pass
- Manual smoke in staging with real model
- Rollback plan documented
- Kill-switch tested

### 6. Crowdsourced / Dogfood
- Internal beta with structured feedback forms
- Customer advisory program for risky features
- Bug bounty scope for prompt injection

### 7. Tools
- TestRail, Xray, Zephyr for case management
- Linear / Jira with AI-specific fields
- Loom / Rerun.io for session recording

## Anti-patterns
- "It worked when I tried it once" as sign-off
- No reproduction details — devs can't debug
- Manual QA as the only safety net (doesn't scale)
- Skipping red-team pass for "small" prompt changes

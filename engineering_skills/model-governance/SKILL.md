---
name: "model-governance"
description: "Use when the user asks to govern models and prompts as organizational assets — inventory/registry, model cards, data cards, approval workflows, usage policies, or lifecycle management across teams."
---

# Model Governance

## Overview
Know what AI you're running, where, why, and who approved it. The backbone of responsible AI at scale.

## Core Competencies

### 1. AI System Inventory
- Registry of every AI-using feature/product
- Owner, purpose, users, criticality tier
- Models used (provider, version, fine-tune lineage)
- Data sources (training, RAG corpus, fine-tune)
- Risk tier (EU AI Act: minimal / limited / high / unacceptable)
- Last review date

### 2. Model Cards
- Model name, version, provider
- Intended use and out-of-scope uses
- Training data summary
- Evaluation results (capability + safety benchmarks)
- Known limitations and biases
- Environmental footprint
- Reference: Google "Model Cards for Model Reporting"

### 3. Data Cards
- Source, collection method, consent basis
- Composition (languages, demographics, domains)
- Preprocessing steps
- Known gaps and biases
- Refresh cadence
- Reference: Google Data Cards, Datasheets for Datasets

### 4. Prompt Registry
- Every production prompt versioned, owned, reviewed
- Metadata: purpose, model constraints, eval set link
- Change approvals for high-risk prompts
- Deprecation workflow

### 5. Approval Workflows
- New AI system intake form → risk triage
- High-risk: security + legal + RAI + product sign-off
- Medium: eng lead + RAI checklist
- Low: team lead
- Re-approval on material change (model swap, new data)

### 6. Policies
- Approved-models list (which providers, which versions)
- Approved-data list (can this corpus be used for this purpose)
- Prohibited uses (per org policy + law)
- Provider/subprocessor approvals

### 7. Lifecycle
- Propose → review → approve → deploy → monitor → renew → deprecate → retire
- Scheduled re-reviews (annual or on trigger)
- Sunset communication to users

### 8. Tooling
- Collibra, Alation, Atlan (data governance extended)
- Weights & Biases Model Registry, MLflow Registry
- Credo AI, Holistic AI, Fairly AI (AI governance platforms)
- Custom: Notion + JIRA + Git with schema

### 9. Roles
- AI governance council (cross-functional)
- Responsible AI lead
- Model owner per system
- Data steward per corpus

## Anti-patterns
- Shadow AI — teams shipping LLM features nobody tracks
- One-time approval, never re-reviewed
- Model card as marketing document
- No prompt registry — prompts live in random code and configs

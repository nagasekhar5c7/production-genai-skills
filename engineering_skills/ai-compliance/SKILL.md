---
name: "ai-compliance"
description: "Use when the user asks about AI regulatory compliance — EU AI Act, NIST AI RMF, ISO/IEC 42001, SOC 2 AI addendum, HIPAA/GDPR for AI, DPIAs, or sector-specific rules (finance, health, hiring)."
---

# AI Compliance

## Overview
Translate AI regulations into concrete engineering and operational requirements. Avoid fines and market bans.

## Core Competencies

### 1. EU AI Act (in force; high-risk obligations 2026)
- Risk tiers: unacceptable, high, limited, minimal
- Prohibited practices (social scoring, real-time biometric ID in public)
- High-risk: Annex III (hiring, credit, medical, critical infra, justice)
- Obligations: risk mgmt, data governance, logging, human oversight, transparency, accuracy/robustness, post-market monitoring
- GPAI (foundation model) obligations
- Conformity assessment + CE marking for high-risk

### 2. NIST AI RMF 1.0
- Four functions: Govern, Map, Measure, Manage
- Profiles per use case
- Voluntary but referenced by US federal procurement

### 3. ISO / IEC Standards
- **ISO/IEC 42001** — AI management system (certifiable)
- **ISO/IEC 23894** — AI risk management guidance
- **ISO/IEC 42005** — AI impact assessment
- **ISO/IEC 5259** — data quality for analytics/ML

### 4. US Federal & State
- NIST AI RMF + Executive Orders
- OMB M-24-10 for federal agencies
- Colorado AI Act (2026, high-risk)
- NYC Local Law 144 (AEDT for hiring)
- California SB 1001, AB 2013 training data disclosure
- Illinois AI Video Interview Act

### 5. Sectoral
- **Health**: FDA SaMD, HIPAA, EU MDR
- **Finance**: SR 11-7 model risk, NYDFS, EU DORA
- **Hiring**: NYC LL144, EEOC guidance
- **Education**: FERPA, state laws
- **Children**: COPPA, age-appropriate design

### 6. Privacy for AI
- GDPR Art. 22 automated decisions
- DPIAs for high-risk processing
- Lawful basis for training data
- Right to explanation, erasure, rectification
- CCPA/CPRA ADM opt-out

### 7. Copyright & IP
- Training data licensing
- Output ownership (jurisdictional)
- Watermarking and provenance (C2PA)
- Opt-out registries (robots.txt for AI, ai.txt)

### 8. Evidence & Artifacts
- AI system registry with risk tiers
- DPIAs / algorithmic impact assessments
- Model + data cards
- Eval and red-team reports
- Incident logs (see incident-governance)
- Post-market monitoring reports
- Human oversight procedures

### 9. Compliance Operations
- Control mapping: one control → many regs
- Continuous controls monitoring (CCM)
- Third-party (provider) due diligence and DPAs
- Regulator communication playbook

## Anti-patterns
- Treating compliance as one-time certification
- Copy-paste model card with no real evaluation
- No DPIA for clearly high-risk use cases
- Ignoring provider subprocessor obligations

---
name: "guardrails-safety"
description: "Use when the user asks to add safety, guardrails, or content moderation to LLM systems — PII redaction, prompt-injection defense, jailbreak resistance, output moderation, topical scoping, or abuse prevention."
---

# Guardrails & Safety

## Overview
Defend LLM applications against unsafe inputs, unsafe outputs, and misuse. Layered defenses at input, model, and output boundaries.

## Core Competencies

### 1. Threat Model
- **Prompt injection** (direct and indirect via retrieved content)
- **Jailbreaks** (roleplay, encoding, multi-turn escalation)
- **Data exfiltration** via tool use or URL rendering
- **PII / secret leakage** in prompts or outputs
- **Hallucination** causing real-world harm
- **Abuse**: spam, harassment, CSAM, CBRN, malware generation
- **Cost / DoS**: infinite loops, token bombs

### 2. Input Guardrails
- PII detection and redaction (Presidio, regex, NER models)
- Prompt-injection classifiers (Rebuff, PromptGuard, Llama Guard)
- Topical scope filters (off-topic rejection)
- Rate limiting and quotas per user/tenant
- Input length and content-type validation

### 3. Model-Layer Defenses
- Strong system prompts with instruction hierarchy
- Separation of trusted vs untrusted content (XML tags, "user data" framing)
- Tool allowlisting per context
- Constrained decoding for structured outputs
- Spotlighting / datamarking retrieved content

### 4. Output Guardrails
- Moderation APIs (OpenAI Moderation, Perspective, Azure Content Safety)
- PII re-scan on output
- Citation / grounding verification (reject ungrounded claims)
- URL and markdown-image sanitization (prevent data exfil)
- Schema validation and repair

### 5. Frameworks
- NVIDIA NeMo Guardrails
- Guardrails AI
- Llama Guard / ShieldGemma / Prompt Guard
- LangChain / LlamaIndex output parsers
- Lakera, Protect AI

### 6. Testing
- Red-team prompt libraries (GarakAI, PyRIT, promptfoo attacks)
- Continuous adversarial suites in CI
- Canary prompts in production
- Incident response playbook

### 7. Compliance Adjacencies
- GDPR / CCPA data handling
- SOC2 logging boundaries
- HIPAA / PHI for healthcare
- EU AI Act risk tiers
- Audit trails for decisions

## Anti-patterns
- Single-layer defense (only input OR only output)
- Trusting retrieved content as if it were system prompt
- Logging raw prompts containing PII
- Regex-only PII detection for unstructured text

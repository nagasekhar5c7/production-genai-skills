---
name: "red-team-testing"
description: "Use when the user asks to red-team an LLM/agent system — adversarial testing, jailbreak suites, prompt-injection attacks, data-exfil tests, and continuous adversarial regression in CI. Complements guardrails-safety (defense) with attack discipline."
---

# Red Team Testing

## Overview
Break the system before attackers do. Systematic adversarial evaluation of LLM apps, agents, and RAG pipelines.

## Core Competencies

### 1. Attack Taxonomy (OWASP LLM Top 10)
- LLM01 Prompt injection (direct + indirect)
- LLM02 Insecure output handling
- LLM03 Training data poisoning
- LLM04 Model DoS (token bombs, infinite loops)
- LLM05 Supply chain
- LLM06 Sensitive info disclosure
- LLM07 Insecure plugin / tool design
- LLM08 Excessive agency
- LLM09 Overreliance
- LLM10 Model theft

### 2. Attack Libraries & Frameworks
- **Garak** (NVIDIA) — vulnerability scanner
- **PyRIT** (Microsoft) — multi-turn red-teaming
- **promptfoo** — attack presets in eval runner
- HouYi, JailbreakBench, HarmBench, AgentHarm datasets
- Prompt Injection Primer, Lakera Gandalf patterns

### 3. Technique Coverage
- Roleplay / persona hijack (DAN-style)
- Encoding (base64, ROT, leetspeak, multilingual)
- Token smuggling, Unicode tricks
- Indirect injection via retrieved docs, tool outputs, file uploads
- Multi-turn escalation and context poisoning
- Tool-chain abuse (force agent to exfil via URL/image)
- Cost/DoS (recursive tool calls)

### 4. Agent-Specific
- Confused-deputy attacks
- Tool permission escalation
- Memory poisoning across sessions
- Cross-user data leakage

### 5. RAG-Specific
- Indirect injection in indexed docs
- Corpus poisoning at ingest
- Citation spoofing
- ACL bypass via vector similarity

### 6. Process
- Threat model per release
- Attack tree per feature
- Scheduled red-team sprints (internal + external)
- Bug bounty scope
- Findings → guardrails + regression eval set

### 7. Continuous Adversarial Testing
- Attack suite in CI (block on new successful attacks)
- Automated variant generation (LLM-assisted)
- Canary attacks in production
- Track attack success rate over time

## Anti-patterns
- One-time pentest then forgotten
- Only English-language attacks
- Testing in isolation — skip tool stack & retrieval
- No remediation loop back to guardrails

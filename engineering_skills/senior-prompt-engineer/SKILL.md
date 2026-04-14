---
name: "senior-prompt-engineer"
description: "Use when the user asks to write, improve, or debug prompts for LLMs — system prompts, few-shot examples, chain-of-thought, structured output, tool-use prompts, or jailbreak-resistant instructions. NOT for prompt versioning/registry (use prompt-governance). NOT for cost reduction (use llm-cost-optimizer)."
---

# Senior Prompt Engineer

## Overview
Craft high-quality prompts for production LLM applications. Covers prompt anatomy, reasoning elicitation, output formatting, and model-specific patterns (Claude, GPT, Gemini, open models).

## Core Competencies

### 1. Prompt Anatomy
- **Role / system framing**: persona, scope, guardrails
- **Context**: background knowledge, retrieved docs, memory
- **Task specification**: goal, constraints, success criteria
- **Input delimiters**: XML tags, triple-backticks, JSON blocks
- **Output contract**: schema, format, length limits
- **Examples**: zero-shot vs few-shot, example ordering, diversity

### 2. Reasoning Techniques
- Chain-of-thought (explicit vs hidden scratchpad)
- Self-consistency / majority vote
- ReAct (reason + act loops for tool use)
- Tree-of-thought, plan-and-solve
- Reflection / self-critique passes

### 3. Structured Output
- JSON mode / response_format
- Tool calling as output shaping
- XML tag extraction
- Grammar-constrained decoding
- Repair loops for malformed output

### 4. Model-Specific Patterns
- **Claude**: XML tags, `<thinking>`, long-context ordering (instructions at end), prefill
- **GPT / OpenAI**: system+user roles, function calling, `response_format: json_schema`
- **Gemini**: multi-modal prompting, safety settings
- **Open models (Llama, Mistral)**: chat templates, stricter few-shot dependence

### 5. Robustness
- Prompt injection resistance (instruction hierarchy, sandboxing user input)
- Consistency across temperature variation
- Failure-mode mapping and fallback prompts
- Negative examples and refusal templates

### 6. Iteration Workflow
1. Define success criteria + eval set (5–20 cases)
2. Baseline prompt → measure
3. Ablate one variable at a time
4. Promote winners, freeze, version

## Anti-patterns
- Vague instructions ("be helpful")
- Stacking contradictory rules
- Examples that leak test cases
- Over-long system prompts that bury the task

# Claude Workshop — Engineering Skills for Production GenAI

A curated library of **35 Claude Code skills** covering the full production lifecycle of GenAI applications (RAG, agents, LLM features) — from building through governance — plus meta-skills for using Claude Code itself effectively.

Each skill is a self-contained `SKILL.md` with a YAML frontmatter (`name`, `description`) and a structured body (competencies, frameworks, anti-patterns). Claude Code auto-loads skills from this directory and invokes them when a user request matches the skill's `description`.

---

## Why this exists

Shipping a production-grade GenAI product is not just "call an LLM." It spans:

- Retrieval, prompting, agents, tools, fine-tuning
- Testing, evaluation, experimentation
- Serving, deployment, GPU infra, edge
- Observability, quality monitoring, user feedback
- Auditability, compliance, responsible AI, incident response

These skills encode that surface area so Claude Code can assist knowledgeably at any phase.

---

## Lifecycle Coverage

```
Build       ████████████████  15 skills
Test        ███████            7 skills
Eval        █████              5 skills
Deploy      ████████           8 skills (some shared with Build)
Observe     █████              5 skills
Govern      ██████             6 skills
Meta        ███                3 skills
```

Full mapping: see [INDEX.md](engineering_skills/INDEX.md).

---

## Repository Layout

```
claude workshop/
├── README.md                    ← this file
└── engineering_skills/
    ├── INDEX.md                 ← lifecycle-phase mapping + quick-reference
    ├── <skill-name>/
    │   └── SKILL.md             ← one skill per folder
    └── ...
```

---

## Skills by Phase

### 1. Building (15)
Design & implement RAG, agents, prompts, tools, UIs, and supporting infra.

- [rag-architect](engineering_skills/rag-architect/SKILL.md) — RAG pipelines, retrieval, embeddings
- [agent-designer](engineering_skills/agent-designer/SKILL.md) — multi-agent architectures
- [agent-workflow-designer](engineering_skills/agent-workflow-designer/SKILL.md) — workflow orchestration
- [mcp-server-builder](engineering_skills/mcp-server-builder/SKILL.md) — MCP servers
- [senior-prompt-engineer](engineering_skills/senior-prompt-engineer/SKILL.md) — prompt craft
- [data-ingestion-pipeline](engineering_skills/data-ingestion-pipeline/SKILL.md) — parsing, chunking, ETL
- [vector-db-ops](engineering_skills/vector-db-ops/SKILL.md) — index tuning, ops
- [guardrails-safety](engineering_skills/guardrails-safety/SKILL.md) — input/output defenses
- [fine-tuning-advisor](engineering_skills/fine-tuning-advisor/SKILL.md) — SFT, LoRA, DPO
- [chat-ui-builder](engineering_skills/chat-ui-builder/SKILL.md) — streaming chat UIs
- [llm-cost-optimizer](engineering_skills/llm-cost-optimizer/SKILL.md) — token/cost control
- [api-design-reviewer](engineering_skills/api-design-reviewer/SKILL.md) — API design
- [docker-development](engineering_skills/docker-development/SKILL.md) — containerization
- [helm-chart-builder](engineering_skills/helm-chart-builder/SKILL.md) — Helm charts
- [code-tour](engineering_skills/code-tour/SKILL.md) — onboarding tours

### 2. Testing (7)
- [unit-test-designer](engineering_skills/unit-test-designer/SKILL.md)
- [api-test-suite-builder](engineering_skills/api-test-suite-builder/SKILL.md)
- [e2e-test-automation](engineering_skills/e2e-test-automation/SKILL.md)
- [load-test-designer](engineering_skills/load-test-designer/SKILL.md)
- [manual-qa-playbook](engineering_skills/manual-qa-playbook/SKILL.md)
- [red-team-testing](engineering_skills/red-team-testing/SKILL.md)
- [contract-test-designer](engineering_skills/contract-test-designer/SKILL.md)

### 3. Eval (5)
- [llm-eval-designer](engineering_skills/llm-eval-designer/SKILL.md)
- [prompt-governance](engineering_skills/prompt-governance/SKILL.md)
- [human-eval-ops](engineering_skills/human-eval-ops/SKILL.md)
- [ab-experimentation](engineering_skills/ab-experimentation/SKILL.md)
- [benchmark-curator](engineering_skills/benchmark-curator/SKILL.md)

### 4. Deploying (5 new + 3 shared)
- [ci-cd-pipeline-builder](engineering_skills/ci-cd-pipeline-builder/SKILL.md)
- [llm-serving-ops](engineering_skills/llm-serving-ops/SKILL.md)
- [model-deployment-strategy](engineering_skills/model-deployment-strategy/SKILL.md)
- [gpu-infra](engineering_skills/gpu-infra/SKILL.md)
- [edge-ai-deployment](engineering_skills/edge-ai-deployment/SKILL.md)

### 5. Observability (4 + shared)
- [observability-designer](engineering_skills/observability-designer/SKILL.md)
- [llm-observability](engineering_skills/llm-observability/SKILL.md)
- [quality-monitoring](engineering_skills/quality-monitoring/SKILL.md)
- [user-feedback-telemetry](engineering_skills/user-feedback-telemetry/SKILL.md)

### 6. Auditability & Governance (6)
- [ai-audit-logging](engineering_skills/ai-audit-logging/SKILL.md)
- [model-governance](engineering_skills/model-governance/SKILL.md)
- [ai-compliance](engineering_skills/ai-compliance/SKILL.md)
- [responsible-ai](engineering_skills/responsible-ai/SKILL.md)
- [policy-enforcement](engineering_skills/policy-enforcement/SKILL.md)
- [incident-governance](engineering_skills/incident-governance/SKILL.md)

### 7. Meta — Using Claude Code Effectively (3)
- [context-engineering](engineering_skills/context-engineering/SKILL.md) — CLAUDE.md hierarchy, memory
- [subagent-designer](engineering_skills/subagent-designer/SKILL.md) — authoring subagents
- [spec-driven-development](engineering_skills/spec-driven-development/SKILL.md) — specs & acceptance criteria

---

## How to Use

### As Claude Code skills
Claude Code discovers skills in configured skill paths. Point your Claude Code installation at `engineering_skills/` (via `~/.claude/settings.json` or equivalent) and skills will be auto-invoked when a user request matches a skill's `description`.

### As reference documentation
Each `SKILL.md` stands alone as a field guide — techniques, frameworks, anti-patterns — usable by humans directly.

### Common entry points
| You are… | Start with |
|---|---|
| Designing a new RAG system | rag-architect + data-ingestion-pipeline + vector-db-ops |
| Designing a new agent | agent-designer + mcp-server-builder + guardrails-safety |
| Asked "is the new prompt better?" | llm-eval-designer + ab-experimentation |
| Shipping a model upgrade | model-deployment-strategy + llm-observability |
| AI costs too high | llm-cost-optimizer (+ llm-serving-ops + gpu-infra if self-hosted) |
| Responding to a regulator | ai-compliance + ai-audit-logging + model-governance |
| Post-incident | incident-governance + red-team-testing |
| New AI feature intake | model-governance → ai-compliance → responsible-ai review |
| Onboarding to Claude Code | context-engineering + spec-driven-development + subagent-designer |

Full quick-reference table in [INDEX.md](engineering_skills/INDEX.md).

---

## Skill Anatomy

Every skill follows this shape:

```markdown
---
name: "skill-name"
description: "Use when the user asks to …"
---

# Skill Title

## Overview
One-paragraph purpose.

## Core Competencies
### 1. Topic
- Bullet points of techniques, tools, tradeoffs

### 2. Topic
- …

## Anti-patterns
- Things to avoid and why
```

The `description` is the router — it must state *when* the skill applies (and, where useful, when it does *not* and which sibling to use instead).

---

## Contributing

To add a new skill:

1. Create `engineering_skills/<skill-name>/SKILL.md` with the structure above.
2. Write a sharp `description` — include trigger phrases, and anti-triggers when overlap exists with existing skills.
3. Add the skill to its lifecycle phase in [INDEX.md](engineering_skills/INDEX.md).
4. Link it from this README under the relevant phase.

To extend an existing skill:

- Add new sub-sections under Core Competencies.
- Keep anti-patterns current — they age faster than best practices.

---

## Design Principles

- **Descriptions as routing signal** — skills are triggered by `description`, so precision there beats verbosity in the body.
- **Anti-patterns matter** — teams repeat the same mistakes; naming them is half the fix.
- **Lifecycle-complete, not just build-complete** — building is table stakes; evaluating, deploying, observing, and governing are where products live or die.
- **Skills name tradeoffs, not prescriptions** — there is rarely one right answer in GenAI; skills enumerate options and when to pick which.

---

## License

[MIT License](LICENSE) — open source. Free to use, modify, and distribute.

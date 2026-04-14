# Engineering Skills Index

Skills organized by the production AI lifecycle: **Build → Test → Eval → Deploy → Observe → Govern**, plus **Meta** skills for effective Claude Code usage.

A skill may appear under multiple phases where relevant. The *primary* phase is listed first.

---

## 1. Building

Designing and implementing RAG, agents, prompts, tools, UIs, and supporting infra.

| Skill | Purpose |
|---|---|
| [rag-architect](rag-architect/SKILL.md) | RAG pipeline design, retrieval, embeddings, vector search |
| [agent-designer](agent-designer/SKILL.md) | Multi-agent architectures and communication patterns |
| [agent-workflow-designer](agent-workflow-designer/SKILL.md) | Agent workflow orchestration |
| [mcp-server-builder](mcp-server-builder/SKILL.md) | MCP servers for tool exposure |
| [senior-prompt-engineer](senior-prompt-engineer/SKILL.md) | Writing and improving prompts |
| [data-ingestion-pipeline](data-ingestion-pipeline/SKILL.md) | Document parsing, chunking, ETL for RAG |
| [vector-db-ops](vector-db-ops/SKILL.md) | Vector DB index tuning and ops (also Deploy) |
| [guardrails-safety](guardrails-safety/SKILL.md) | Input/output guardrails, injection defense |
| [fine-tuning-advisor](fine-tuning-advisor/SKILL.md) | SFT, LoRA, DPO, dataset curation |
| [chat-ui-builder](chat-ui-builder/SKILL.md) | Streaming chat UIs, citations, agent UX |
| [llm-cost-optimizer](llm-cost-optimizer/SKILL.md) | Token control, caching, model routing |
| [api-design-reviewer](api-design-reviewer/SKILL.md) | API design for AI services |
| [docker-development](docker-development/SKILL.md) | Containerization |
| [helm-chart-builder](helm-chart-builder/SKILL.md) | Helm charts for AI workloads |
| [code-tour](code-tour/SKILL.md) | Onboarding / architecture tours |

---

## 2. Testing

Catching bugs before production — unit, integration, e2e, load, adversarial.

| Skill | Purpose |
|---|---|
| [unit-test-designer](unit-test-designer/SKILL.md) | Unit tests for LLM glue code, mocks, snapshots |
| [api-test-suite-builder](api-test-suite-builder/SKILL.md) | API/integration test suites |
| [e2e-test-automation](e2e-test-automation/SKILL.md) | Playwright/Cypress for chat & agent UIs |
| [load-test-designer](load-test-designer/SKILL.md) | k6/Locust for LLM endpoints, streaming, capacity |
| [manual-qa-playbook](manual-qa-playbook/SKILL.md) | Exploratory QA, bug reports, release sign-off |
| [red-team-testing](red-team-testing/SKILL.md) | Adversarial, jailbreak, injection testing |
| [contract-test-designer](contract-test-designer/SKILL.md) | Tool/MCP/schema/provider contract tests |

---

## 3. Eval

Measuring whether the system actually works — offline and online.

| Skill | Purpose |
|---|---|
| [llm-eval-designer](llm-eval-designer/SKILL.md) | Eval harnesses, golden sets, LLM-as-judge |
| [prompt-governance](prompt-governance/SKILL.md) | Prompt registry, A/B, regression prevention |
| [human-eval-ops](human-eval-ops/SKILL.md) | Labeling workflows, annotators, rubrics, SMEs |
| [ab-experimentation](ab-experimentation/SKILL.md) | Online experiments, sample sizing, variance reduction |
| [benchmark-curator](benchmark-curator/SKILL.md) | Domain benchmarks, holdouts, contamination checks |

---

## 4. Deploying

Shipping prompts, models, and infra safely to production.

| Skill | Purpose |
|---|---|
| [ci-cd-pipeline-builder](ci-cd-pipeline-builder/SKILL.md) | CI/CD pipelines |
| [docker-development](docker-development/SKILL.md) | Container images (also Build) |
| [helm-chart-builder](helm-chart-builder/SKILL.md) | Helm charts (also Build) |
| [llm-serving-ops](llm-serving-ops/SKILL.md) | vLLM/TGI/SGLang, batching, KV-cache |
| [model-deployment-strategy](model-deployment-strategy/SKILL.md) | Canary, shadow, blue-green, flags, kill switches |
| [gpu-infra](gpu-infra/SKILL.md) | GPU selection, k8s GPU, cost modeling |
| [edge-ai-deployment](edge-ai-deployment/SKILL.md) | On-device, browser, mobile, hybrid routing |
| [vector-db-ops](vector-db-ops/SKILL.md) | Vector DB production ops (also Build) |

---

## 5. Observability

Seeing what the system is doing, and whether quality holds.

| Skill | Purpose |
|---|---|
| [observability-designer](observability-designer/SKILL.md) | General observability design |
| [llm-observability](llm-observability/SKILL.md) | Traces, token/cost/latency, session replay |
| [quality-monitoring](quality-monitoring/SKILL.md) | Online faithfulness, drift, hallucination alerts |
| [user-feedback-telemetry](user-feedback-telemetry/SKILL.md) | Thumbs, regenerate, edits, closing the loop |
| [llm-cost-optimizer](llm-cost-optimizer/SKILL.md) | Cost attribution & reduction (also Build) |

---

## 6. Auditability & Governance

Proving what the system did, why, and that it's compliant.

| Skill | Purpose |
|---|---|
| [ai-audit-logging](ai-audit-logging/SKILL.md) | Immutable logs, retention, tamper-evidence |
| [model-governance](model-governance/SKILL.md) | Inventory, model/data cards, approvals |
| [ai-compliance](ai-compliance/SKILL.md) | EU AI Act, NIST RMF, ISO 42001, sectoral |
| [responsible-ai](responsible-ai/SKILL.md) | Fairness, explainability, human oversight |
| [policy-enforcement](policy-enforcement/SKILL.md) | Policy-as-code, tenant isolation, agent limits |
| [incident-governance](incident-governance/SKILL.md) | AI incident runbooks, RCA, regulator disclosure |

---

## 7. Meta — Using Claude Code Effectively

Not about what you build — about *how* you work with Claude Code.

| Skill | Purpose |
|---|---|
| [context-engineering](context-engineering/SKILL.md) | CLAUDE.md hierarchy, memory, context hygiene |
| [subagent-designer](subagent-designer/SKILL.md) | When/how to author subagents, tools, models |
| [spec-driven-development](spec-driven-development/SKILL.md) | Specs, acceptance criteria, test-first prompting |

---

## Quick-Reference: "Which skill do I need?"

| If you are… | Start with |
|---|---|
| Designing a new RAG system | rag-architect + data-ingestion-pipeline + vector-db-ops |
| Designing a new agent | agent-designer + mcp-server-builder + guardrails-safety |
| Writing/improving a prompt | senior-prompt-engineer |
| Asked "is the new prompt better?" | llm-eval-designer + ab-experimentation |
| Shipping a model upgrade | model-deployment-strategy + llm-observability |
| AI costs too high | llm-cost-optimizer |
| AI costs too high + self-hosted | llm-cost-optimizer + llm-serving-ops + gpu-infra |
| Responding to a regulator | ai-compliance + ai-audit-logging + model-governance |
| Post-incident | incident-governance + red-team-testing (closing the loop) |
| New feature intake | model-governance (risk tier) → ai-compliance (DPIA) → responsible-ai review |

---

## Coverage Map by Lifecycle Phase

```
Build       ████████████████  ~15 skills
Test        ███████           7 skills
Eval        █████             5 skills
Deploy      ████████          8 skills (some shared)
Observe     █████             5 skills (some shared)
Govern      ██████            6 skills
```

Total unique skills: **32** (plus supporting: code-tour, api-design-reviewer, docker-development, helm-chart-builder, ci-cd-pipeline-builder, observability-designer).

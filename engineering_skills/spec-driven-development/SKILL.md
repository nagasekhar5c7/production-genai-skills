---
name: "spec-driven-development"
description: "Use when the user asks to improve output quality on non-trivial work with Claude Code — writing specs the agent can execute against, acceptance criteria, test-first prompting, and turning fuzzy requests into concrete plans."
---

# Spec-Driven Development

## Overview
Claude Code's output quality is bounded by the clarity of what you asked for. Specs replace "vibe coding" on non-trivial work: write the target first, then have the agent hit it.

## Core Competencies

### 1. When to Write a Spec
- Task touches >2 files or >50 lines
- Ambiguous requirements ("make search better")
- Risk of regression (shared code, public APIs)
- Multiple viable approaches exist
- Work will span multiple sessions

### 2. When Not to Bother
- One-line fix, obvious change
- Exploratory spike (the spec *is* the learning)
- Purely mechanical refactor

### 3. Spec Structure
- **Goal** — one sentence, user-visible
- **Non-goals** — explicit scope limits (prevents drift)
- **Constraints** — backward compat, perf budget, deps not to add
- **Acceptance criteria** — testable bullets
- **Approach** (optional) — preferred direction if you have one
- **Open questions** — flag unknowns before coding

### 4. Acceptance Criteria as Tests
- Each criterion → one or more tests
- Prefer: "when X, then Y" (Gherkin-flavored)
- Include negative cases ("rejects Z with 400")
- Ask Claude to write tests *first*, then implement

### 5. Test-First Workflow with Claude Code
1. Spec written with acceptance criteria
2. Ask agent to produce failing tests matching criteria
3. Review tests (tests are cheaper to fix than code)
4. Agent implements until tests pass
5. Agent runs full suite — no regressions
6. Review diff

### 6. Plan Mode Integration
- Use `/plan` (plan mode) for non-trivial work
- Plan references the spec's acceptance criteria
- Approve plan before implementation
- Plan becomes the task list

### 7. Managing Ambiguity
- Don't let agent "figure it out" on fuzzy requirements
- Agent asks clarifying questions → answer before coding
- If you can't answer, the spec isn't ready
- Small spec iterations > one-shot mega spec

### 8. Spec Living Location
- `docs/specs/YYYY-MM-feature.md` (checked in, reviewable)
- Linked from PR description
- Stays after merge for historical reasoning
- Updated if scope changes during implementation

### 9. Pairing with CLAUDE.md
- CLAUDE.md = evergreen project truth
- Spec = single-feature truth
- Agent reads both; spec takes precedence for the task

### 10. Patterns That Work
- **Interface first** — define types/signatures in spec, agent fills bodies
- **Examples-driven** — include input/output examples
- **Counter-example-driven** — "the old code did X wrong — don't do X"
- **Constraints table** — perf, memory, deps, security in a compact table
- **Rollout note** — how this ships (flag? migration? breaking?)

### 11. Spec Review Checklist
- Any criterion not testable? Rewrite.
- Any "etc." or "and so on"? Enumerate.
- Any constraint missing a rationale? Add why.
- Would a new engineer ship the right thing from this alone? If not, iterate.

### 12. Measurement
- PRs with specs: fewer review rounds, fewer surprises
- Track: spec exists / spec followed / spec accurate post-hoc
- If specs are always rewritten during implementation, spec process is too heavy or too early

## Anti-patterns
- Spec written after code ("reverse spec") — wastes the mechanism
- 10-page spec for a 1-hour task
- Vague criteria ("should be fast") — specify p95 target
- No non-goals — scope creeps silently
- Letting the agent write the spec *and* the code with no human gate between them

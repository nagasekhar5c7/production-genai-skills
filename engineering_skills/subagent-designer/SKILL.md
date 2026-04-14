---
name: "subagent-designer"
description: "Use when the user asks to design custom subagents for Claude Code — when to create one, tool allowlists, model selection (haiku/sonnet/opus), delegation patterns, prompt authoring, and composition with skills."
---

# Subagent Designer

## Overview
Subagents are Claude Code's primary mechanism for specialization and context isolation. Good subagent design turns a chaotic workflow into a reliable pipeline.

## Core Competencies

### 1. When to Create a Subagent
- **Repeatable task** done across sessions (worth the upfront cost)
- **Needs isolated context** (research, audits) — keeps main thread lean
- **Specialized persona** (code reviewer, security auditor) — different tone/rigor
- **Restricted tools** (e.g., a read-only explorer)
- **Parallelizable work** (fan out, gather, synthesize)

### 2. When NOT to Create One
- One-off task — just prompt inline
- Needs full conversation history — starts cold, loses context
- Trivial delegation — overhead exceeds benefit
- You haven't done it manually once — you'll mis-specify

### 3. Anatomy of a Subagent Definition
- **name** — kebab-case, descriptive
- **description** — precise trigger conditions; this is what the router matches against
- **tools** — minimum necessary (Read+Grep+Glob for explore; add Edit/Write only if mutating)
- **model** — haiku for cheap/fast, sonnet default, opus for hard reasoning
- **system prompt** — persona, constraints, output format, escalation rules

### 4. Description Field Craft
- Lead with WHEN to use, not WHAT it is
- Include trigger phrases users say
- List anti-triggers ("NOT for X; use Y")
- Specific > generic (generic descriptions match too often or not at all)

### 5. Tool Allowlisting
- Default deny — only add tools needed
- Read-only agents: Read, Grep, Glob, WebFetch
- Research agents: + WebSearch
- Builder agents: + Edit, Write, Bash (scoped)
- Never give a review agent Write unless you want it "fixing" things

### 6. Model Selection
- **Haiku** — classification, extraction, simple transforms, high-volume
- **Sonnet** — default, good reasoning and tool use
- **Opus** — hardest reasoning, architecture, deep debugging
- Cost scales ~5× per tier — don't opus everything

### 7. Prompt Patterns
- Start with role and scope (1 sentence)
- Explicit output format (bullets, JSON, section headers)
- Length cap ("report under 200 words")
- Escalation rule ("if blocked after 3 attempts, stop and report")
- No access to parent conversation — prompt must be self-contained

### 8. Foreground vs Background
- **Foreground** — results feed next step; block and wait
- **Background** — independent work runs while main thread continues
- Parallelism: multiple agents in one message for independent tasks

### 9. Composition with Skills
- Skills = *instructions* invoked in-context
- Subagents = *separate contexts* with their own skills
- Subagent description should hint at which skills it uses
- Skills can call subagents via delegation prompts

### 10. Common Subagent Patterns
- **Explorer** — codebase Q&A, read-only, fast model
- **Planner** — produces step-by-step plans, no edits
- **Reviewer** — independent second opinion, read-only
- **Auditor** — security / perf / a11y audits with fixed rubric
- **Executor** — does the actual work after plan is approved
- **Scout** — parallel fan-out for independent lookups

### 11. Debugging Subagents
- Test description: does it trigger when you want and not otherwise?
- Too-generic description → over-triggers → noise
- Too-specific description → under-triggers → unused
- If outputs are shallow, prompt is terse — brief the agent like a new hire

## Anti-patterns
- One mega-agent that does everything (use skills instead)
- Subagent with Write access for tasks that should be read-only
- Identical agents differing only by name
- Opus for trivial tasks (cost)
- Description that just restates the name
- Prompts that assume conversation context — agents start cold

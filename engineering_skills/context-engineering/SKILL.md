---
name: "context-engineering"
description: "Use when the user asks to improve Claude Code effectiveness via context — authoring CLAUDE.md files, structuring memory, managing context hygiene, preventing context rot, or designing hierarchical project/repo/user context."
---

# Context Engineering

## Overview
The single highest-leverage Claude Code skill. The quality of output is dominated by the quality of context the agent is operating with. Design context deliberately.

## Core Competencies

### 1. CLAUDE.md Hierarchy
- **~/.claude/CLAUDE.md** — personal preferences (style, tone, default behaviors)
- **Repo-root CLAUDE.md** — project conventions, architecture, must-knows
- **Subdirectory CLAUDE.md** — local rules (e.g. `frontend/CLAUDE.md` for UI conventions)
- Loaded top-down; specific overrides general

### 2. What Belongs in CLAUDE.md
- Architecture at a glance (services, data flow)
- Build / test / lint commands (exact invocations)
- Coding conventions not obvious from lint config
- Gotchas and "here be dragons"
- Links to deeper docs (not full docs inline)
- Testing philosophy (unit vs integration balance)
- Deployment / env caveats

### 3. What Does NOT Belong
- Full API reference (too long; link instead)
- Rapidly-changing info (in-progress work, current sprint)
- Duplicate of README (link to it)
- Secrets, credentials
- Anything git can tell you faster (recent commits, blame)

### 4. Structure & Length
- Front-load: most-used info in first 30 lines
- Scannable headings, not prose essays
- Under ~200 lines for repo root (longer loses attention)
- Use concrete examples over abstract rules
- Commands as code fences, not prose

### 5. Memory System
- Persistent facts survive across sessions via memory/
- User profile, feedback, project state, references
- Read before assuming; update when wrong
- Distinct from CLAUDE.md: CLAUDE.md = repo truth, memory = learned over time

### 6. Context Hygiene Within a Session
- `/clear` between unrelated tasks (fresh cache, fewer distractions)
- `/compact` when context is long but work continues
- Spawn subagents for high-token exploration (keeps main context clean)
- Avoid pasting huge files — reference by path and let agent Read selectively

### 7. Anti-Rot Practices
- CLAUDE.md reviewed quarterly
- Stale commands / paths removed when refactored
- "Last-verified" dates on volatile sections
- Prune aggressively: a lying CLAUDE.md is worse than none

### 8. Team vs Personal Context
- Repo CLAUDE.md checked in — team convention
- ~/.claude/CLAUDE.md per-user — private preferences
- Team prompt/command library for shared workflows

### 9. Patterns That Work
- **Task recipes**: "When asked to X, first Y, then Z"
- **Absolute don'ts**: "NEVER commit to main", "NEVER bypass hooks"
- **Prefer blocks**: "Prefer X over Y because Z" — reason helps judge edge cases
- **Commands block**: exact copy-pasteable build/test/lint
- **Glossary**: project-specific jargon decoded

### 10. Measurement
- Does a new contributor (or a fresh Claude session) produce correct work from just CLAUDE.md?
- If you find yourself re-explaining the same thing → add to CLAUDE.md
- If CLAUDE.md gives advice the agent ignores → rule is wrong, too vague, or contradicted elsewhere

## Anti-patterns
- 800-line CLAUDE.md that gets ignored past line 200
- Aspirational rules the team doesn't follow (agent will copy reality, not aspiration)
- Duplicating README/docs content instead of linking
- No CLAUDE.md at all — agent reinvents conventions each session
- Personal preferences in repo CLAUDE.md (belongs in ~/.claude/)

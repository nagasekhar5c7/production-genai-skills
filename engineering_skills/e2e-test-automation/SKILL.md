---
name: "e2e-test-automation"
description: "Use when the user asks to automate end-to-end tests for AI/chat UIs — Playwright, Cypress, Selenium — including streaming assertions, agent trajectories, tool-call UI, and flaky-test mitigation for non-deterministic outputs."
---

# E2E Test Automation

## Overview
Browser-driven tests for chat, RAG, and agent UIs. Handle streaming, non-determinism, and long-running flows without flakiness.

## Core Competencies

### 1. Tooling
- **Playwright** (preferred: multi-browser, auto-wait, trace viewer)
- Cypress, Selenium, WebdriverIO
- Playwright MCP / browser-use for AI-driven exploratory tests
- Mobile: Appium, Detox, Maestro

### 2. Streaming-Aware Assertions
- Wait for stream-complete marker, not first token
- Assert on final rendered DOM, not intermediate frames
- Test abort/cancel mid-stream
- Snapshot after stream settles

### 3. Non-Determinism Mitigation
- Mock LLM at network layer (route.fulfill, MSW) for deterministic flows
- Separate "golden path with mock" from "smoke with real model"
- Assert on structure (citations present, tool-card rendered), not exact text
- Semantic assertions via LLM-as-judge for text

### 4. Agent Trajectory Tests
- Step through multi-turn plans
- Assert tool-call sequence, not just final answer
- Human-in-the-loop approval flows
- Regression on plan length / step count

### 5. RAG UX Tests
- Citation links resolve to source
- "No results" / low-confidence states
- File upload → ingest → answerable roundtrip

### 6. Flakiness & Reliability
- Deterministic test data seeding
- Retry policy: one retry max, then investigate
- Trace + video on failure
- Quarantine before delete

### 7. CI Integration
- Sharding across runners
- Visual regression (Percy, Chromatic, Playwright screenshots)
- Block deploy on P0 suite; nightly for full suite

## Anti-patterns
- `sleep(3000)` to wait for streams
- Asserting exact model text
- Running full real-LLM suite on every PR (cost + flake)
- No mock layer — every failure blamed on "the model"

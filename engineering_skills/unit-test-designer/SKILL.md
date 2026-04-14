---
name: "unit-test-designer"
description: "Use when the user asks to write unit tests for LLM/RAG/agent code — mocking providers, deterministic fixtures, snapshot tests for prompts, testing tool wrappers, or pure-logic coverage around non-deterministic calls."
---

# Unit Test Designer

## Overview
Unit-testing strategy for code that *calls* LLMs. The LLM itself is not the unit — the glue code around it is. Keep tests fast, deterministic, and offline.

## Core Competencies

### 1. What to Unit-Test
- Prompt construction (templating, variable injection, escaping)
- Tool/function schemas and argument validation
- Retrieval filters, reranking logic, chunk assembly
- Output parsers, JSON repair, schema validation
- Guardrail classifiers (with fixed inputs)
- Retry/backoff, timeout, cancellation
- Cost and token accounting

### 2. Mocking LLM Providers
- Record/replay with VCR, pytest-recording, nock
- Fake clients returning canned responses
- Stream simulation (chunk-by-chunk generators)
- Tool-call sequence fixtures for agent loops
- Deterministic embedding stubs

### 3. Snapshot Testing for Prompts
- Golden-file snapshots of rendered prompts
- Review-on-change workflow (not auto-update in CI)
- Redact volatile fields (timestamps, ids)

### 4. Property-Based Testing
- Hypothesis / fast-check for parser robustness
- Invariants: idempotent chunking, token-count monotonicity

### 5. Frameworks
- pytest, unittest, jest, vitest, go test
- pytest-asyncio for streaming
- respx / nock / msw for HTTP mocks
- freezegun for time

### 6. Coverage Strategy
- 80%+ on glue code; 0% expectation on model behavior
- Separate "model eval" suite (see llm-eval-designer)
- Mutation testing for parser/guardrail code

## Anti-patterns
- Calling real LLMs in unit tests (slow, flaky, expensive)
- Asserting on model output text instead of structure
- One giant integration test pretending to be unit tests
- No snapshot review gate — silent prompt drift

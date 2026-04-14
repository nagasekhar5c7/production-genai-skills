---
name: "contract-test-designer"
description: "Use when the user asks to contract-test AI integrations — tool/MCP schemas, structured-output contracts, cross-version model compatibility, provider API drift, or consumer-driven contracts for agent tools."
---

# Contract Test Designer

## Overview
Lock down the interfaces between LLMs, tools, clients, and providers. Catch breaking changes before prod.

## Core Competencies

### 1. Contract Surfaces in AI Systems
- Tool/function JSON schemas (name, args, required, types)
- MCP server capability declarations
- Structured-output schemas (response_format, JSON schema)
- Provider API surfaces (OpenAI, Anthropic, Bedrock, Vertex)
- Internal microservice APIs used by agents

### 2. Schema Validation & Compatibility
- JSON Schema / Pydantic / Zod as source of truth
- Backward-compat rules: additive fields ok, renames break
- Enum expansion vs contraction
- Required field additions = breaking
- Versioning (v1/v2 endpoints, schema $id)

### 3. Consumer-Driven Contracts
- Pact for HTTP interactions
- Client records expected request/response, provider verifies
- CI gate on provider side before deploy

### 4. LLM-Specific Contract Tests
- Tool-call argument validation against schema
- Structured output parses under multiple model versions
- Model upgrade compatibility matrix (Claude 4.5 → 4.6 etc.)
- Graceful degradation when new model changes output shape

### 5. MCP Contracts
- Capability negotiation tests
- Resource / tool list stability
- Schema conformance of tool results
- Error envelope consistency

### 6. Provider Drift Detection
- Nightly conformance runs against real providers
- Alert on undocumented response changes
- Snapshot headers, rate-limit fields, error codes

### 7. Tooling
- Pact, Spring Cloud Contract, Postman contract tests
- Schemathesis (property-based API testing)
- JSON Schema test suite
- openapi-diff for breaking-change detection

## Anti-patterns
- No schema — tool args validated by vibes
- Pinning one model version forever to avoid drift
- Breaking schema in-place instead of versioning
- No contract tests between agent and its own tools

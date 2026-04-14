---
name: "load-test-designer"
description: "Use when the user asks to load-test LLM endpoints — k6, Locust, Artillery, Vegeta — covering concurrency, token rates, streaming backpressure, provider rate limits, and capacity planning for RAG/agent systems."
---

# Load Test Designer

## Overview
Stress-test AI systems. LLM load has unique shape: long-lived streams, token-based limits, expensive failures.

## Core Competencies

### 1. Tooling
- **k6** (scripting, cloud, great for HTTP/SSE)
- Locust (Python, flexible), Artillery (Node, SSE-friendly)
- Vegeta (rate-precise), wrk/wrk2 (raw throughput)
- Specialized: llmperf, genai-perf (NVIDIA), vLLM benchmark_serving

### 2. Key Metrics
- **TTFT** (time to first token)
- **TPOT / ITL** (inter-token latency)
- **End-to-end latency** per request class
- **Tokens/sec** per user and aggregate
- **Concurrency ceiling** before TTFT degrades
- Error rate by type (429, 5xx, timeout, stream-break)

### 3. Workload Modeling
- Prompt-length distribution from prod logs
- Output-length distribution (short QA vs long essays)
- Session concurrency (agent loops stay open longer)
- Tool-call fan-out
- Mixed workload: chat + RAG + batch

### 4. Streaming Load
- Long-lived SSE/WebSocket connections
- Partial-read clients
- Backpressure and slow consumers
- Abort/cancel distribution

### 5. Provider Rate-Limit Testing
- RPM, TPM, concurrent streams
- Retry-after handling
- Fallback to secondary provider under throttle
- Burst vs steady-state

### 6. Capacity Planning
- $ per 1k requests under target latency
- GPU utilization targets (70–85%)
- KV-cache memory pressure
- Autoscale trigger thresholds

### 7. CI & Environments
- Staging with representative GPU
- Nightly regression on fixed scenarios
- Pre-launch soak tests (hours, not minutes)

## Anti-patterns
- Measuring only mean latency (ignores p95/p99)
- Testing against production provider tier with canary traffic
- Fixed prompts — unrealistic cache-hit behavior
- Not testing cancel — zombie streams leak GPU

---
name: "llm-serving-ops"
description: "Use when the user asks to deploy and operate LLM inference — vLLM, TGI, SGLang, TensorRT-LLM, Triton — batching, KV-cache, speculative decoding, GPU autoscaling, or self-hosted vs managed tradeoffs."
---

# LLM Serving Ops

## Overview
Run LLMs efficiently in production. Squeeze throughput out of GPUs without blowing latency SLOs.

## Core Competencies

### 1. Serving Engines
- **vLLM** — PagedAttention, continuous batching, most popular OSS
- **TGI** (HuggingFace) — solid production default
- **SGLang** — fast, good for structured output / constrained decoding
- **TensorRT-LLM** — NVIDIA-optimized, highest throughput on NV GPUs
- **LMDeploy, MLC-LLM, llama.cpp** — specialized cases
- **Triton Inference Server** — multi-framework orchestrator

### 2. Batching
- Continuous / in-flight batching (essential)
- Prefill vs decode phase separation (chunked prefill)
- Max-batch-size vs max-batch-tokens tradeoff
- Priority queues for latency-sensitive requests

### 3. KV Cache Management
- PagedAttention (vLLM) for memory efficiency
- Prefix caching for shared system prompts
- KV offload to CPU/disk for long context
- Cache eviction policies

### 4. Throughput Tricks
- Speculative decoding (draft + target model)
- Medusa / EAGLE heads
- Quantization: AWQ, GPTQ, FP8, INT4 (measure quality loss)
- Tensor / pipeline parallelism for large models
- Multi-LoRA serving (one base, many adapters)

### 5. Latency Optimization
- Pin hot models in GPU memory
- Warm pool of replicas (avoid cold starts)
- Streaming first-token priority
- Co-locate with retrieval / guardrails to cut network hops

### 6. Autoscaling
- Scale on TTFT p95 or queue depth, not CPU
- GPU-aware HPA (KEDA, Karpenter)
- Min-replicas > 0 for latency-sensitive tiers
- Scale-down delay to amortize cold starts

### 7. Managed vs Self-Host
- Managed: Anthropic, OpenAI, Bedrock, Vertex, Together, Fireworks, Anyscale
- Self-host when: custom fine-tune, data residency, cost at >$50k/mo, latency floor
- Hybrid: managed for frontier, self-host for fine-tuned small models

### 8. Cost & Capacity
- $/1M tokens in vs out
- GPU hour amortization vs utilization
- Spot/preemptible for batch workloads
- Reserved capacity for predictable base load

### 9. Operational Concerns
- Health checks (not just /ping — generate 1 token)
- Drain on shutdown (don't kill mid-stream)
- Model version rollout (canary, shadow)
- Tokenizer parity across versions

## Anti-patterns
- CPU-based HPA for GPU workloads
- One giant model for every request (route by complexity)
- Quantizing without eval — silent quality drop
- No prefix cache — paying for shared system prompt every time

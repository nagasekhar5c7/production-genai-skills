---
name: "edge-ai-deployment"
description: "Use when the user asks to deploy AI on-device or at the edge — ONNX, GGUF, Core ML, TensorRT, browser (WebGPU, ONNX Runtime Web, transformers.js), mobile (MLC, MediaPipe), or hybrid cloud-edge routing."
---

# Edge AI Deployment

## Overview
Run models on user devices or near them. Lower latency, better privacy, offline capability — at the cost of model size and engineering complexity.

## Core Competencies

### 1. Why Edge
- Privacy (data never leaves device)
- Offline use
- Sub-100ms latency
- Zero marginal inference cost
- Regulatory (on-prem requirements)

### 2. Formats & Runtimes
- **GGUF** (llama.cpp) — quantized LLMs on CPU/GPU/Metal
- **ONNX** + ONNX Runtime — cross-platform, mobile, web
- **Core ML** — Apple devices, Neural Engine
- **TensorRT / TRT-LLM** — NVIDIA (edge + datacenter)
- **TFLite / LiteRT** — Android, microcontrollers
- **MLX** — Apple Silicon optimized
- **MLC-LLM** — universal, WebGPU-capable
- **MediaPipe** — mobile multi-modal pipelines

### 3. Browser / Web
- transformers.js (Hugging Face)
- WebLLM (MLC)
- ONNX Runtime Web (WASM + WebGPU)
- Model sharding and progressive load
- IndexedDB caching

### 4. Mobile
- iOS: Core ML, MLX
- Android: LiteRT, MediaPipe, ExecuTorch
- React Native / Flutter wrappers
- Battery and thermal budgets

### 5. Model Compression
- Quantization: Q4, Q5, Q8, INT4 AWQ/GPTQ
- Pruning (structured/unstructured)
- Distillation to smaller models (Gemma, Phi, Qwen, Llama 3.2 1B/3B)
- SLM selection (sub-3B for phones)

### 6. Hybrid Cloud-Edge
- Routing: edge for simple/sensitive, cloud for hard
- Confidence-based escalation
- Partial computation on-device, send only embeddings/features
- Sync and fallback when offline

### 7. Distribution
- Model bundled in app vs downloaded post-install
- App-store size limits (cellular, iOS 200MB)
- Versioning and OTA model updates
- Signed model weights (integrity)

### 8. Eval on Edge
- Per-device benchmarking (older phones)
- Battery drain measurement
- Quality vs cloud-parity delta
- Memory pressure on low-RAM devices

## Anti-patterns
- Shipping 7B model on phones without testing thermals
- No fallback when device can't run model (old hardware)
- Ignoring quantization quality loss
- Same prompt for edge and cloud — edge SLM needs different prompting

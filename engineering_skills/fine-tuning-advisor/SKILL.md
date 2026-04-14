---
name: "fine-tuning-advisor"
description: "Use when the user asks whether to fine-tune, how to fine-tune, or how to curate training data — SFT, LoRA/QLoRA, DPO/RLHF, dataset preparation, or choosing between prompting, RAG, and fine-tuning."
---

# Fine-Tuning Advisor

## Overview
Decide when fine-tuning beats prompting or RAG, and how to do it cost-effectively. Covers SFT, preference tuning, and modern adapter methods.

## Core Competencies

### 1. Decision Framework: Prompt vs RAG vs Fine-tune
- **Prompt first**: cheap, fast iteration, no infra
- **RAG**: when the need is fresh / private / large knowledge
- **Fine-tune**: when you need style, format, latency, or narrow skill — and you have labeled data
- Combine: fine-tune for format + RAG for knowledge is common

### 2. Technique Selection
- **Full SFT**: best quality, highest cost, needs GPUs
- **LoRA / QLoRA**: 10–100× cheaper, near-parity for most tasks
- **DPO / ORPO / KTO**: preference alignment without reward model
- **RLHF / PPO**: strongest alignment, heaviest infra
- **Instruction tuning vs continued pretraining**: different data shapes

### 3. Dataset Preparation
- Size: 50–500 for style, 1k–10k for skills, 100k+ for knowledge
- Quality > quantity (deduplicate, filter, score)
- Format: chat templates per base model
- Splits: train/val/test with no leakage
- Synthetic data generation (distillation, self-instruct) with verification
- Bias and coverage auditing

### 4. Training Infra
- Frameworks: Axolotl, Unsloth, TRL, LLaMA-Factory, torchtune
- Compute: single-GPU QLoRA up to multi-node FSDP
- Managed: OpenAI FT API, Anthropic (limited), Together, Fireworks, Modal
- Hyperparameters: LR, epochs (1–3 typical), batch size, LoRA rank
- Checkpointing and eval-during-training

### 5. Evaluation
- Held-out task eval (don't just watch loss)
- Regression check vs base model on general benchmarks
- Human preference vs baseline
- Production A/B before full rollout

### 6. Serving
- Merged weights vs adapter serving (multi-LoRA)
- vLLM, TGI, SGLang, TensorRT-LLM
- Quantization post-training (AWQ, GPTQ, GGUF)
- Cost model: throughput, GPU hours, $/1k tokens

### 7. Pitfalls
- Catastrophic forgetting of general ability
- Overfitting tiny datasets
- Format drift (training data doesn't match inference template)
- Chasing loss instead of task metric
- Fine-tuning when a better prompt would have worked

---
name: "gpu-infra"
description: "Use when the user asks about GPU infrastructure for AI workloads — GPU selection (H100, A100, L4, etc.), spot vs reserved, multi-cloud GPU, Kubernetes GPU scheduling, or cost modeling for training/inference."
---

# GPU Infra

## Overview
Procure and operate GPU capacity for AI training and inference. Balance cost, availability, and performance.

## Core Competencies

### 1. GPU Selection
- **Training**: H100, H200, B200 (HBM bandwidth dominates)
- **Large inference**: H100, MI300X
- **Small/medium inference**: L40S, L4, A10G
- **Edge / embedded**: Jetson, Radeon
- VRAM per GPU drives model size ceiling
- NVLink / NVSwitch for multi-GPU (tensor parallel)

### 2. Cloud GPU Options
- **Hyperscalers**: AWS (p5, g6), GCP (a3, g2), Azure (ND H100)
- **GPU clouds**: CoreWeave, Lambda, Crusoe, RunPod, Together, Modal, Replicate
- **Serverless GPU**: Modal, Banana, Beam, Replicate
- Availability is the hidden constraint — book ahead for H100+

### 3. Cost Modeling
- On-demand vs 1yr / 3yr reserved (60–70% savings)
- Spot / preemptible (70–90% savings, interruption risk)
- Savings plans / committed use discounts
- $/GPU-hour table per region
- GPU hours per training run / per 1M tokens inference

### 4. Kubernetes GPU
- NVIDIA device plugin, MIG partitioning
- Node pools per GPU type with taints/tolerations
- Karpenter / Cluster Autoscaler with GPU awareness
- KEDA for queue-driven scaling
- Time-slicing for dev workloads

### 5. Networking & Storage
- RDMA / InfiniBand for multi-node training
- High-throughput storage for checkpoints (FSx, GCS Parallelstore, Weka)
- Model weight distribution (S3 → local NVMe cache)
- Checkpoint save/restore time budgets

### 6. Multi-Cloud / Failover
- Capacity arbitrage across providers
- Weight replication strategy
- Traffic routing during regional GPU outages
- Data-residency constraints

### 7. Observability
- DCGM metrics (utilization, SM occupancy, HBM usage, temp)
- Per-request GPU-seconds attribution
- Thermal throttling and ECC error tracking

### 8. Sustainability
- Carbon-aware scheduling
- PUE / region selection for lower emissions
- Shutdown of idle dev boxes

## Anti-patterns
- Paying on-demand for baseline capacity
- Chasing lowest $/hr without checking availability SLA
- No MIG — one tiny workload hogs a whole GPU
- Checkpoints on slow storage — wasted training hours

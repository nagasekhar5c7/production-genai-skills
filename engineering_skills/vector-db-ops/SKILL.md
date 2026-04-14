---
name: "vector-db-ops"
description: "Use when the user asks to operate a vector database in production — index tuning (HNSW, IVF, quantization), reindexing, hybrid search ops, sharding, multi-tenancy, backup/restore, or migrations between vector DBs."
---

# Vector DB Ops

## Overview
The operational counterpart to rag-architect. Owns day-2 concerns: performance tuning, scale, reliability, and cost of the vector layer.

## Core Competencies

### 1. Index Types & Tuning
- **HNSW**: M, efConstruction, ef — memory vs recall vs latency
- **IVF / IVF-PQ**: nlist, nprobe — good for large cold corpora
- **DiskANN / SPANN**: disk-based for very large indexes
- **Flat**: exact search, small corpora only
- Recall/latency curves and how to measure them

### 2. Quantization & Compression
- Scalar quantization (int8)
- Product quantization (PQ)
- Binary quantization + rerank
- Matryoshka embeddings (truncate dims)
- Tradeoffs: memory ↓, recall ↓ (usually small)

### 3. Hybrid & Filtered Search
- Dense + BM25 with RRF or weighted fusion
- Pre-filter vs post-filter vs single-stage filtered
- Metadata index design (cardinality matters)
- Tenant / ACL filters — correctness > speed

### 4. Scale & Topology
- Sharding strategies (by tenant, by time, by vector hash)
- Replication for read QPS and HA
- Hot/warm/cold tiers
- Multi-region read replicas
- Capacity planning: vectors × dim × bytes × replicas

### 5. Platform-Specific Ops
- **Pinecone**: pods vs serverless, namespaces, collections (backup)
- **Weaviate**: classes, shards, replicas, backup modules
- **Qdrant**: collections, shards, snapshots, RBAC
- **Milvus**: segments, compaction, Knowhere params
- **pgvector**: HNSW vs ivfflat, VACUUM, partitioning, maintenance_work_mem
- **Elasticsearch/OpenSearch**: kNN plugin, dense_vector mapping
- **Vespa**: tensor queries, ranking profiles

### 6. Reindexing & Migrations
- Zero-downtime reindex (dual-write, shadow read, cutover)
- Embedding model swaps (version both)
- Dimension changes and collection rebuilds
- Cross-DB migrations (export → transform → import)

### 7. Observability
- p50/p95/p99 query latency
- Recall@k measured against flat baseline
- Index build time and memory
- Filter selectivity and fallthrough
- Cost per million queries and per million vectors stored

### 8. Reliability
- Backup, snapshot, PITR
- Disaster recovery drills
- Write-ahead behavior on crash
- Consistency guarantees (eventual vs strong on upsert)

## Anti-patterns
- Tuning ef/nprobe once, never re-measuring at scale
- Storing embeddings without version tags
- Single-tenant index shared across tenants without filters
- No recall measurement — flying blind on quality

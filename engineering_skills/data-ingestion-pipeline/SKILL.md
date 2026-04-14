---
name: "data-ingestion-pipeline"
description: "Use when the user asks to build data ingestion for RAG or LLM systems — document parsing (PDF, HTML, Office, images), OCR, chunking ETL, incremental sync, metadata extraction, or multi-modal ingestion."
---

# Data Ingestion Pipeline

## Overview
Turn messy real-world documents into clean, chunked, embedded, searchable corpora. Complements rag-architect (which focuses on retrieval design) by owning the ETL upstream.

## Core Competencies

### 1. Source Connectors
- File stores: S3, GCS, Azure Blob, local
- SaaS: Google Drive, Notion, Confluence, SharePoint, Slack, Jira, Zendesk
- Databases: Postgres CDC, Mongo change streams
- Web: crawlers, sitemap-driven, authenticated scrape
- Frameworks: Unstructured, LlamaHub, Airbyte, Fivetran, LangChain loaders

### 2. Parsing by Format
- **PDF**: PyMuPDF, pdfplumber, Unstructured, Marker, LlamaParse, Azure Document Intelligence
- **Office**: docx, pptx, xlsx via python-docx, openpyxl, Unstructured
- **HTML**: readability, trafilatura, BeautifulSoup
- **Markdown / code**: tree-sitter for code, markdown-it for MD
- **Images / scans**: Tesseract, PaddleOCR, TrOCR, multimodal LLMs
- **Tables**: Camelot, Tabula, table-transformer, GPT-4V/Claude vision
- **Audio / video**: Whisper, AssemblyAI; speaker diarization

### 3. Layout & Structure
- Heading hierarchy extraction
- Reading-order reconstruction (multi-column PDFs)
- Table-as-markdown serialization
- Figure caption linking
- Code-block preservation

### 4. Chunking Strategies
- Fixed-size + overlap (baseline)
- Structure-aware (heading-based, semantic)
- Propositional / sentence-level
- Parent-child (small chunk embed, large chunk context)
- Code-aware (AST / tree-sitter boundaries)

### 5. Metadata & Enrichment
- Source, author, timestamp, path, permissions (ACL)
- Auto-generated: titles, summaries, keywords, entities
- Hierarchical breadcrumbs (doc > section > subsection)
- Language detection and translation
- Embeddings on metadata for filtering

### 6. Incremental & Sync
- Content hashing (skip unchanged)
- Delete detection and tombstones
- Idempotent upserts into vector DB
- Backfill vs streaming modes
- Schema evolution

### 7. Orchestration
- Airflow, Prefect, Dagster, Temporal
- Event-driven (S3 → Lambda → queue)
- Retry, DLQ, poison-message handling
- Cost tracking per source / per step

### 8. Quality & Observability
- Parse-failure rate per format
- Chunk size and count distributions
- Dedup rate
- Data quality sampling (manual review queues)
- PII scanning at ingest

## Anti-patterns
- One chunking strategy for all formats
- Losing metadata during chunking
- Full reindex on every run
- Ignoring ACLs — building an RAG that leaks across tenants

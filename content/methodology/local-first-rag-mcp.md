---
title: "Local-First Hybrid RAG & MCP Server: Zero-Bloat Retrieval"
kicker: "Architecture Note // Deterministic Knowledge Pipelines"
description: "Self-hostable hybrid search, annotation, analytics, and RAG service combining Qdrant, FastEmbed, embedded DuckDB, Parquet snapshots, and MCP."
stack: "FastAPI, Qdrant, FastEmbed, DuckDB, Parquet, GCS, Gemini, MCP, Cloud Run"
diagram_image: "/images/rag-vertical-stack.svg"
diagram_alt: "Local-First Hybrid RAG and MCP Server architecture combining Parquet snapshots, embedded DuckDB, FastEmbed, Qdrant Cloud, and Cloud Run"
---

Production knowledge retrieval often collapses under unnecessary infrastructure: separate relational databases, fragile sync jobs, and vendor-locked vector pipelines that cannot be audited or reproduced locally. **Local-First Hybrid RAG & MCP Server** replaces that cloud bloat with a single operational vector store, immutable Parquet snapshots, embedded analytical SQL, and a standard Model Context Protocol interface.

## Use Cases

Builders, researchers, and engineering teams use this reference architecture to turn personal or team archives (initially built for LinkedIn saved posts exported via Chrome extension) into an auditable, agent-accessible knowledge base:

- **Hybrid Semantic & Lexical Search:** Combine multilingual dense embeddings with BM25 sparse keyword matching so exact technical terms and conceptual queries both rank accurately.
- **In-Place Knowledge Curation:** Tag, star, annotate, and organize retrieved items into collections without triggering costly re-embedding pipelines.
- **Agentic Tool Access:** Expose search, cited Q&A synthesis, facet discovery, and library analytics directly to Claude Code, Cursor, or Antigravity CLI via MCP.

## Architecture: Single Store, Parquet Snapshots & Embedded DuckDB

The FastAPI service runs on Cloud Run (scaling to zero when idle) with zero separate relational database servers:

1. **Hybrid Qdrant Retrieval & In-Place Annotations:** A single `linkedin_posts` collection stores 384-dimension dense vectors (`paraphrase-multilingual-MiniLM-L12-v2`) and `Qdrant/bm25` sparse vectors fused via Reciprocal Rank Fusion (`Fusion.RRF`) across 14 indexed payload fields. User annotations mutate in-place via `set_payload` and append CAS-guarded JSONL events to Google Cloud Storage.
2. **Idempotent ETL & Parquet Compaction:** Ingestion deduplicates records via `content_sha256`, archives raw exports and manifests to GCS, enriches new posts with Gemini, and compacts payloads into ZSTD-compressed `snapshots/posts.parquet` files.
3. **Embedded DuckDB Analytics:** Read-only analytics endpoints and MCP tools query `snapshots/posts.parquet` directly in-process via `duckdb.connect(":memory:")`, executing bounded rollups without exposing raw SQL.
4. **Dual-Transport MCP Server:** Exposes six tools (`search_saved_posts`, `get_saved_post`, `ask_saved_posts`, `annotate_post`, `list_facets`, `get_library_analytics`) over Bearer-authenticated Streamable HTTP (`/mcp`) and local `stdio`.

## Explore the Reference Implementation

Inspect the full source and deployment guide on [GitHub](https://github.com/danizysman/linkedin-rag-posts) or [get in touch](/#contact) to design a deterministic, low-overhead RAG and MCP pipeline for your team.

# Anime RAG — Retrieval & Analytics Architecture

An architecture scaffold for a retrieval-augmented anime question-answering system. The design separates upstream data engineering from downstream document construction, retrieval, response generation, and evaluation.

## Design value

- Provider boundaries for warehouse/storage connectors, embeddings, language models, and vector stores.
- Distinct chunking paths for metadata, episode summaries, and reviews.
- A proposed router for document retrieval versus structured analytics.
- Configuration examples and a starter golden-question dataset.

**Implementation status:** most Python modules are placeholders. This repository documents intended interfaces and project structure; it is not a working RAG service or an evaluated question-answering system.

Start with [architecture](docs/architecture.md), [the upstream contract](docs/warehouse-dependency.md), and [golden questions](data/golden/anime_qa_goldens.yaml).

## Intended Responsibilities

- Connect to an existing warehouse or storage backend:
  - `S3`
  - `GCS`
  - `BigQuery`
  - `Snowflake`
- Transform warehouse records into RAG-ready document groups:
  - anime metadata chunks
  - episode summary chunks
  - review chunks
- Support incremental sync so only changed records are reprocessed
- Support swappable embedding providers:
  - `sentence-transformers`
  - `OpenAI embeddings`
- Support swappable vector stores:
  - `pgvector`
  - `Pinecone`
- Support hybrid retrieval with metadata filtering
- Route queries between:
  - RAG retrieval
  - direct warehouse analytics / SQL-style answers
- Track query logs and benchmarking results

## Upstream Dependency

The intended upstream contract is a curated anime dataset produced by a separate data platform. The older design notes reference Jikan and AniList; the related [anime data platform](https://github.com/AntBap23/End-to-End-Anime-Data-Project) now describes MyAnimeList metadata and separate public-user collection. Those source and schema assumptions must be reconciled before implementation.

This repo should point at that warehouse using environment variables and
`config/config.example.yaml`.

## Repo Layout

```text
.
├── config/
├── data/
├── docker/
├── docs/
├── eval/
├── scripts/
├── src/
│   └── anime_rag/
├── tests/
├── .env.example
├── docker-compose.yml
└── README.md
```

## Configuration Strategy

- `.env.example` documents secrets and environment-specific values
- `config/config.example.yaml` documents swappable components and pipeline behavior
- runtime code should eventually load `.env` first, then apply YAML config overrides

## Monorepo-Friendly Usage

Two intended integration patterns are:

1. Separate repositories:
   - warehouse repo publishes to S3, GCS, BigQuery, or Snowflake
   - this repo connects as a consumer

2. Monorepo:
   - place this project beside the warehouse project
   - point connector settings at the warehouse-managed tables, buckets, or views

See `docs/warehouse-dependency.md` for the intended contract.

## Local Development Direction

`docker-compose.yml` is now biased toward the expected storage backend for this
project:

- GCS-compatible local storage via `fake-gcs-server`

This keeps local development aligned with a Google Cloud Storage-first workflow.
If vector search later needs a local fallback, that can be added separately without
making Postgres the default warehouse assumption.

## Implementation Conventions For Later

When implementation begins, Python modules should include:

- type hints on public functions and classes
- concise docstrings on modules, classes, and core functions
- config-driven component selection rather than hardcoded providers

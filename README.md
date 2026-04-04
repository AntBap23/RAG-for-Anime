# Anime RAG Repository

This repository is a downstream consumer of an existing anime data warehouse project.
It is intended to read curated anime data from an external warehouse or cloud storage
system, transform that data into retrieval-ready documents, index embeddings into a
vector store, and serve retrieval + analytics workflows.

No implementation code is included yet. This scaffold is a repo structure only, so the
project can be filled in once the upstream warehouse is finalized.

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

This repository assumes another project already:

- ingests anime data from Jikan and AniList
- cleans and standardizes records
- stores canonical datasets in cloud storage or a warehouse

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

Two common setup patterns are supported:

1. Separate repositories:
   - warehouse repo publishes to S3, GCS, BigQuery, or Snowflake
   - this repo connects as a consumer

2. Monorepo:
   - place this project beside the warehouse project
   - point connector settings at the warehouse-managed tables, buckets, or views

See `docs/warehouse-dependency.md` for the intended contract.

## Local Development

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

# Architecture Outline

## Data Flow

1. Connector reads from the upstream warehouse or storage layer.
2. ETL normalizes records into retrieval-ready document objects.
3. Incremental sync compares source timestamps or hashes to prior sync state.
4. Embedding pipeline converts changed documents into vectors.
5. Vector store persists vectors plus searchable metadata.
6. Query router decides:
   - semantic / hybrid RAG path
   - direct analytics path
7. LLM formats final answers for user-facing responses.

## Planned Layers

- Connection layer
- ETL / chunking layer
- Embedding layer
- Vector index layer
- Retrieval layer
- Prompt / LLM layer
- Analytics layer
- Evaluation layer

## Separation From Upstream Warehouse

This repository should not own primary ingestion from Jikan or AniList.
It should consume already-cleaned warehouse data only.

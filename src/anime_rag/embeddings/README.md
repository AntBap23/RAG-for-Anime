# Embeddings

Planned responsibility:

- embed transformed documents using a swappable provider
- default path:
  - `sentence-transformers`
- alternate path:
  - `OpenAI embeddings`

Each embedding record should remain traceable to a source document and source update
timestamp for incremental refresh logic.

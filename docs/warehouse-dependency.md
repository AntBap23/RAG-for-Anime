# Warehouse Dependency Contract

This RAG repository expects the upstream warehouse to provide stable, cleaned,
queryable datasets for:

- anime-level metadata
- episode-level summaries
- review text
- update timestamps or change indicators

Primary expected deployment pattern for this project:

- Google Cloud Storage as the warehouse handoff layer
- optional BigQuery or Snowflake support retained as future adapter paths

## Recommended Minimum Fields

### Anime Metadata

- `anime_id`
- `title`
- `title_english`
- `synopsis`
- `genres`
- `studios`
- `season`
- `year`
- `score`
- `source`
- `status`
- `updated_at`

### Episode Summaries

- `anime_id`
- `episode_number`
- `episode_title`
- `episode_summary`
- `aired_at`
- `updated_at`

### Reviews

- `anime_id`
- `review_id`
- `review_text`
- `review_score`
- `review_author`
- `review_created_at`
- `updated_at`

## Incremental Sync Expectations

At least one of the following should exist:

- reliable `updated_at` timestamps
- monotonically increasing version fields
- source-level content hashes

## Ownership Boundary

Upstream warehouse repo owns:

- extraction
- canonical cleaning
- schema standardization
- storage

This RAG repo owns:

- connector adapters
- retrieval-oriented transformations
- embeddings
- vector indexing
- query routing
- evaluation

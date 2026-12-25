# Search and retrieval

Use `memory.retrieve_memory_records` for ranked results. Use `memory.list_memory_records` when you already know the filters and need to enumerate records. Raw conversation turns are available through `memory.list_events`.

| Inputs alongside `actor_id` | Ranking | Good for |
|---|---|---|
| `search_query` | SQLite FTS5 with BM25 | Names, identifiers and exact terms |
| `embedding` | L2 distance over 384 floats | Similar wording or related concepts |
| Both | Reciprocal rank fusion | Combining lexical and semantic matches |

The caller supplies embeddings. Use the same model for writes and queries. Records without embeddings can still appear in text searches. Compare ranks within a mode and avoid a single score threshold across modes.

## Narrow a search

Use `namespace` for an exact path or `namespace_prefix` for a family of paths. Include a trailing slash in a prefix to distinguish `/atlas/` from `/atlas2/`. Add `strategy` to restrict the type of insight. Ranked search uses `top_k`. List calls use `limit` and `offset`.

## Diagnose missing results

1. Check `store.current` and the original `actor_id`.
2. List records with `valid_only: false` to check invalidation or replacement.
3. Try text search with a distinctive term from the content.
4. For vector search, check that the record has an embedding. The database selects up to four times the requested vector count, capped at 1,000, before applying filters. Increasing `top_k` can help, but an empty result is inconclusive ([#7](https://github.com/chriswessells/local-memory-mcp/issues/7)).

[Worked example](https://github.com/chriswessells/local-memory-mcp/wiki/First-Session) · [Search spec](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/design/search.md) · [Ranking code](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/src/search.rs)

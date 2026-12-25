# Upgrading from v0.1

Update agent prompts, tool allowlists, call sites and tests together. The server exposes the new names without aliases. Refresh the client’s tool list after restarting.

## Tool renames


| v0.1 name | v0.2 name |
|---|---|
| `memory.add_event` | `memory.create_event` |
| `memory.get_events` | `memory.list_events` |
| `memory.delete_expired` | `memory.delete_expired_events` |
| `memory.store` | `memory.create_memory_record` |
| `memory.get` | `memory.get_memory_record` |
| `memory.list` | `memory.list_memory_records` |
| `memory.recall` | `memory.retrieve_memory_records` |
| `memory.consolidate` | `memory.update_memory_record` |
| `memory.delete` | `memory.delete_memory_record` |
| `memory.checkpoint` | `memory.create_checkpoint` |
| `memory.branch` | `memory.create_branch` |
| `graph.add_edge` | `graph.create_edge` |
| `graph.stats` | `graph.get_stats` |
| `memory.switch_store` | `store.switch` |
| `memory.current_store` | `store.current` |
| `memory.list_stores` | `store.list` |
| `memory.delete_store` | `store.delete` |

#### Field renames (on affected tools only)

| v0.1 field | v0.2 field | Affected tools |
|---|---|---|
| `memory_id` | `memory_record_id` | `memory.get_memory_record`, `memory.update_memory_record`, `memory.delete_memory_record`, `graph.get_neighbors` |
| `from_memory_id` / `to_memory_id` | `from_memory_record_id` / `to_memory_record_id` | `graph.create_edge` |
| `start_memory_id` | `start_memory_record_id` | `graph.traverse` |
| `query` | `search_query` | `memory.retrieve_memory_records` only — other tools are unaffected |
| `limit` | `top_k` | `memory.retrieve_memory_records` only (all other tools keep `limit`) |


## JSON fields in v0.2.1

Send `metadata` and graph `properties` as objects. For example, use `{"metadata":{"source":"user"}}`. Omit unused fields or send `null`. Keep objects within 50 keys and five levels of nesting.

See the [changelog](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/CHANGELOG.md) and [current inputs](https://github.com/chriswessells/local-memory-mcp/wiki/Tools-Reference).

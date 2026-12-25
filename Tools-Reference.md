# Tools reference

The v0.2.1 server advertises 29 tools through `tools/list`. Tables show input fields in required-first order. Conditional requirements appear in the descriptions. Use JSON objects for `metadata` and `properties`.

[First session](https://github.com/chriswessells/local-memory-mcp/wiki/First-Session) · [Migration](https://github.com/chriswessells/local-memory-mcp/wiki/Migration) · [Store deletion precautions](https://github.com/chriswessells/local-memory-mcp/wiki/Multi-Store) · [Search limitations](https://github.com/chriswessells/local-memory-mcp/wiki/Search-and-Retrieval)

## Short-term memory (events)

### `memory.create_event`

Append an immutable event to a session timeline. Use this for raw conversation turns and binary blobs that the agent should later extract insights from. Use memory.create_memory_record directly for already-extracted insights. Event type must be 'conversation' (requires content) or 'blob' (requires base64-encoded blob_data). Returns the full event with its generated ID and created_at timestamp. Supply a role for conversation events.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `event_type` | `conversation`, `blob` | Yes |  |
| `blob_data` | string | No | Base64-encoded binary data. Required when event_type is 'blob'. |
| `branch_id` | string | No |  |
| `content` | string | No |  |
| `expires_at` | string | No | ISO 8601 UTC timestamp for event expiry, e.g. '2025-01-15T14:30:00Z'. Optional. |
| `metadata` | object | No | JSON object stored as-is, e.g. {"source":"user"}. |
| `role` | `user`, `assistant`, `tool`, `system` | No |  |

### `memory.get_event`

Fetch a single event by its UUID. Use this when you have an event_id and need the full event object. Use memory.list_events instead for all events in a session. Returns the full event object including blob_data (base64-encoded) if present.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `event_id` | string | Yes | UUID of the event, returned by memory.create_event or memory.list_events. |

### `memory.list_events`

List events for an actor + session, ordered chronologically (oldest first). Use this for windowed reads of a conversation timeline. Use memory.get_event for a single event by ID, and memory.list_sessions to enumerate the sessions belonging to an actor. Supports branch filter, time range, and limit/offset pagination.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `after` | string | No | ISO 8601 UTC timestamp to bound the event query window, e.g. '2025-01-15T14:30:00Z'. |
| `before` | string | No | ISO 8601 UTC timestamp to bound the event query window, e.g. '2025-01-15T14:30:00Z'. |
| `branch_filter` | string | No | Branch filter: 'all' (default), 'main' (main timeline only), or a specific branch ID. |
| `limit` | integer | No |  |
| `offset` | integer | No |  |

### `memory.list_sessions`

Enumerate all sessions for an actor, ordered by last event time descending. Use this to discover session IDs. Use memory.list_events for events within a session. Returns session summaries with event counts and date ranges.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `limit` | integer | No |  |
| `offset` | integer | No |  |

### `memory.delete_expired_events`

Delete all events whose expires_at timestamp is in the past. Use this as a periodic maintenance operation to reclaim storage. No parameters required. Returns a JSON object with the count of deleted events.

Pass `{}`.

## Long-term memory

### `memory.create_memory_record`

Create a long-term memory record for an actor. Use this when the agent has extracted an insight worth retaining beyond the current session. Use memory.create_event for raw conversation turns instead. The optional 384-dim embedding is caller-computed — the server does not generate embeddings. Returns the created record with its generated ID.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `content` | string | Yes |  |
| `strategy` | string | Yes | Free-form label for how this memory was produced. Suggested: 'summarization', 'user_preference', 'semantic', 'verbatim', 'extraction'. |
| `embedding` | number[384] | No | Caller-computed float array (384 dims). Omit for FTS-only search. Server does not generate embeddings. |
| `metadata` | object | No | JSON object stored as-is, e.g. {"source":"user"}. |
| `namespace` | string | No | Slash-separated path grouping related memories, e.g. '/user/alice/preferences'. |
| `source_session_id` | string | No |  |

### `memory.get_memory_record`

Fetch a single memory record by its UUID. Use this when you have a memory_record_id. Use memory.retrieve_memory_records to search by content, or memory.list_memory_records to enumerate by namespace or strategy. Returns the full record including content, strategy, namespace, and validity.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `memory_record_id` | string | Yes | UUID of the memory record, returned by memory.create_memory_record or memory.list_memory_records. |

### `memory.retrieve_memory_records`

Search memory records for an actor by text query, embedding vector, or hybrid (Reciprocal Rank Fusion). Use this when you have a query and want relevance-ranked results. Use memory.list_memory_records instead for filtered enumeration. At least one of search_query or embedding must be provided. Embeddings are caller-computed 384-dim float32 vectors — the server does not generate them. Returns ranked memory records with scores; scores are not comparable across modes.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `embedding` | number[384] | No | Caller-computed float array (384 dims). Omit for FTS-only search. Server does not generate embeddings. |
| `namespace` | string | No | Slash-separated path grouping related memories, e.g. '/user/alice/preferences'. |
| `namespace_prefix` | string | No | Namespace prefix to filter results. Returns memories whose namespace starts with this value. |
| `search_query` | string | No | Keyword query for full-text search. At least one of search_query or embedding must be provided. |
| `strategy` | string | No | Free-form label for how this memory was produced. Suggested: 'summarization', 'user_preference', 'semantic', 'verbatim', 'extraction'. |
| `top_k` | integer | No | Maximum number of results to return. Corresponds to AgentCore topK. Default: 10. |

### `memory.update_memory_record`

Update or invalidate a memory record. Use this to supersede an outdated record with new content (action 'update' — creates a replacement and marks the old one invalid) or to retire a record entirely (action 'invalidate' — no replacement). Use memory.delete_memory_record instead if you want hard deletion with no audit trail. The immutable audit trail of superseded records preserves history for replay.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `memory_record_id` | string | Yes | UUID of the memory record, returned by memory.create_memory_record or memory.list_memory_records. |
| `action` | `update`, `invalidate` | Yes | Action to perform: 'update' (replaces content, requires new_content) or 'invalidate' (marks the record superseded with no replacement). |
| `new_content` | string | No | Replacement content. Required when action is 'update'. |
| `new_embedding` | number[384] | No | Caller-computed float array (384 dims). Omit for FTS-only search. Server does not generate embeddings. |

### `memory.list_memory_records`

Enumerate memory records with optional filters (namespace, namespace_prefix, strategy, valid_only). Use this for filtered enumeration when you need all matching records in insertion order. Use memory.retrieve_memory_records for ranked search by keyword or meaning instead. Results ordered by created_at descending; supports limit/offset pagination.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `limit` | integer | No |  |
| `namespace` | string | No | Slash-separated path grouping related memories, e.g. '/user/alice/preferences'. |
| `namespace_prefix` | string | No | Namespace prefix to filter results. Returns memories whose namespace starts with this value. |
| `offset` | integer | No |  |
| `strategy` | string | No | Free-form label for how this memory was produced. Suggested: 'summarization', 'user_preference', 'semantic', 'verbatim', 'extraction'. |
| `valid_only` | boolean | No | Filter to valid (non-consolidated) memories only. Default: true. Pass false to include superseded memories. |

### `memory.delete_memory_record`

Hard-delete a memory record and its embedding permanently. No recovery is possible. Use this only when data must be removed entirely. Use memory.update_memory_record instead to supersede a record while keeping an audit trail. Returns {"deleted": true} on success.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `memory_record_id` | string | Yes | UUID of the memory record, returned by memory.create_memory_record or memory.list_memory_records. |

## Knowledge graph

### `graph.create_edge`

Create a directed, labeled edge between two memory records. Use this to record typed relationships ('supersedes', 'references', 'contradicts') between extracted insights for graph traversal. Both records must belong to the same actor; self-edges are rejected. Returns the full edge object with its generated ID.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `from_memory_record_id` | string | Yes | UUID of the source memory record, returned by memory.create_memory_record. |
| `to_memory_record_id` | string | Yes | UUID of the target memory record, returned by memory.create_memory_record. |
| `label` | string | Yes |  |
| `properties` | object | No | JSON object of edge properties, e.g. {"weight":0.9}. Optional. |

### `graph.get_neighbors`

Return the direct neighbors (one hop) of a memory record in the knowledge graph. Use this to find immediately connected records. Use graph.traverse instead for multi-hop traversal. Direction: 'out' (default), 'in', or 'both'. Returns edges and connected memory records.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `memory_record_id` | string | Yes | UUID of the memory record, returned by memory.create_memory_record or memory.list_memory_records. |
| `direction` | `out`, `in`, `both` | No | Direction: 'out' (default), 'in', or 'both'. |
| `label` | string | No |  |
| `limit` | integer | No |  |

### `graph.traverse`

Walk the knowledge graph from a starting memory record up to a given depth. Use this for multi-hop exploration of connected memories. Use graph.get_neighbors instead for direct neighbors only (one hop). Direction: 'out' (default), 'in', or 'both'. Max depth 5. Returns visited memory records with depth and path.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `start_memory_record_id` | string | Yes | UUID of the memory record to start traversal from, returned by memory.create_memory_record or memory.list_memory_records. |
| `direction` | `out`, `in`, `both` | No | Direction: 'out' (default), 'in', or 'both'. |
| `label` | string | No |  |
| `max_depth` | integer | No | Maximum traversal depth. Default: 2, max: 5. |

### `graph.update_edge`

Update an edge's label and/or properties. At least one of label or properties must be provided. Use graph.create_edge to add new edges and graph.delete_edge to remove them. Returns the updated edge object.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `edge_id` | string | Yes | UUID of the edge, returned by graph.create_edge or graph.get_neighbors. |
| `label` | string | No |  |
| `properties` | object | No | JSON object of edge properties, e.g. {"weight":0.9}. Optional. |

### `graph.delete_edge`

Delete an edge by ID, scoped to the given actor. Returns {"deleted": true} on success.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `edge_id` | string | Yes | UUID of the edge, returned by graph.create_edge or graph.get_neighbors. |

### `graph.list_labels`

List all distinct edge labels used by the given actor, with their occurrence counts, ordered by count descending. Use this to discover what relationship types exist in the graph before traversing.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |

### `graph.get_stats`

Get graph statistics for the given actor: total edge count, label distribution, and top 10 most-connected memory records. Use this to understand the shape of the knowledge graph before traversal.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |

## Namespaces

### `memory.create_namespace`

Register a namespace with optional description. Idempotent — if the namespace already exists, returns the existing entry unchanged. Namespace names are UTF-8 strings up to 512 bytes, e.g. '/user/alice/preferences'. Must not contain control characters. Use memory.delete_namespace to bulk-delete all memories in a namespace.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Namespace path, e.g. '/user/alice/preferences'. Up to 512 bytes (UTF-8). Must not contain control characters. |
| `description` | string | No |  |

### `memory.list_namespaces`

List registered namespaces ordered alphabetically. Only namespaces explicitly created via memory.create_namespace are returned — not all namespaces referenced by memories. Supports optional prefix filter and limit/offset pagination.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `limit` | integer | No |  |
| `offset` | integer | No |  |
| `prefix` | string | No | If provided, return only namespaces whose name starts with this prefix. |

### `memory.delete_namespace`

Deletes the named actor’s records in this exact namespace and removes the shared registry entry. Other actors’ records remain.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `name` | string | Yes |  |

## Session tools (checkpoints & branches)

### `memory.create_checkpoint`

Create a named checkpoint at a specific event within a session. Checkpoints are named snapshots used for workflow resumption and conversation bookmarks. Name must be unique per session. Use memory.list_checkpoints to enumerate existing checkpoints. Returns the created checkpoint object.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `name` | string | Yes | Short label for this checkpoint, e.g. 'before-refactor'. Max 64 chars. |
| `event_id` | string | Yes | UUID of the event, returned by memory.create_event or memory.list_events. |
| `metadata` | object | No | JSON object stored as-is, e.g. {"source":"user"}. |

### `memory.create_branch`

Fork a conversation by creating a branch from a specific event. Branches enable alternative conversation paths, message editing, and what-if scenarios. Returns the created branch object with its ID to use as branch_id in memory.create_event. Use memory.list_branches to enumerate branches.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `root_event_id` | string | Yes | UUID of the event to fork from, returned by memory.create_event or memory.list_events. |
| `name` | string | No | Name of the new branch, e.g. 'experiment-a'. Max 64 chars. |
| `parent_branch_id` | string | No |  |

### `memory.list_checkpoints`

List all checkpoints for a session, ordered by creation time. Returns an array of checkpoint objects with names and event IDs. Use memory.create_checkpoint to add new checkpoints.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `limit` | integer | No |  |
| `offset` | integer | No |  |

### `memory.list_branches`

List branches for a session, ordered by creation time. Returns an array of branch objects including their root event IDs and optional names. Use the returned branch id as branch_id in memory.create_event. Use memory.create_branch to add new branches.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `actor_id` | string | Yes | Stable identifier scoping all data access for one user or agent. See server instructions for how to choose. |
| `session_id` | string | Yes | Identifies the conversation session. Use a stable per-conversation UUID. |
| `limit` | integer | No |  |
| `offset` | integer | No |  |

## Store management

### `store.switch`

Switch the active SQLite store, creating it if it does not exist. Use this to isolate memory across projects, environments, or tenants — each store is a separate .db file. The previously active store is checkpointed and closed before the switch. Store names must be 1–64 alphanumeric characters (plus hyphens/underscores). Idempotent — switching to the already-active store is a no-op. Returns the new active store name. Does not require actor_id.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Store name: 1–64 alphanumeric characters plus hyphens and underscores (e.g. 'project-alpha'). |

### `store.current`

Return the name of the currently active store. Returns a JSON object with the store name, or null if no store is open. Does not require actor_id.

Pass `{}`.

### `store.list`

List all stores in the base directory with their names and sizes in bytes. Returns an array of store info objects sorted alphabetically by name. Does not require actor_id.

Pass `{}`.

### `store.delete`

Deletes the database and its sidecars. Read the [active-store warnings](https://github.com/chriswessells/local-memory-mcp/wiki/Multi-Store) before use.

| Argument | Type | Required | Notes |
|---|---|---|---|
| `name` | string | Yes | Name of the store to delete. Cannot be the currently active store. |

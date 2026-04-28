# Tools Reference

All 29 MCP tools exposed by `local-memory-mcp`. Tools use dotted names (`memory.*`, `graph.*`).

Error responses always have the shape `{"code": "not_found"|"invalid_input"|"internal", "message": "..."}`.

---

## Short-term memory (events)

Events are immutable records of conversation turns. They are scoped by `actor_id` and `session_id`.

### `memory.add_event`

Store an immutable conversation or blob event.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | Identifies the agent or user (e.g. `"kiro"`, `"user-123"`) |
| `session_id` | string | yes | Groups events into a conversation |
| `event_type` | `"conversation"` \| `"blob"` | yes | `conversation` for messages; `blob` for binary agent state |
| `role` | `"user"` \| `"assistant"` \| `"tool"` \| `"system"` | no | Required for conversation events |
| `content` | string | no | Message text (conversation events) |
| `blob_data` | string | no | Base64-encoded binary data (blob events) |
| `metadata` | string (JSON object) | no | Arbitrary key-value metadata |
| `branch_id` | string | no | Branch UUID; omit for the main timeline |
| `expires_at` | string (ISO 8601) | no | Optional TTL; event is deleted by `memory.delete_expired` after this time |

Returns the stored event object.

---

### `memory.get_event`

Retrieve a single event by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | Must match the event's actor |
| `event_id` | string | yes | UUID of the event |

Returns the event object or `not_found`.

---

### `memory.get_events`

Retrieve events in chronological order.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `session_id` | string | yes | |
| `branch_filter` | string | no | `"all"` (default), `"main"` (main timeline only), or a branch UUID |
| `limit` | integer | no | Max results (default 50) |
| `offset` | integer | no | Pagination offset |
| `before` | string (ISO 8601) | no | Return events before this timestamp |
| `after` | string (ISO 8601) | no | Return events after this timestamp |

Returns `{"events": [...]}`.

---

### `memory.list_sessions`

List distinct sessions for an actor with event counts and date ranges.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `limit` | integer | no | Default 50 |
| `offset` | integer | no | |

Returns `{"sessions": [{session_id, event_count, first_event_at, last_event_at}]}`.

---

### `memory.delete_expired`

Remove all events past their `expires_at`. No parameters.

Returns `{"deleted": <count>}`.

---

## Long-term memory

Memories are persistent extracted insights. They support full-text search (FTS5) and vector similarity search (sqlite-vec).

### `memory.store`

Store an extracted insight.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `content` | string | yes | The insight text |
| `strategy` | string | yes | `"semantic"`, `"summary"`, `"user_preference"`, or `"custom"` |
| `namespace` | string | no | Hierarchical path (e.g. `/project/facts`). Defaults to `"default"` |
| `metadata` | string (JSON object) | no | |
| `source_session_id` | string | no | Session that produced this insight |
| `embedding` | float[384] | no | 384-dimensional embedding vector for semantic recall |

Returns the stored memory object.

---

### `memory.get`

Retrieve a single memory by ID.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `memory_id` | string | yes | UUID |

Returns the memory object or `not_found`.

---

### `memory.recall`

Search memories by text (FTS5), vector similarity, or both (hybrid RRF). At least one of `query` or `embedding` is required.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `query` | string | no | Full-text search query |
| `embedding` | float[384] | no | Query vector for semantic similarity |
| `namespace` | string | no | Exact namespace filter |
| `namespace_prefix` | string | no | Prefix filter (e.g. `/project` matches `/project/facts`) |
| `strategy` | string | no | Filter by strategy |
| `limit` | integer | no | Default 10, max 100 |

When both `query` and `embedding` are provided, results are ranked with Reciprocal Rank Fusion (RRF). Returns `{"memories": [...], "search_mode": "hybrid"|"fts"|"vector"}`.

---

### `memory.consolidate`

Update or invalidate a memory. On update, the old memory is marked `is_valid=false` with `superseded_by` pointing to the new one — preserving an audit trail.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `memory_id` | string | yes | UUID of the memory to consolidate |
| `action` | `"update"` \| `"invalidate"` | yes | |
| `new_content` | string | no | Required when `action` is `"update"` |
| `new_embedding` | float[384] | no | Embedding for the replacement memory |

Returns the new memory object (for `update`) or `{"invalidated": true}`.

---

### `memory.list`

List memories with optional filters.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `namespace` | string | no | Exact namespace filter |
| `namespace_prefix` | string | no | Prefix filter |
| `strategy` | string | no | |
| `valid_only` | boolean | no | Default `true` — excludes superseded memories |
| `limit` | integer | no | Default 50 |
| `offset` | integer | no | |

Returns `{"memories": [...]}`.

---

### `memory.delete`

Hard-delete a memory and all its graph edges.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `memory_id` | string | yes | |

Returns `{"deleted": true}`.

---

## Knowledge graph

Graph tools link memories with typed, directed relationships. These are local-only — not in AgentCore Memory.

### `graph.add_edge`

Create a directed, labeled relationship between two memories.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | Must own both memories |
| `from_memory_id` | string | yes | Source memory UUID |
| `to_memory_id` | string | yes | Target memory UUID |
| `label` | string | yes | Relationship type (e.g. `"uses"`, `"depends_on"`, `"related_to"`) |
| `properties` | string (JSON object) | no | Edge metadata |

Returns the created edge object.

---

### `graph.get_neighbors`

Get directly connected memories.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `memory_id` | string | yes | |
| `direction` | `"out"` \| `"in"` \| `"both"` | no | Default `"both"` |
| `label` | string | no | Filter by edge label |
| `limit` | integer | no | Default 50 |

Returns `{"neighbors": [{memory, edge}]}`.

---

### `graph.traverse`

Multi-hop BFS traversal via recursive CTEs.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `start_memory_id` | string | yes | Starting node UUID |
| `max_depth` | integer | no | Default 2, max 5 |
| `label` | string | no | Filter edges by label |
| `direction` | `"out"` \| `"in"` \| `"both"` | no | Default `"out"` |

Returns `{"nodes": [...], "edges": [...], "depth_reached": N}`. Caps at 1000 visited nodes.

---

### `graph.update_edge`

Update an edge's label or properties.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `edge_id` | string | yes | |
| `label` | string | no | New label |
| `properties` | string (JSON object) | no | New properties (replaces existing) |

Returns the updated edge object.

---

### `graph.delete_edge`

Delete a relationship.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `edge_id` | string | yes | |

Returns `{"deleted": true}`.

---

### `graph.list_labels`

List all distinct edge labels with counts. No parameters (scoped to `actor_id` implicitly).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |

Returns `{"labels": [{label, count}]}`.

---

### `graph.stats`

Edge count, label distribution, most-connected memories.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |

Returns `{"edge_count": N, "label_distribution": {...}, "most_connected": [...]}`.

---

## Namespaces

### `memory.create_namespace`

Create a namespace (hierarchical path).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | yes | Path like `/project/preferences` |
| `description` | string | no | |

Returns the namespace object.

---

### `memory.list_namespaces`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `prefix` | string | no | Filter by path prefix |

Returns `{"namespaces": [...]}`.

---

### `memory.delete_namespace`

Delete a namespace and all its memories (cascading).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | yes | |

Returns `{"deleted": true}`.

---

## Session management

### `memory.checkpoint`

Create a named snapshot of conversation state at a specific event.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `session_id` | string | yes | |
| `actor_id` | string | yes | |
| `name` | string | yes | Human-readable checkpoint name (unique per session) |
| `event_id` | string | yes | The event this checkpoint points to |
| `metadata` | string (JSON object) | no | |

Returns the checkpoint object.

---

### `memory.branch`

Fork a conversation from any event, creating an alternative timeline.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `session_id` | string | yes | |
| `actor_id` | string | yes | |
| `root_event_id` | string | yes | The event from which to fork |
| `name` | string | no | Optional branch name |
| `parent_branch_id` | string | no | For nested branches; omit to fork from main |

Returns the branch object. New events on this branch use `branch_id` from this response.

---

### `memory.list_checkpoints`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `session_id` | string | yes | |
| `limit` | integer | no | Default 50 |
| `offset` | integer | no | |

Returns `{"checkpoints": [...]}`.

---

### `memory.list_branches`

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | yes | |
| `session_id` | string | yes | |
| `limit` | integer | no | Default 50 |
| `offset` | integer | no | |

Returns `{"branches": [...]}`.

---

## Store management

These tools are local-only — not in AgentCore Memory. One store is active at a time.

### `memory.switch_store`

Close the current store and open a named store (creates it if new).

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | yes | Store name (alphanumeric, hyphens, underscores) |

Returns `{"store": "<name>"}`.

---

### `memory.current_store`

Return the name of the active store. No parameters.

Returns `{"store": "<name>"}`.

---

### `memory.list_stores`

List all stores with file sizes. No parameters.

Returns `[{name, path, size_bytes}]`.

---

### `memory.delete_store`

Delete a store file. Cannot delete the currently active store.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `name` | string | yes | |

Returns `{"deleted": true}`.

---

## Utility

### `memory.stats`

Counts and sizes for the active store.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | no | Scope counts to a single actor |

Returns `{event_count, memory_count, edge_count, session_count, namespace_count, db_size_bytes}`.

---

### `memory.export`

Export memories and edges as JSON.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `actor_id` | string | no | Scope to a single actor; omit for full export |
| `format` | string | no | Currently only `"json"` |

Returns a JSON export object.

---

### `memory.import`

Import memories and edges from a JSON export.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `data` | string | yes | JSON export string |
| `format` | string | no | Currently only `"json"` |

Returns `{"imported": {memories: N, edges: N}}`.

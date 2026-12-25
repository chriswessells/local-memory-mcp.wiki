# Best Practices

---

## Memory strategies

Choose the right strategy for each insight so recall filters stay useful.

| Strategy | Use for | Example |
|----------|---------|---------|
| `semantic` | Facts, knowledge, context | "The project uses Rust with SQLite. The main binary is ~5MB." |
| `summary` | Session summaries | "In this session we designed the CI pipeline and resolved 3 review findings." |
| `user_preference` | Preferences, choices, style | "User prefers short, terse responses with no trailing summaries." |
| `custom` | Domain-specific | "The API token expires every 24 hours and must be refreshed via /auth/refresh." |

---

## Namespace organization

Use a consistent hierarchy. Prefix matching in `memory.retrieve_memory_records` and `memory.list_memory_records` makes namespaces a primary retrieval axis.

```
/user/<actor_id>/preferences      ← persistent preferences
/user/<actor_id>/facts            ← facts about the user
/project/<name>/decisions         ← architectural decisions
/project/<name>/facts             ← project knowledge
/project/<name>/tasks             ← active work items
/session/<session_id>/summary     ← per-session summaries
```

Query a whole project with:
```
memory.retrieve_memory_records(actor_id, search_query="authentication", namespace_prefix="/project/myapp")
```

---

## Efficient context hydration

At the start of each session, load context in this order (fewest tokens first):

1. `memory.list_memory_records` with `strategy="user_preference"` — load preferences (small, high value)
2. `memory.retrieve_memory_records` with `search_query=<current topic>` — text search for relevant facts
3. `memory.list_sessions` — find the last session to continue from
4. `memory.list_events` on the last session — load recent conversation turns if needed

Avoid loading all memories — use namespace and strategy filters to stay precise.

---

## Consolidation rhythm

Long-term memories decay in accuracy. Consolidate regularly:

- **Update**: when an insight is still valid but outdated — use `action: "update"`. The old memory is marked `is_valid=false` with `superseded_by` pointing to the new one. The audit trail is preserved.
- **Invalidate**: when an insight is simply no longer true — use `action: "invalidate"`. No replacement is created.

```
# Fact changed:
memory.update_memory_record(actor_id, memory_record_id, action="update", new_content="Updated: the API now uses OAuth2.")

# Fact no longer applies:
memory.update_memory_record(actor_id, memory_record_id, action="invalidate")
```

Use `memory.list_memory_records(actor_id, valid_only=false)` to review superseded memories and identify consolidation candidates.

---

## PII awareness

The server stores exactly what the agent sends. Filter PII before calling `memory.create_memory_record` if the memory shouldn't contain personal information.

Blob events (`event_type="blob"`) are not indexed for search — use them for transient agent state (tool call outputs, intermediate computations) that shouldn't appear in recall results.

---

## Knowledge graph patterns

Use graph edges when you identify relationships between memories — not for every pair.

**Good uses:**
- `"depends_on"` — "this decision depends on that constraint"
- `"supersedes"` — link replacement decisions to the ones they replace
- `"related_to"` — loosely connect memories on the same topic
- `"part_of"` — components of a larger system or plan

**Traversal recipe — find everything related to a topic:**
```
1. memory.retrieve_memory_records(actor_id, search_query="authentication") → find anchor memories
2. graph.traverse(actor_id, start_memory_record_id=<anchor>, max_depth=2) → discover connected context
3. Combine recalled + traversed memories as context
```

Keep labels consistent. Use `graph.list_labels` to see what labels exist before inventing new ones.

---

## Multi-store isolation

Use separate stores for genuinely different contexts — not for every project.

Good reasons to switch stores:
- Completely separate user/actor (different person or AI agent)
- Separate project histories
- Clean-slate testing

Within a project, use **namespaces** for organization, not store switches.

```
# Switch stores:
store.switch(name="work")
# All subsequent tools operate on work.db

# Switch back:
store.switch(name="default")
```

---

## Session branching

Use branches when you need to explore alternative paths without polluting the main timeline.

```
# Fork from a specific event:
branch = memory.create_branch(session_id, actor_id, root_event_id=<event_uuid>, name="alternative-approach")

# Add events to the branch:
memory.create_event(actor_id, session_id, event_type="conversation", branch_id=branch.id, ...)

# Retrieve branch events:
memory.list_events(actor_id, session_id, branch_filter=branch.id)
```

Use checkpoints to bookmark important states before risky operations:

```
memory.create_checkpoint(session_id, actor_id, name="before-refactor", event_id=<current_event>)
```

---

## Expiring short-term events

Set `expires_at` on ephemeral events that don't need long-term retention:

```
memory.create_event(
  actor_id, session_id, event_type="conversation",
  role="tool", content=<tool_output>,
  expires_at="2026-05-01T00:00:00Z"
)
```

`memory.delete_expired_events` removes expired events across the active store. Check retention requirements for all actors first.

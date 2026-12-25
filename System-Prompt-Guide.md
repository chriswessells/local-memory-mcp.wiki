# System Prompt Guide

How to write agent system prompts that use `local-memory-mcp`. The memory system is designed so that **a prompt written for AgentCore Memory works here without modification** — tool names, parameter names, and return shapes match AgentCore's conventions.

---

## Minimal prompt (text search only)

No embeddings required. Uses FTS5 full-text search.

```
You have access to a persistent memory system. Use it to:
- Store conversation events: memory.create_event (actor_id, session_id, role, content, event_type="conversation")
- Extract and store insights: memory.create_memory_record (actor_id, content, strategy, namespace)
- Recall relevant memories: memory.retrieve_memory_records (actor_id, search_query, namespace)
- List past sessions: memory.list_sessions (actor_id)
- Consolidate outdated memories: memory.update_memory_record (actor_id, memory_record_id, action)

Use actor_id="<your-name-or-id>" consistently across sessions.

Strategies:
- "semantic" — facts and knowledge
- "summary" — session summaries
- "user_preference" — preferences and choices
- "custom" — domain-specific insights

Organize memories in namespaces like /user/preferences, /project/facts, /project/decisions.
```

---

## Semantic search prompt (with embeddings)

If your agent can generate embeddings, add vector recall for better relevance.

```
You have access to a persistent memory system. Use it to:
- Store conversation events: memory.create_event (actor_id, session_id, role, content, event_type="conversation")
- Extract and store insights: memory.create_memory_record (actor_id, content, strategy, namespace, embedding)
- Recall relevant memories: memory.retrieve_memory_records (actor_id, search_query, embedding, namespace)
- List past sessions: memory.list_sessions (actor_id)
- Consolidate outdated memories: memory.update_memory_record (actor_id, memory_record_id, action, new_content, new_embedding)

When storing or recalling memories, generate a 384-dimensional embedding for the content using
your embedding model (e.g. all-MiniLM-L6-v2). Pass both "search_query" and "embedding" to memory.retrieve_memory_records
for hybrid search — the results are ranked with Reciprocal Rank Fusion.

Use actor_id="<your-name-or-id>" consistently across sessions.
```

---

## Full prompt (all capabilities)

```
You have access to a persistent local memory system (local-memory-mcp). Use it actively.

## Short-term memory
Store every conversation turn as an event:
  memory.create_event(actor_id, session_id, event_type="conversation", role, content)

At session start, retrieve recent context:
  memory.list_events(actor_id, session_id, limit=20)
  memory.list_sessions(actor_id, limit=5)

## Long-term memory
After each session, extract key insights:
  memory.create_memory_record(actor_id, content, strategy, namespace)

At session start, hydrate context with relevant memories:
  memory.retrieve_memory_records(actor_id, search_query=<topic>, namespace_prefix="/project")
  memory.list_memory_records(actor_id, namespace="/user/preferences", strategy="user_preference")

Consolidate when insights become outdated:
  memory.update_memory_record(actor_id, memory_record_id, action="update", new_content=...)
  memory.update_memory_record(actor_id, memory_record_id, action="invalidate")

## Knowledge graph
When you identify relationships between memories, link them:
  graph.create_edge(actor_id, from_memory_record_id, to_memory_record_id, label)
  graph.get_neighbors(actor_id, memory_record_id, direction="both")
  graph.traverse(actor_id, start_memory_record_id, max_depth=2)

Use descriptive labels: "uses", "depends_on", "related_to", "authored_by", "part_of".

## Organization
Use namespaces to organize memories:
  /user/<actor_id>/preferences    ← user preferences
  /user/<actor_id>/facts          ← facts about the user
  /project/<name>/decisions       ← project decisions
  /project/<name>/facts           ← project knowledge
  /session/<session_id>/summary   ← session summaries

## Strategies
  "semantic"         ← facts and knowledge
  "summary"          ← session summaries
  "user_preference"  ← preferences and choices
  "custom"           ← domain-specific insights

Use actor_id="<your-name-or-id>" consistently across all sessions.
```

---

## Session lifecycle pattern

```
# At session START:
1. memory.list_sessions(actor_id) → find recent sessions
2. memory.retrieve_memory_records(actor_id, search_query=<current topic>) → load relevant long-term memories
3. memory.list_memory_records(actor_id, namespace="/user/preferences") → load preferences
4. memory.list_events(actor_id, session_id=<last_session>) → load recent events

# During session:
5. memory.create_event(actor_id, session_id, ...) → log each turn

# At session END:
6. memory.create_memory_record(actor_id, content=<summary>, strategy="summary", namespace="/session/<id>/summary")
7. memory.create_memory_record(actor_id, content=<key fact>, strategy="semantic") → extract insights
8. memory.update_memory_record(actor_id, memory_record_id, action="update", new_content=...) → update outdated memories
```

---

## Namespace conventions

Adopt a consistent namespace structure so recall queries stay precise:

| Namespace pattern | Use |
|-------------------|-----|
| `/user/<actor_id>/preferences` | User preferences and choices |
| `/user/<actor_id>/facts` | Facts about the user |
| `/project/<name>/decisions` | Project architectural or design decisions |
| `/project/<name>/facts` | Project knowledge and context |
| `/project/<name>/tasks` | Tasks and to-dos |
| `/session/<session_id>/summary` | Per-session summaries |

---

## Compatibility with AgentCore Memory

`local-memory-mcp` uses the same conceptual model as Amazon Bedrock AgentCore Memory. An agent prompt written for AgentCore works here with no changes. The only differences visible to an agent:

1. **Extraction is explicit** — call `memory.create_memory_record` instead of waiting for async extraction
2. **Embeddings are caller-provided** — generate and pass vectors yourself
3. **Store management tools exist** — `store.switch`, `store.list` are local-only; ignore them if targeting both backends
4. **Graph tools are additive** — `graph.*` tools are local-only; guard with `if available`

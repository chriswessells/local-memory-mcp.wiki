# First session

[Configure the server](https://github.com/chriswessells/local-memory-mcp/wiki/Configuration) with a fresh, writable `LOCAL_MEMORY_HOME`. Connect your MCP client and check that it lists 29 tools. Each block below contains the arguments for one tool call.

## 1. Confirm the active store

`store.current`

```json
{}
```

Start with a fresh test directory. Expect `default`.

## 2. Log a conversation turn

`memory.create_event`

```json
{
  "actor_id": "demo",
  "session_id": "s1",
  "event_type": "conversation",
  "role": "user",
  "content": "Atlas uses SQLite for offline access."
}
```

Save the returned event ID for checkpoints. Events form the session timeline.

## 3. Save the decision

`memory.create_memory_record`

```json
{
  "actor_id": "demo",
  "content": "Atlas uses SQLite for offline access.",
  "strategy": "semantic",
  "namespace": "/atlas/decisions",
  "source_session_id": "s1",
  "metadata": {
    "source": "user"
  }
}
```

The agent explicitly selects the fact to remember. Save the returned record ID for updates or graph links.

## 4. Find the decision

`memory.retrieve_memory_records`

```json
{
  "actor_id": "demo",
  "search_query": "SQLite",
  "namespace": "/atlas/decisions",
  "top_k": 3
}
```

Expect the Atlas decision in the ranked results. Repeat this call after restarting with the same data directory to check persistence.

Next, explore [search modes](https://github.com/chriswessells/local-memory-mcp/wiki/Search-and-Retrieval) or adapt the [agent prompt](https://github.com/chriswessells/local-memory-mcp/wiki/System-Prompt-Guide).

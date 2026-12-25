# Contributing

## Development workflow

Every component follows a strict four-phase gate:

```
Design → Design Review → Code → Code Review → Merge
```

No phase is skipped. **All Critical and High findings must be resolved before advancing** to the next phase.

---

## Phases

### 1. Design

Write a detailed design document in `design/<component>.md`. It must cover:

- Scope (what this component does and does not do)
- All new types and structs with field-level detail
- New `Db` trait methods with signatures and SQL
- Validation rules for every input
- Error cases and how they map to `MemoryError` variants
- Implementation plan as a numbered DAG (which tasks can run in parallel)

### 2. Design review

Run all five review personas (see `agents/` directory):

- `arch_review.md` — Architecture reviewer
- `sec_review.md` — Security reviewer
- `rel_review.md` — Reliability reviewer
- `maint_review.md` — Maintainability reviewer
- `interop_review.md` — Interoperability reviewer

Collect all findings. Resolve every Critical and High finding by updating the design document. Log Medium and Low findings to the backlog in `agents/TODO.md`. Run a second review round to confirm no new Critical/High findings were introduced. Design is approved when round N produces 0 Critical / 0 High.

### 3. Code

Implement the design. Key rules:

- All SQL goes in `db.rs` (`impl Db for Connection`) — no SQL in other modules
- Business logic modules call `Db` trait methods — never access `Connection` directly
- Write tests alongside the code; test Critical/High paths at minimum
- Run `cargo check && cargo test && cargo clippy -- -D warnings` before review

### 4. Code review

Run all five review personas against the implementation. Resolve all Critical and High findings. Log Medium/Low to backlog. Merge when 0 Critical / 0 High remain.

---

## Adding a new tool

1. Add the Db trait method(s) to `db.rs` (signature in the trait, SQL in the impl)
2. Add business logic to the relevant module (`events.rs`, `memories.rs`, etc.)
3. Add the param struct and tool handler to `tools.rs`
4. Add tests
5. Update `design/DESIGN.md` MCP Tools table

---

## Running the test suite

```bash
cargo test                          # unit + integration tests
cargo test -- --nocapture           # show stdout/tracing output
cargo clippy -- -D warnings         # lints as errors
cargo fmt --check                   # formatting check (CI enforces this)
```

Integration tests are in `tests/integration.rs`. E2E tests (spawn the binary, send MCP JSON-RPC) are in `tests/e2e.rs`.

---

## CI

Every push to `main` and every pull request runs:

1. `cargo fmt --check`
2. `cargo clippy -- -D warnings`
3. `cargo test --locked`

Releases are triggered by pushing a semver tag (`v0.1.0`, `v1.2.3`). The release workflow builds all four platform targets and publishes a GitHub release with SHA256 checksums.

---

## Tracking files

| File | Purpose |
|------|---------|
| `agents/TODO.md` | Completed, in-progress, planned, and backlog items |
| `agents/TIME_LOG.md` | Time spent per component |
| `agents/ADR.md` | Architecture Decision Records and pivots |
| `agents/LESSONS_LEARNED.md` | Retrospective notes |

Update these as you work. Log time in `TIME_LOG.md`. Record new architectural decisions in `ADR.md`.

---

## Code style

- No comments that restate what the code does — only comments explaining non-obvious *why*
- No multi-paragraph docstrings
- No feature flags or backwards-compatibility shims
- No error handling for scenarios that can't happen — trust the type system
- `thiserror` for all error types; `MemoryError` is the single crate error enum
- All validation at input boundaries (`events.rs`, `memories.rs`, etc.) — never in `db.rs`

See the [development guide](https://github.com/chriswessells/local-memory-mcp/blob/91ee8f7d584d728a7ad4e9c65d29af0d7862053e/DEVELOP.md) and [specification index](https://github.com/chriswessells/local-memory-mcp/wiki/Specification-Index).

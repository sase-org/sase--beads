# Bead: sase-7n.1 — Bring the Rust core onto the new directive grammar

[Bead Pages](../README.md) / [sase-7n](README.md) / sase-7n.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-7n.1`
**Created:** 2026-07-19 15:05:02 EDT
**Plan:** [202607/finish\_id\_directive\_clan\_integration.md](https://github.com/sase-org/sase--plans/blob/main/202607/finish_id_directive_clan_integration.md)

## Description

'Rust-core grammar and editor parity' section: migrate the shared directive registry, repeat fan-out planner, and editor-facing metadata and tests to %id|%i plus the clan= join form.

## Notes

[2026-07-19T19:18:52Z · bryanbugyi34@gmail.com] COMMIT: 23f5be3

[2026-07-30T22:08:50Z · bryanbugyi34@gmail.com] [2026-07-19T19:16:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migrated sase-core directive metadata, repeat fan-out parsing, and editor/LSP completion, hover, diagnostics, snippets, and tests to %id|%i with %id(..., clan=...) and create-only %clan semantics. Verified with cargo fmt --all -- --check, cargo test --workspace, and cargo clippy --workspace --all-targets -- -D warnings.

## Dependencies

- **Blocks:** [sase-7n.2](sase-7n.2.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-7n.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-7n.1/README.md) | [sase-7n.1](sase-7n.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@23f5be3`](https://github.com/sase-org/sase-core/commit/23f5be378fe50484dd2404af02d379f9d4d98f5c) | feat(agent-launch)!: adopt id directive grammar (sase-7n.1) | [sase-7n.1](sase-7n.1.md) | 2026-07-19 15:18:52 EDT |

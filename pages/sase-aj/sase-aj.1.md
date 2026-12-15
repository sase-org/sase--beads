# Bead: sase-aj.1 — Idempotent claim mutations and epic-capable batch preclaim in Rust core

[Bead Pages](../README.md) / [sase-aj](README.md) / sase-aj.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-aj.1` · **Size:** medium
**Created:** 2026-07-28 16:21:32 EDT · **Closed:** 2026-07-28 16:33:28 EDT
**Plan:** [202607/beads\_commit\_consolidation.md](https://github.com/sase-org/sase--plans/blob/main/202607/beads_commit_consolidation.md)

## Description

core: make runtime claim/close/update mutations quiet no-ops when they would not change state, and extend the batch epic-work preclaim so it can include the epic bead itself with the land agent assignment.

## Notes

[2026-07-28T20:32:45Z · sase-aj.1] Implemented idempotent launch/wait/update/close mutations and epic-inclusive batch preclaim with PyO3 support. Verified with cargo fmt --all -- --check, cargo clippy --workspace --all-targets -- -D warnings, and cargo test --workspace.

## Dependencies

- **Blocks:** [sase-aj.2](sase-aj.2.md) ✓ · ⧖ 2026-07-28
- **Blocks:** [sase-aj.3](sase-aj.3.md) ✓ · ⧖ 2026-07-28
- **Blocks:** [sase-aj.4](sase-aj.4.md) ✓ · ⧖ 2026-07-28
- **Blocks:** [sase-aj.5](sase-aj.5.md) ✓ · ⧖ 2026-07-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-aj.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-aj.1/README.md) | [sase-aj.1](sase-aj.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@00d7ebf`](https://github.com/sase-org/sase-core/commit/00d7ebf10b1044c0800feed59c17ca12d7174452) | feat(beads): add epic-aware idempotent preclaims | [sase-aj.1](sase-aj.1.md) | 2026-07-28 16:36:00 EDT |

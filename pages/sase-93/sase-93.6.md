# Bead: sase-93.6 — Fix spurious SQLITE\_BUSY in the sase-core telemetry store

[Bead Pages](../README.md) / [sase-93](README.md) / sase-93.6

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-93.6` · **Size:** medium
**Created:** 2026-07-25 07:27:32 EDT
**Plan:** [202607/restore\_green\_ci.md](https://github.com/sase-org/sase--plans/blob/main/202607/restore_green_ci.md)

## Description

'Phase: core-sqlite-busy' section: in the sase-core repo, make write transactions use BEGIN IMMEDIATE and make the WAL journal-mode pragma contention-tolerant so concurrent telemetry writers stop failing with `database is locked`.

## Notes

[2026-07-25T11:49:33Z · bryanbugyi34@gmail.com] COMMIT: 949ec18

[2026-07-30T22:15:50Z · bryanbugyi34@gmail.com] [2026-07-25T11:47:41Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented in linked sase-core: all telemetry write transactions now use TransactionBehavior::Immediate; WAL activation is isolated and retries SQLITE_BUSY/SQLITE_LOCKED within the bounded busy timeout; the concurrent-writer test now runs 10 fresh-store rounds and a bounded WAL-lock test was added. Verified the focused concurrency test 50 consecutive times and passed cargo fmt --check, clippy -D warnings, and cargo test --workspace.

## Dependencies

- **Blocks:** [sase-93.7](sase-93.7.md) ✓ · ⧖ 2026-07-25

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-93.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-93.6/README.md) | [sase-93.6](sase-93.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@949ec18`](https://github.com/sase-org/sase-core/commit/949ec188d602cbf80117afd9a79724315e86c796) | fix(telemetry): prevent SQLite writer lock races (sase-93.6) | [sase-93.6](sase-93.6.md) | 2026-07-25 07:49:33 EDT |

# Bead: sase-77.3 — Migrate remaining git call sites

[Bead Pages](../README.md) / [sase-77](README.md) / sase-77.3

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-77.3`
**Created:** 2026-07-19 09:21:12 EDT
**Plan:** [202607/git\_index\_lock\_retry.md](https://github.com/sase-org/sase--plans/blob/main/202607/git_index_lock_retry.md)

## Description

'Migrate remaining git call sites' section: convert the scattered per-module git runners and inline index.lock handling (ace TUI xprompt save, agent revert, dev_update, bead conflict resolver, commit finalizer, misc direct subprocess sites) to the shared policy and delete the duplicated logic.

## Notes

[2026-07-19T16:03:25Z · bryanbugyi34@gmail.com] COMMIT: 09fa3fe1e

[2026-07-30T22:07:42Z · bryanbugyi34@gmail.com] [2026-07-19T14:34:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Migrated remaining Git mutation call sites to run_with_git_lock_retry across TUI xprompt saves, revert flows, dev update, bead conflict resolution, commit finalization, init/deploy, workspace utilities, status suffix handling, core shell, and version helpers. Preserved caller result and error contracts, kept read-only probes explicitly documented, and moved xprompt browser commit/push work to the tracked worker queue so retry delays do not block the TUI event loop. Added stale-lock retry/removal coverage. Verification: just check passed (19,124 passed, 7 skipped in the full test stage); git diff --check passed.

[2026-07-30T22:07:45Z · bryanbugyi34@gmail.com] [2026-07-19T14:36:19Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: c6255d3a2

## Dependencies

- **Depends on:** [sase-77.1](sase-77.1.md) ✓ · ⧖ 2026-07-19
- **Blocks:** [sase-77.4](sase-77.4.md) ✓ · ⧖ 2026-07-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-77.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-77.3/README.md) | [sase-77.3](sase-77.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`09fa3fe`](https://github.com/sase-org/sase/commit/09fa3fe1e8b6a29532127ade5be2e020fd06388a) | fix(git): apply lock recovery to remaining mutation runners (sase-77.3) | [sase-77.3](sase-77.3.md) | 2026-07-19 10:36:26 EDT |

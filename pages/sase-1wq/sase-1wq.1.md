# Bead: sase-1wq.1 — Restore a missing origin on managed checkouts

[Bead Pages](../README.md) / [sase-1wq](README.md) / sase-1wq.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ko](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ko.md) · **Assignee:** `sase-1wq.1` · **Size:** medium
**Created:** 2026-12-06 15:09:49 EST · **Closed:** 2026-12-06 16:15:44 EST
**Plan:** [202612/managed\_workspace\_origin\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)

## Description

origin-restore: teach the sase-core managed-origin decision and the Python executor to re-add a missing origin from the primary's URL instead of failing; bump the core pin.

## Notes

[2026-12-06T21:15:44Z · sase-1wq.1] origin-restore verified: sase-core restore decision (10 managed_origin tests pass), Python restore/heal/missing-evidence paths (5 new + 30 neighboring workspace-provider tests pass), just lint clean; full just check staged as monitor 861j57 for host completion

## Dependencies

- **Blocks:** [sase-1wq.4](sase-1wq.4.md) ◐ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wq.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wq.1.md) | [sase-1wq.1](sase-1wq.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@0a0f934`](https://github.com/sase-org/sase-core/commit/0a0f93414f97c48ce9c7c59115b5eecb4dd92a5f) | feat(managed-origin): restore missing origin from primary URL | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:52:59 EST |
| sase | [`916f8cd`](https://github.com/sase-org/sase/commit/916f8cd1a33982e49fd8add69a6eca76d434f0a2) | feat(workspace): restore missing origin on managed checkouts | [sase-1wq.1](sase-1wq.1.md) | 2026-12-06 16:53:59 EST |

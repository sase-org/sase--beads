# Bead: sase-1xe.9 — A failed draft stash cancels the TUI restart (sase-1cg)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.9` · **Size:** small
**Created:** 2026-12-12 10:09:03 EST · **Closed:** 2026-12-12 20:35:29 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

restart_draft: stash the open prompt before any restart side effect and cancel the restart with the existing error toast when the stash write fails (sase-1cg).

## Notes

[2026-12-13T01:35:19Z · sase-1xe.9] TASK RESOLVED: sase-1cg — _restart_tui now stashes before any restart side effect and cancels with the error toast on stash failure; focused tests (37 passed) plus sase tool run check triage VERDICT pass -r record task resolution evidence on phase bead

[2026-12-13T01:35:29Z · sase-1xe.9] restart stash verified: _restart_tui stashes before exit_action/watchdog, cancels with error toast on None/exception; 37 focused tests pass, new cancel tests fail on unfixed code, sase tool run check triage VERDICT pass; no epic-symbol leftovers

## Dependencies

- **Depends on:** [sase-1xe.8](sase-1xe.8.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.9/README.md) | [sase-1xe.9](sase-1xe.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1471ad4`](https://github.com/sase-org/sase/commit/1471ad454f9e7355969c8edf719e5b7f15163948) | fix(tui): cancel restart when pre-restart draft stash fails | [sase-1xe.9](sase-1xe.9.md) | 2026-12-12 20:37:03 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.9][1] | check notes and remaining work | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.9/README.md

<!-- sase:referenced-by:end -->

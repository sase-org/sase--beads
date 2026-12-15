# Bead: sase-10p — test\_shell\_done\_marker\_writers\_stamp\_finished\_at\_through\_shared\_helper: src/sase/monitor/start.py no longer writes a shell done marker

[Bead Pages](../README.md) / sase-10p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5c.store.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5c.store.0/README.md) · **Size:** small
**Created:** 2026-09-14 03:54:25 EDT · **Closed:** 2026-10-26 13:50:39 EDT

## Description

tests/shells/test_shells_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper fails on master c12285ffd4 (confirmed reproducible on a clean git stash with no working-tree changes, so this predates and is unrelated to my in-progress src/sase/monitor/store.py split work).

The test scans src/sase/monitor/*.py and src/sase/gate_shell/*.py for files that call write_done_marker_and_update_index(, and asserts a hardcoded frozenset _KNOWN_SHELL_DONE_WRITERS is a subset of what it found. src/sase/monitor/start.py is in that hardcoded set, but grep confirms start.py's current source contains no write_done_marker_and_update_index( call at all -- only src/sase/monitor/reconcile.py, start_runtime.py, supervise.py, resume_delivery_state.py, and proc_adapter.py call it.

Likely root cause: some prior monitor refactor (e.g. the sase-kp epic or a later toobig split) moved the done-marker write that used to live directly in start.py out into one of those other files, and _KNOWN_SHELL_DONE_WRITERS in tests/shells/test_shells_substrate.py was never updated to drop start.py. Fix is likely just removing 'src/sase/monitor/start.py' from _KNOWN_SHELL_DONE_WRITERS (after confirming start.py never wrote the marker directly, or that responsibility moved to one of the still-listed files), but a worker should verify with git blame/log on both the marker-write call sites and the test's known-writer set before changing it.

Reproduce: uv run python -m pytest tests/shells/test_shells_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper -q

---

\## CI failure

- **Node:** `tests/shells/test_shells_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper`

Deterministic static-source-scan assertion, not a runtime race: it greps for a literal call string across a fixed set of files and compares against a hardcoded frozenset. Reproduced identically on repeated runs and on a clean git stash of master with zero working-tree changes.

## Notes

[2026-09-27T10:33:58Z · sase-1ab.9] Renamed identifiers (epic sase-1ab): a monitor done marker is now written on a monitor turn member (turn_kind "monitor"); "shell done marker" wording is stale.

[2026-09-27T11:19:56Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: src/sase/gate_shell/ is now src/sase/gate_turn/; tests/shells/ is retired (substrate test now tests/turns/test_turns_substrate.py); "shell done marker" reads "turn done marker" in current source. Durable readers still accept legacy shell_kind/shell_name keys.

[2026-10-26T17:50:39Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Test moved to tests/turns/test_turns_substrate.py by the sase-1ab rename (note #2) and test_shell_done_marker_writers_stamp_finished_at_through_shared_helper passes on HEAD (1 passed).

## +1 Evidence

> **+1** by `sase-zn.9.land--2` · 2026-09-14 08:18:51 EDT
> **Observed since:** 2026-09-14 08:10:06 EDT
>
> Independent reproduction during the sase-zn.9 landing's just check-full (monitor hx7zy0pk3ve8, 2026-09-14 ~12:08Z): test_shell_done_marker_writers_stamp_finished_at_through_shared_helper failed under the full parallel lane and identically in an isolated rerun; my diff touches only src/sase/core/managed_tmp_reaper.py and two unrelated test files, never src/sase/monitor/**. ROOT CAUSE PINPOINTED (this bead guessed 'some prior monitor refactor'): commit c12285ffd4 'refactor(monitor): split monitor start internals' (2026-09-14 03:13 EDT, agent toobig-5c.start.0) moved the done-marker write out of start.py into the new src/sase/monitor/start_runtime.py, whose _finalize path calls stamp_shell_finished_at(done_marker) then write_done_marker_and_update_index(...) — i.e. the new file already satisfies the shared-helper contract. Fix is to replace 'src/sase/monitor/start.py' with 'src/sase/monitor/start_runtime.py' in _KNOWN_SHELL_DONE_WRITERS (tests/shells/test_shells_substrate.py:378).

> **+1** by `0kg--code` · 2026-09-14 08:28:38 EDT
> **Observed since:** 2026-09-14 07:31:53 EDT
>
> Independent reproduction during colon-to-parentheses verification on 2026-09-14: primary repo `just check` escalated to the governed full test lane (core-identity-changed) and failed `tests/shells/test_shells_substrate.py::test_shell_done_marker_writers_stamp_finished_at_through_shared_helper`; focused rerun of the node failed identically. My local diff only touches xprompt docs, ACE prompt pair editing, and the new argument-syntax adapter/tests; no `src/sase/monitor/**` or shell substrate tests. This matches the bead's c12285ffd4 monitor-start split/root-cause evidence.

## Lineage

```mermaid
flowchart TD
    n0["sase-10p: test_shell_done_marker_writers_stamp_finished_at_through_shared_helper: src/sase/monitor/start.py no longer writes a shell done marker [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:11m--1][1] | Need candidate reports for marker-audit duplicate check | 1 |
| read-by | [agent:sase-1ab.9--1][2] | audit-deploy: need bead body to note renamed turn identifiers | 1 |
| read-by | [agent:sase-1xe.8--1][3] | Confirm existing task tracking the known scoped-check failure before recording the phase follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.11m.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.8.md

<!-- sase:referenced-by:end -->

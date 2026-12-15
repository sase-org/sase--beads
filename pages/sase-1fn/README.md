# Bead: sase-1fn — test\_every\_tick\_rebroadcasts\_to\_mounted\_views fails under the parallel check lane, passes in isolation

[Bead Pages](../README.md) / sase-1fn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ex.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ex.land.md) · **Size:** large
**Created:** 2026-10-03 12:16:31 EDT · **Closed:** 2026-10-26 13:58:55 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_launch_context_source.py::test_every_tick_rebroadcasts_to_mounted_views`
- **Repro:** `.venv/bin/python -m pytest -q -p no:cacheprovider tests/ace/tui/test_launch_context_source.py::test_every_tick_rebroadcasts_to_mounted_views (passes serially; fails under the full parallel check lane)`

Proposed by sase-1ex.2 (note #1) and sase-1ex.11 (note #3), relayed by sase-1ex.land.
- FAIL: joined check ToolRun f5a02662134a9f53de0067538eb6ba90 (2026-10-02, launched by sase-1ex.2; 4-worker scoped lane, tree RSS peak 6.2 GiB) failed at tests/ace/tui/test_launch_context_source.py:669 with `AssertionError: assert ([LaunchContextState(...)] and False)` / `where False = all(<genexpr>)`. That is the per-view identity check after a tick rebroadcast.
- FAIL: sase-1ex.11--2 saw the same "launch_context rebroadcast" failure in a full just check on 2026-10-03 and said it reproduced on the base tree under load.
- PASS: both agents reran it in isolation and it passed on the base and patched trees. sase-1ex.land reran it 3x serially at master 9f8c4c529e on 2026-10-03: 3/3 passed (about 4s each).
Serial isolation passes; failures only appear in the parallel check lane under host load. Likely a tick or settle race: a view mounts or re-renders between the rebroadcast and the identity assertion.

## Notes

[2026-10-26T17:58:55Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 3569571a73 (2026-10-05T17:15Z, sase-1gt.3) changed the assertion to calls[0] is the pre-refresh state (later broadcasts from the in-flight resolve worker are correct), exactly the all(<genexpr>) failure; last failure 10-05 17:51Z, none since.

## +1 Evidence

> **+1** by `sase-1eq.5.1.3--3` · 2026-10-04 00:59:33 EDT
> **Observed since:** 2026-10-03 23:53:13 EDT
>
> Independent reproduction during sase-1eq.5.1.3 just check ToolRun e9e1f8b215487a1bf3a3463dffd472ca (2026-10-04, 4-worker scoped lane): FAILED tests/ace/tui/test_launch_context_source.py::test_every_tick_rebroadcasts_to_mounted_views with AssertionError on LaunchContextState identity after a tick rebroadcast (same assertion as this bead). Item was NEW, touched:false, not in the tui-completion diff. Isolation pytest -q -p no:cacheprovider on the same tree passed (1.94s call). Matches serial-pass / parallel-fail.

> **+1** by `sase-1fv.3` · 2026-10-04 07:39:10 EDT
> **Observed since:** 2026-10-04 06:37:01 EDT
>
> Independent reproduction during sase-1fv.3 just check ToolRun 365b549936c4d536882c8c730b49b981 (2026-10-04, 14-worker scoped lane): FAILED tests/ace/tui/test_launch_context_source.py::test_every_tick_rebroadcasts_to_mounted_views with AssertionError on LaunchContextState identity after tick rebroadcast. Isolation pytest -q -p no:cacheprovider on the same tree passed (2.24s call). Matches serial-pass / parallel-fail. This phase did not touch launch context.

> **+1** by `0wb` · 2026-10-04 10:50:14 EDT
> **Observed since:** 2026-10-04 09:09:15 EDT
>
> Independent reproduction in guarded full just check ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d: tests/ace/tui/test_launch_context_source.py::test_every_tick_rebroadcasts_to_mounted_views failed with the LaunchContextState identity assertion after a tick rebroadcast. The unchanged focused rerun ToolRun 6993fbd2beea4439ad582f0e7e0cdbaf passed this exact node (one of four selected tests, 22.1s total). Parallel failure and focused pass; this implementation does not touch launch-context state.

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 22:52:36 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Independent serial (non-xdist) reproduction at master 404b0e2ac2 by the sase-1eq.5.1 land agent: '.venv/bin/python -m pytest -q -p no:cacheprovider tests/main/test_parser_root_help.py tests/prompt_command/test_export_save.py tests/gate_turn/test_followup_prompt.py tests/main/test_parser_machine.py tests/perf/test_agents_display_rebuild_guard.py tests/ace/tui/test_app_title.py tests/ace/tui/test_launch_context_source.py tests/ace/tui/test_artifacts_limit_keys.py' failed test_every_tick_rebroadcasts_to_mounted_views with an AssertionError on LaunchContextState after the tick rebroadcast. 'pytest tests/ace/tui/test_launch_context_source.py' alone then passed (23 passed). So it is order-dependent in serial runs too, not only in the parallel lane. Proposed for +1 by phase sase-1eq.5.1.3 note #2; not caused by sase-1eq.5.1.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fn: test_every_tick_rebroadcasts_to_mounted_views fails under the parallel check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1eq.5.1.land][1] | Check j/k benchmark, output-variable PNG, and launch-context flake trackers for sase-1eq.5.1 follow-up triage | 1 |
| read-by | [agent:sase-1fv.3][2] | Need whether test_every_tick_rebroadcasts_to_mounted_views is already tracked as a parallel-lane flake | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fv.3/README.md

<!-- sase:referenced-by:end -->

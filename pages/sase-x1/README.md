# Bead: sase-x1 — test\_panel\_warns\_once\_and\_keeps\_alias\_warning\_through\_refresh fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-x1

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-wn.land` · **Size:** large
**Created:** 2026-09-05 18:07:10 EDT · **Closed:** 2026-11-27 10:09:21 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired historical umbrella for the ACE TUI full-parallel/xdist flake class; its close reason forbids +1 and directs exactly this route: a narrow node-named task |
| related | [bead:sase-j7][2] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-x2][3] | sibling models-panel node reported in the same sase-wn.7 follow-up note; both failed once under the same xdist run |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x2/README.md

<!-- sase:links:end -->

## Description

Single-occurrence xdist-lane flake in the models panel display suite; details in the evidence field.

---

\## Flake report

- **Test:** `tests/test_models_panel_display.py::test_panel_warns_once_and_keeps_alias_warning_through_refresh`
- **Repro:** `just check (scoped xdist lane); passes with .venv/bin/python -m pytest tests/test_models_panel_display.py::test_panel_warns_once_and_keeps_alias_warning_through_refresh`

Proposed by epic phase bead sase-wn.7 (PROPOSED FOLLOW-UP note #1, 2026-09-04 17:28 EDT); routed here by the sase-wn land agent.

OBSERVED: failed once under the 8414-item scoped `just check` xdist suite run by phase sase-wn.7, then passed in isolation on the same unchanged tree. Fail rate so far: 1 parallel-lane failure, 1 serial pass. Not caused by sase-wn.7's diff (idle prompt-panel render caches; the models panel is untouched by that change).

Also passed on current master (457041681) in a targeted serial rerun by the sase-wn land agent on 2026-09-05.

SHAPE: matches the sase-ct full-parallel/xdist flake class (fails under worker contention, passes serially). Per that retired umbrella's route, this is a narrow node-named task; see related links to sase-ct and the class-fix epic sase-j7.

## Notes

[2026-09-06T02:17:52Z · sase-ws.land--3] ROOT-CAUSE EVIDENCE (from sase-ws land agent, 2026-09-06): a sibling models-panel node, tests/test_models_panel_layout.py::test_panel_preferred_width_fits_production_description, failed the same way under the check-full xdist lane (OptionDoesNotExist: no option 'large') and was root-caused precisely: ModelsPanel.__init__ sets self._views = [] (models_panel.py:207), so compose() renders only setting rows; alias rows appear only after the on_mount provider-snapshot THREAD worker completes and _apply_provider_snapshot(update_rows=True) rebuilds the option list. A single 'await pilot.pause()' does not wait for the thread under xdist load, so any read of alias rows right after mount races. This test's line ~88 get_option_index('small') after one pause has exactly that dependency; the notify assert may also race the second _emit_custom_builtin_shadow_warning fired on snapshot application. Deterministic fix pattern applied to the layout file as sase-ws landing work: 'await wait_for_snapshot_idle(pilot, panel)' (tests/_models_panel_helpers.py) after push_screen+pause, matching test_models_panel_navigation.py. Not a process-global state leak, so likely outside the sase-j7 class fix.

[2026-10-26T18:00:53Z · 14m] Backlog triage 2026-10-26: sase-x2, sase-125 and sase-1aj were closed as duplicates of this bead: all are the same models-panel race where tests call highlight_row/read alias rows after a single pilot.pause() before the on_mount provider-snapshot worker applies alias rows. One fix (make the shared helper in tests/_models_panel_helpers.py await wait_for_snapshot_idle before highlighting) covers tests/test_models_panel_display.py and tests/test_models_panel_edit_reset.py.

[2026-10-30T08:42:29Z · sase-1ou.6.land--3] DORMANT AUDIT: kept open under sase-1ou dormant_flakes=close. Independently inspected Full CI 40400940314 at dd12f981ae, Python3.12 (2026-10-26): tests/test_models_panel_edit_reset.py::test_action_reset_custom_alias_deletes_custom_entry fails OptionDoesNotExist for blogger after mount. This is within the absorbed reset/helper scope in note2; the original named node having no recent report does not make this keeper dormant. No duplicate task.

[2026-11-27T15:09:21Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: f8c2763ae3 (2026-11-16, sase-1t3.12) added tests/_models_panel_helpers.py:309 open_models_panel, which awaits wait_for_snapshot_idle and the row before tests read alias rows, and moved test_models_panel_display.py:74 (this node) plus edit_reset/navigation onto it. e2ae4f2252 did the same for the reset tests. That is the fix the 10-26 note named. The last models-panel failure record is 11-16T17:54Z, before the fix, with 0 in the 353 full-lane records since.

## +1 Evidence

> **+1** by `sase-1sb.2.1.land--3` · 2026-11-12 11:05:00 EST
> **Observed since:** 2026-11-12 09:36:14 EST
>
> Independent corroboration from ToolRun 8c475fe51964008c35d80f1744da1516: tests/test_models_panel_edit_reset.py::test_action_reset_configured_opens_preview_with_unset failed under the full 14-worker scoped lane with Textual OptionDoesNotExist for option ID medium at get_option_index; the identical node passed in isolation immediately afterward (ToolRun bypass, 1 passed in 7.38s). This is the same models-panel provider-snapshot worker race and shared helper fix described in this bead, extending its edit-reset coverage.

> **+1** by `1ci` · 2026-11-15 07:40:59 EST
> **Observed since:** 2026-11-15 06:57:49 EST
>
> Full verification of plan:202611/wait_checks_tick_cost.md on 2026-11-15 reproduced the absorbed reset-node race: ToolRun c01b998c286927afe79d1fcf5a5c77ed (just check, expanded to 14-worker nonvisual suite) ended with 60969 passed, 17 skipped, and only tests/test_models_panel_edit_reset.py::test_action_reset_custom_alias_deletes_custom_entry failing. highlight_row(panel, "blogger") after pilot.pause() raised OptionDoesNotExist for blogger at tests/_models_panel_helpers.py:291, matching this task and duplicate sase-x2. The exact node immediately passed serially on the unchanged tree: 1 passed in 10.29s, 0.55s call. No models-panel or helper files changed in this work. Fail/pass evidence and traceback are attached; this corroborates the provider-snapshot worker race, not the process-global leak epic.
>
> **References:** file:explicit:f5c17053fc2bd37e17b4584a

> **+1** by `toobig-9u.stale_running_sweep.0` · 2026-11-16 07:40:47 EST
> **Observed since:** 2026-11-16 06:27:21 EST
>
> Independent corroboration from ToolRun 2a008e801ea7794c410fcd2654f7281d (sase tool run check, scoped 14-worker lane): tests/test_models_panel_display.py::test_panel_description_strip_updates_on_highlight failed with textual.widgets._option_list.OptionDoesNotExist: There is no option with an ID of 'blogger' at highlight_row(panel, 'blogger') after a single await pilot.pause(). The same node passed immediately on the unchanged tree: .venv/bin/pytest tests/test_models_panel_display.py::test_panel_description_strip_updates_on_highlight -> 1 passed in 3.88s. This is the models-panel on_mount provider-snapshot worker race already described on this bead (alias rows missing until wait_for_snapshot_idle); the failing file is the one named in note #2. The local diff only splits src/sase/ace/scheduler/stale_running_sweep.py and does not touch models-panel code.

## References

- file:explicit:f5c17053fc2bd37e17b4584a

## Lineage

```mermaid
flowchart TD
    n0["sase-x1: test_panel_warns_once_and_keeps_alias_warning_through_refresh fails under the full parallel lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ci][1] | Read the canonical models snapshot-worker flake that absorbed the failing reset node | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |
| read-by | [agent:sase-1sb.2.1.land][3] | Confirm flake corroboration from land--3 | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][3] | Compare the known retired test node with the new OptionDoesNotExist in the same test file. | 1 |
| read-by | [agent:toobig-9u.stale_running_sweep.0][4] | Need the existing models-panel flake report to check if this is a duplicate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1ci/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9u.stale_running_sweep.0/README.md

<!-- sase:referenced-by:end -->

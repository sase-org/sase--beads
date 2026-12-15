# Bead: sase-x2 — test\_action\_reset\_custom\_alias\_deletes\_custom\_entry fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-x2

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-wn.land` · **Size:** large
**Created:** 2026-09-05 18:07:49 EDT · **Closed:** 2026-10-26 13:57:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1aj][1] | Same models-panel snapshot-worker race; this task covers a different failing node in bucket actions |
| related | [bead:sase-ct][2] | retired historical umbrella for the ACE TUI full-parallel/xdist flake class; its close reason forbids +1 and directs exactly this route: a narrow node-named task |
| related | [bead:sase-j7][3] | in-progress epic fixing the process-global state leak class that produces this failure shape; check it before treating this node as an isolated defect |
| related | [bead:sase-x1][4] | sibling models-panel node reported in the same sase-wn.7 follow-up note; both failed once under the same xdist run |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1aj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x1/README.md

<!-- sase:links:end -->

## Description

Single-occurrence xdist-lane flake in the models panel edit/reset suite; details in the evidence field.

---

\## Flake report

- **Test:** `tests/test_models_panel_edit_reset.py::test_action_reset_custom_alias_deletes_custom_entry`
- **Repro:** `just check (scoped xdist lane); passes with .venv/bin/python -m pytest tests/test_models_panel_edit_reset.py::test_action_reset_custom_alias_deletes_custom_entry`

Proposed by epic phase bead sase-wn.7 (PROPOSED FOLLOW-UP note #1, 2026-09-04 17:28 EDT); routed here by the sase-wn land agent.

OBSERVED: failed once under an earlier scoped `just check` xdist suite run during epic sase-wn (reported alongside its sibling node in tests/test_models_panel_display.py), then passed in isolation on the same unchanged tree. Fail rate so far: 1 parallel-lane failure, 1 serial pass. Not caused by the epic's diff (idle prompt-panel render caches; the models panel is untouched).

Also passed on current master (457041681) in a targeted serial rerun by the sase-wn land agent on 2026-09-05.

SHAPE: matches the sase-ct full-parallel/xdist flake class (fails under worker contention, passes serially). Per that retired umbrella's route, this is a narrow node-named task; see related links to sase-ct and the class-fix epic sase-j7.

## Notes

[2026-09-06T02:18:26Z · sase-ws.land--3] ROOT-CAUSE EVIDENCE (from sase-ws land agent, 2026-09-06): see the parallel note on sase-x1 — a sibling models-panel node in tests/test_models_panel_layout.py failed under the check-full xdist lane with OptionDoesNotExist and was root-caused: alias rows are applied only after the on_mount provider-snapshot thread worker finishes (_views starts empty at models_panel.py:207), so reading/highlighting alias rows after a single 'await pilot.pause()' races under load. tests/test_models_panel_edit_reset.py mounts and drives alias rows the same way (0 wait_for_snapshot_idle calls in the file), so this node plausibly shares that mechanism rather than a process-global state leak. Deterministic guard: 'await wait_for_snapshot_idle(pilot, panel)' from tests/_models_panel_helpers.py after mount, as now used in tests/test_models_panel_layout.py (fixed as sase-ws landing work).

[2026-10-26T17:57:29Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-x1. Same race and same fix as sase-x1: tests/test_models_panel_edit_reset.py:86-87 does pilot.pause() then highlight_row before the provider-snapshot worker applies alias rows (bead note from sase-ws.land says so).

## Lineage

```mermaid
flowchart TD
    n0["sase-x2: test_action_reset_custom_alias_deletes_custom_entry fails under the full parallel lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ci][1] | Check the exact existing models-reset flake and its closure before corroborating | 1 |
| read-by | [agent:sase-1ou.6.land--3][2] | Verify newer phase evidence and absorbed node aliases before closing dormant flake reports | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][3] | Check whether the sibling node report covers the newly failed test action. | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1ci/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md

<!-- sase:referenced-by:end -->

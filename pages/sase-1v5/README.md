# Bead: sase-1v5 — Delta-load focus test fake omits live-hint scan state

[Bead Pages](../README.md) / sase-1v5

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1fj--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md) · **Size:** small
**Created:** 2026-11-23 10:25:27 EST · **Closed:** 2026-11-24 08:12:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18x][1] | The separate cleanup affects the fake test app in the same Agents panel focus test file. |
| related | [bead:sase-1v2][2] | Both touch live-hint refresh tests, but this report is a deterministic missing-field failure rather than the recorded GC leak flake. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18x/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v2/README.md

<!-- sase:links:end -->

## Description

`tests/ace/tui/test_agents_panel_focus_follows_selection.py::test_delta_load_apply_seam_recaptures_moved_selection` fails after `_load_agent_artifact_delta_async` schedules a live-hint refresh. Its `_ApplyCaptureApp` fake lacks `_live_hints_scan_running`, which `_schedule_live_hint_refresh` reads directly. Reproduced at SHA 01a7a79d99 in ToolRuns 62fa9a2410b29f4fa2b48cd31c1dbfb2 and 44a5cfd117eaee12740d58e1fbec0976; the failing test and live-hint implementation were unchanged by the prompt-source work.

---

\## CI failure

- **Node:** `tests/ace/tui/test_agents_panel_focus_follows_selection.py::test_delta_load_apply_seam_recaptures_moved_selection`

The same node failed in both the parallel scoped check and a separate targeted run at the same source tree, each with AttributeError for the missing _live_hints_scan_running field. No passing rerun was observed; this is reproducible in 2 of 2 runs.

## Notes

[2026-11-24T13:12:15Z · 1fp--1] Fixed `_ApplyCaptureApp` in tests/ace/tui/test_agents_panel_focus_follows_selection.py: initialize live-hint/bead-warmup/diff-badge coalescing state, no-op `_spawn_live_hint_refresh_task`, and keep the apply-snapshot cache incomplete so an exact delta still reaches the apply seam. Isolated rerun of test_delta_load_apply_seam_recaptures_moved_selection and the rest of that file passed (85 targeted tests).

## Lineage

```mermaid
flowchart TD
    n0["sase-1v5: Delta-load focus test fake omits live-hint scan state [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1fj--code][1] | Verify the CI task contents before adding related links and making it ready | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1fj.md

<!-- sase:referenced-by:end -->

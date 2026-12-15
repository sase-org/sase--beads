# Bead: sase-1rh — test\_app\_export\_body\_tolerates\_signal\_task\_prepare\_error flakes in the check lane

[Bead Pages](../README.md) / sase-1rh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1rd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rd.land.md) · **Size:** large
**Created:** 2026-11-06 12:49:11 EST · **Closed:** 2026-11-27 10:10:39 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pd][1] | Adjacent screenshot-export flake; different node and no proven shared root cause |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pd/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1rd.2 note #2 during trash_callers verification on 2026-11-05: test_app_export_body_tolerates_signal_task_prepare_error was triaged FLAKY outside that diff. At clean HEAD d44032ad79 on 2026-11-06, the exact node passed focused (2.66s call) alongside the marker audit and isolation guards (only the two known sase-1ra isolation guards failed). Root cause and failure rate are unknown; inspect the proposing phase check evidence, reproduce under its check-lane conditions, and repair the failure without weakening the screenshot completion/error assertions. Existing sase-1pd covers refresh_wait_error, a different screenshot node, and expressly has no proven common cause. No credible causal link to an active epic was established; broad flake-infrastructure overlap is insufficient.

---

\## Flake report

- **Test:** `tests/ace/tui/test_screenshot_export.py::test_app_export_body_tolerates_signal_task_prepare_error`
- **Repro:** `.venv/bin/python -m pytest -q tests/ace/tui/test_screenshot_export.py::test_app_export_body_tolerates_signal_task_prepare_error`

Phase sase-1rd.2 note #2 reports check-lane FLAKY on 2026-11-05. Landing independently observed 1 focused pass at d44032ad79 on 2026-11-06; call 2.66s. No fresh failure, known fail rate, or established root cause.

## Notes

[2026-11-27T15:10:39Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: 4a7ce0f330 (2026-11-07, the day after creation) added the load_tolerant_screenshot_settle fixture to this exact node, removing the 3 s settle budget that turned exports into convergence timeouts under contention. Local records show 4 failures 10-29..11-07, all on trees without that commit (incl. 578a317bcf), and none in 489 full runs since.

## Lineage

```mermaid
flowchart TD
    n0["sase-1rh: test_app_export_body_tolerates_signal_task_prepare_error flakes in the check lane [closed]"]
```

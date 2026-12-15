# Bead: sase-1qo — test\_plugins\_pane\_update\_unknown\_toasts times out in WaitForScreenTimeout at AcePage startup under the loaded full lane, passes in isolation

[Bead Pages](../README.md) / sase-1qo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-91.test\_stale\_running\_cleanup.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md) · **Size:** large
**Created:** 2026-11-01 15:11:07 EST · **Closed:** 2026-11-17 11:03:33 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-154][1] | Closed (dormant) flake for sibling plugins-pane tests failing under load in this same file family; different node and a tighter wait_for failure, not a duplicate |
| related | [bead:sase-18u][2] | Same WaitForScreenTimeout-under-full-lane-load failure signature on a different TUI pilot node; no root cause isolated there either |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-154/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18u/README.md

<!-- sase:links:end -->

## Description

Load-sensitive Textual pilot startup wait in
tests/ace/tui/test_plugins_browser_pane_update.py; see the flake report.

---

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_update.py::test_plugins_pane_update_unknown_toasts`
- **Repro:** `sase tool run check (escalated full xdist lane); serial control: .venv/bin/python -m pytest -q tests/ace/tui/test_plugins_browser_pane_update.py`

Found while verifying an unrelated change (a pure test-file split of
tests/test_stale_running_cleanup.py into three files; no src/ or TUI code touched).
`sase tool run check` (ToolRun 2dac83e6633e859949673ecbc9fe4690, 2026-11-01) escalated
to the full test lane under xdist (1 failed, 59651 passed, 18 skipped, 19m28s) and
failed exactly this node on worker gw8. The test never reached its own body: it failed
inside `async with AcePage() as page` at src/sase/ace/testing/ace_page.py:329 ->
settle_helpers.settle_pilot -> textual pilot `_wait_for_screen` with
`textual.pilot.WaitForScreenTimeout` (the library's 30s default). The node's recorded
call time in that run was 42.47s, versus 2.29s when run alone.

Controls on the unchanged tree: the whole file passed serially right afterwards
(`.venv/bin/python -m pytest tests/ace/tui/test_plugins_browser_pane_update.py`, 9
passed in 28.93s). Fail rate so far: 1/1 under the loaded full lane, 0/1 serial.

Same failure signature (WaitForScreenTimeout under the loaded full lane, passes in
isolation) as the node-specific beads sase-18u and sase-1pq, which suggests a shared
cause in AcePage startup or settle under host load; none of those beads has isolated a
root cause. Sibling plugins-pane update tests in this same file were also reported
failing under load in closed bead sase-154 (a different, tighter wait_for failure).
Investigate why the pilot cannot settle within 30s under load without just raising the
timeout.

## Notes

[2026-11-17T16:03:33Z · 1dg] Backlog triage: 11de7c8591 (2026-11-08) "fix(test): bound TUI settle and zsh PTY waits under contention" makes settle_pilot catch WaitForScreenTimeout — the exact AcePage startup frame in this bead's traceback.

## Lineage

```mermaid
flowchart TD
    n0["sase-1qo: test_plugins_pane_update_unknown_toasts times out in WaitForScreenTimeout at AcePage startup under the loaded full lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1qt.land--4][1] | Refresh current backlog and epic ownership review | 1 |
| read-by | [agent:toobig-91.test_stale_running_cleanup.0][2] | Check which of link add / ready update completed after a timed-out batch | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-154 — test\_plugins\_pane\_install\_marked\_set\_takes\_batch\_path fails under the parallel scoped lane, passes in isolation

[Bead Pages](../README.md) / sase-154

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.10.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11y.10.1.3.1.land/README.md) · **Size:** large
**Created:** 2026-09-21 02:55:52 EDT · **Closed:** 2026-10-30 04:42:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-15l][1] | Sibling plugins-browser pane test that also fails only under the parallel lane |
| related | [bead:sase-1qo][2] | Closed (dormant) flake for sibling plugins-pane tests failing under load in this same file family; different node and a tighter wait_for failure, not a duplicate |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-15l/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qo/README.md

<!-- sase:links:end -->

## Description

Intermittent failure of the plugins-browser install batch-path test under parallel load.

---

\## Flake report

- **Test:** `tests/ace/tui/test_plugins_browser_pane_install.py::test_plugins_pane_install_marked_set_takes_batch_path`
- **Repro:** `.venv/bin/python -m pytest -q -n 4 tests/ace/tui/test_plugins_browser_pane_install.py`

Proposed by sase-11y.10.1.3.1.2 (PROPOSED FOLLOW-UP note #2). While verifying the systemd-scope phase on 2026-09-21, that worker's parallel scoped lane (6464 passed) failed the batch-path test in `tests/ace/tui/test_plugins_browser_pane_install.py`, which then passed when run alone on the same tree.

The sase-11y.10.1.3.1 land agent could not reproduce it: 0/5 runs of that file together with `test_plugins_browser_pane_uninstall.py` and `test_usage_header.py` under `-n 4` (45 passed each), and the node also passed in a full `just test-scoped` lane (15374 passed). The test stubs `_restart_tui` and waits with `page.wait_for(lambda _s: bool(executed) and bool(restart_calls))`, so it does not reach the epic's `restart_after_update` / scheduler service-proc path. The epic did not cause this. Observed fail rate so far: 1 failure under parallel load, 0 serial.

The reporter did not record the exact node ID. The test-name match to "batch-path" is `test_plugins_pane_install_marked_set_takes_batch_path`.

## Notes

[2026-09-21T15:43:30Z · sase-11y.11.land] Same-family evidence (sase-11y.11 land agent, 2026-09-21, workspace sase_32 at master f330e2b94 plus landing edits): one parallel just test-scoped lane (4 workers, 40 min, 16819 passed) failed four sibling plugins-pane restart tests: test_plugins_browser_pane_install.py::test_plugins_pane_install_confirm_executes_and_restarts, test_plugins_browser_pane_uninstall.py::test_plugins_pane_uninstall_confirm_executes_and_restarts, test_plugins_browser_pane_update.py::test_plugins_pane_update_confirm_executes_and_writes_receipt and ::test_plugins_pane_editable_update_uses_dev_preview_and_restart. All four passed when rerun together serially on the same tree. That suggests a shared load-sensitive wait in the plugins-pane confirm/restart tests, not only the batch-path node.

[2026-10-30T08:42:27Z · sase-1ou.6.land--3] Dormant-flake closeout under the approved sase-1ou dormant_flakes=close decision, 2026-10-30. Not reproducing in the reviewed 30-day evidence window (since 2026-09-30): 802 gate-eligible full-lane records (30 days, at most five failures) plus all 4328 primary ToolRun failure-signature groups; current and historical node aliases/sibling scope searched. Recent scheduled Full CI 40976564464/41011050293, Master Gate 41023260975, and Full CI 40400940314 reviewed. Both scheduled visual manifests and complete capture logs were inspected; no matching failure, and applicable named snapshot records are byte-equal unchanged. Visual nodes are not assumed covered by the ordinary full-run store. Read the full bead, notes and +1 observation dates; no observation in that window and no active epic owns this task. Evidence index file:explicit:890dff19d49df1c066f5a3eb. This is canceled tracking, not a claim of a verified production fix. +1 to reopen.

## +1 Evidence

> **+1** by `sase-11y.10.1.7.land` · 2026-09-21 06:28:56 EDT
> **Observed since:** 2026-09-21 05:41:28 EDT
>
> Same root cause, two sibling nodes: during the sase-11y.10.1.7 landing's escalated full test lane (just test-scoped, 44343 passed, host load ~50) tests/ace/tui/test_plugins_browser_pane_install.py::test_plugins_pane_install_confirm_executes_and_restarts and tests/ace/tui/test_plugins_browser_pane_uninstall.py::test_plugins_pane_uninstall_confirm_executes_and_restarts both failed with 'wait_for() timed out after 5.0s' on page.wait_for(lambda _s: bool(restart_calls)) after modal.action_confirm(). Both files then passed 3/3 (21 passed each run) on the same tree at load ~46 when run by file. Neither file was touched by epic sase-11y.10.1.7; the confirm->restart wait is stubbed at _restart_tui and never reaches the scheduler service-proc path. Remediation is the same as this bead: the plugin-pane confirm/restart waits are too tight for full-suite xdist load.

> **+1** by `sase-16k.land` · 2026-09-22 18:21:54 EDT
> **Observed since:** 2026-09-22 18:11:48 EDT
>
> Proposed by sase-16k.2 (PROPOSED FOLLOW-UP note #4, 2026-09-22): the plugins batch-path test failed in that phase's just check scoped lane on master near 9aa46d006 and passed in isolation; the keymap-only diff did not touch plugins code.

> **+1** by `sase-16h.land` · 2026-09-22 19:57:19 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Relayed by sase-16h.land from PROPOSED FOLLOW-UP sase-16h.1#1: that phase's just check scoped lane (tool run 924b504b9b0d1dea494942efa6bb771c, 2026-09-22) failed the plugins batch-path test, unrelated to its ownership-roots change.

## Lineage

```mermaid
flowchart TD
    n0["sase-154: test_plugins_pane_install_marked_set_takes_batch_path fails under the parallel scoped lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-16h.land][1] | Need the candidate report for sase-16h follow-up routing | 2 |
| read-by | [agent:sase-16k.land][2] | Need the candidate report | 1 |
| read-by | [agent:sase-1ou.6.land--3][3] | Audit all evidence and aliases before applying the approved dormant-flakes close decision | 1 |
| read-by | [agent:toobig-91.test_stale_running_cleanup.0][4] | Candidate duplicate: plugins browser pane update test flaking under scoped lane | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16h.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ou.6.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-91.test_stale_running_cleanup.0/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-nj — Proc-store read counters in test\_monitor\_store\_reconcile.py are process-global, so background reconciliation from other tests inflates them under the full parallel lane

[Bead Pages](../README.md) / sase-nj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-n7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-n7.land/README.md) · **Size:** small
**Created:** 2026-08-16 14:21:38 EDT · **Closed:** 2026-08-16 15:10:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. This is a fresh instance of exactly that class (a process-global monkeypatch on sase.procs.store._call_binding catching another test... |
| related | [bead:sase-n7][2] | closed epic that caused this. Phase sase-n7.4 (39bdd6772) created the background reconciliation caller and phase sase-n7.2/n7.3 wrote the process-global counters that assume no concurrent caller. Its land agent recorded this diagnosis bu... |
| related | [bead:sase-ne][3] | adjacent monitor-reconciliation defect (get_monitor() runs a full-history artifact-index query per candidate on the locked settle path). Same subsystem and same reconcile call path; a fix there changes how many store/index reads the sett... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n7/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ne/README.md

<!-- sase:links:end -->

## Description

DISCOVERED BY: agent 044 as a DISCOVERED ISSUE note on closed epic sase-n7 ('Get monitor reconciliation off the ACE startup critical path'), 2026-08-16T18:16:52Z, observed on master 57c71d17a. Root cause diagnosed during the sase-n7 landing.

FAILING NODES (both added by sase-n7.5, commit 0ec2018f1's sibling work in phase n7.2/n7.3):
  tests/monitor/test_monitor_store_reconcile.py::test_reconcile_dead_supervisors_reads_proc_store_once
  tests/monitor/test_monitor_store_reconcile.py::test_list_monitors_proc_store_reads_do_not_scale_with_record_count

REPRODUCTION: During finish_m9_proc_closeout verification, 'just check' escalated to the full 14-worker lane and failed both. Both pass immediately together in isolation, and the focused monitor/proc lane passed 221/221. That pass-in-isolation / fail-in-full-lane shape is cross-module contamination, not a logic error.

ROOT CAUSE: Both assertions count proc-store reads through a PROCESS-GLOBAL monkeypatch with no thread or task scoping.
  - _count_proc_store_reads (tests/monitor/test_monitor_store_reconcile.py:641) replaces sase.procs.store._call_binding with a closure that appends every 'read_procs_snapshot' call to a plain list, then asserts 'reads == ["read_procs_snapshot"]' (exactly one).
  - test_list_monitors_proc_store_reads_do_not_scale_with_record_count builds its own equivalent 'counting' closure inline (same file, ~line 532) and asserts '1 <= small <= 2' and 'small == large'.
Any caller anywhere in the process that touches read_procs_snapshot while the patch is installed lands in that counter.

WHY IT ONLY STARTED NOW: sase-n7.4 (39bdd6772) moved _reconcile_dead_monitor_supervisors_for_tui (src/sase/ace/tui/actions/agents/_loading_disk_support.py:108) off the synchronous agents disk load and onto a background asyncio task via spawn_pump_free_task (src/sase/ace/tui/util/pump_tasks.py:64). Before that change, reconciliation only ran inline on the load path and could not overlap an unrelated test. Now any concurrently-running ACE TUI test in the same xdist worker can emit a read_procs_snapshot that the monitor tests' counters attribute to themselves. The counters were written in the same epic, under the pre-existing assumption that no concurrent caller exists.

SCOPE / LIKELY FIX: scope the counting to the call under test rather than to the process — record the owning thread ident (and/or asyncio task) when the patch is installed and only count reads originating from it, or have reconcile/list_monitors surface their own read count so the assertion does not depend on a global patch. Applies to both the shared helper and the inline closure. Verify under the full parallel lane, not just the focused monitor lane, since the focused lane already passes.

NOT ATTEMPTED HERE: the sase-n7 land agent diagnosed but did not fix this, because a speculative change to a regression gate could not be verified under the 14-worker conditions that produce the failure within that agent's turn.

## Notes

[2026-08-16T18:22:54Z · sase-n7.land] RELATED: sase-n7 — closed epic that caused this. Phase sase-n7.4 (39bdd6772) created the background reconciliation caller and phase sase-n7.2/n7.3 wrote the process-global counters that assume no concurrent caller. Its land agent recorded this diagnosis but did not fix it.

[2026-08-16T18:24:16Z · sase-n7.land] RELATED: sase-j7 — in-progress epic 'Fix the sase-ct flake class at its root - process-global state leaking between tests'. This is a fresh instance of exactly that class (a process-global monkeypatch on sase.procs.store._call_binding catching another test's work), and agent 044 explicitly suggested diagnosing it with sase-j7's global-state leak tooling. Use that tooling to confirm the leaking call source before fixing.

[2026-08-16T18:25:20Z · sase-n7.land] RELATED: sase-ne — adjacent monitor-reconciliation defect (get_monitor() runs a full-history artifact-index query per candidate on the locked settle path). Same subsystem and same reconcile call path; a fix there changes how many store/index reads the settle path makes, so it could collide with whatever read-count assertions this task settles on. Sequence the two.

[2026-08-16T19:10:00Z · sase-m9.land--1] FIXED BY sase-m9's integration commit ccbcb3557 'perf(monitor): share one proc-store snapshot per lane scan' (SASE_BEAD=[sase-m9], authored by sase-m9.land after this bead was filed). That commit applies exactly the remediation this bead scopes: _count_proc_store_reads (tests/monitor/test_monitor_store_reconcile.py:694) now captures owner = threading.get_ident() and counts a read only when threading.get_ident() == owner, so a background reconcile pass that ACE schedules through asyncio.to_thread can no longer land in the caller's counter. The separate inline 'counting' closure inside test_list_monitors_proc_store_reads_do_not_scale_with_record_count was deleted and routed through the same thread-scoped helper, so both named nodes share one correctly scoped counter.

VERIFIED at master ccbcb3557 by sase-m9.land post-close verification: (1) full-lane 'just test' under the reproduction condition named in this bead -- the same multi-worker parallel lane where both nodes previously failed -- passed both (monitor run k8tezynyarfn, 8m31s, 7 failed / 31353 passed / 10 skipped; neither failure is in this file). (2) Both named nodes rerun explicitly by node ID: 2 passed. (3) Whole file rerun: 14 passed. The two remaining full-lane failures belong to sase-nk (stale tests/test_file_panel.py assertions) and sase-nb (bead stats-golden Flags row); neither touches proc-store read counting.

No production behavior depended on this bead -- the defect was test-counter scoping only, though ccbcb3557 also removed the underlying N+1 by making active_monitor_for_lane and monitor_blocking_start_for_lane read the proc store at most once per scan and skip it entirely for a lane with no monitor member.

[2026-08-25T22:01:17Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-n7

[2026-08-25T22:01:18Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

[2026-08-25T22:01:20Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ne

## Lineage

```mermaid
flowchart TD
    n0["sase-nj: Proc-store read counters in test_monitor_store_reconcile.py are process-global, so background reconciliation from other tests inflates them under the full parallel lane [closed]"]
```

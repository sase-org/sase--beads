# Bead: sase-nd — Flaky test\_run\_supervisor\_idle\_timeout\_fires\_after\_output\_stalls exceeds 5s no-hang bound

[Bead Pages](../README.md) / sase-nd

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03w](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03w.md) · **Size:** large
**Created:** 2026-08-16 13:00:39 EDT · **Closed:** 2026-08-17 05:28:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1o2][1] | Same monitor timeout test module; this report is a chatty-child failure, while sase-nd concerns a different wall-clock no-hang bound. |
| related | [bead:sase-lk][2] | closed after a BoundedLogPipe.close() join-timeout fix for three other tests/monitor/test_monitor_supervise.py nodes (term_ignoring_chatty_child, times_out_after_partial_line, completes_when_grandchild_holds_stdout). Same file and same 5... |
| related | [bead:sase-nz][3] | sibling narrow full-lane flake task (test_run_supervisor_idle_timeout_fires_after_output_stalls). Both were surfaced together by the same selection-health gate run while landing epic sase-ns.6; not the same defect. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1o2/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nz/README.md

<!-- sase:links:end -->

## Description

tests/monitor/test_monitor_supervise.py::test_run_supervisor_idle_timeout_fires_after_output_stalls failed under an escalated full just check (workspace sase_19, 2026-08-16, 6 xdist workers, 31161 items) with:

  assert 5.825556540999969 < 5.0
  at `assert elapsed < _NO_HANG_TIMEOUT`

The supervisor DID fire the idle timeout (`exit_status == 1` passed). The child is `sh -c 'echo started; sleep 30'` with `idle_timeout_seconds=0.2` and `timeout_seconds=30.0`. Under a contended full parallel lane the whole `run_supervisor()` call took 5.83s against `_NO_HANG_TIMEOUT = 5.0`.

This session did not touch monitor supervision or that test file — it only added reserved `lease(...)` RUNNING-field labels. Isolated rerun of the session's own tests passed (38 passed).

SCOPE: reproduce under a contended full parallel lane. The idle-timeout contract itself held; the flake is the 5.0s wall-clock bound around a 0.2s idle timeout. Related but not the same defect as closed sase-lk (different nodes whose pipe does not EOF promptly).

## Notes

[2026-08-16T17:02:52Z · 03w] RELATED: sase-lk — closed after a BoundedLogPipe.close() join-timeout fix for three other tests/monitor/test_monitor_supervise.py nodes (term_ignoring_chatty_child, times_out_after_partial_line, completes_when_grandchild_holds_stdout). Same file and same 5.0s _NO_HANG_TIMEOUT bound, but this bead is a different node (idle_timeout_fires_after_output_stalls) whose idle-timeout contract held and only the wall-clock bound failed under load.

[2026-08-17T09:28:35Z · sase-ns.6.6.land] Fixed by epic sase-ns.6.6 phase sase-ns.6.6.4 (commit f9ab15d9c). The reported symptom was 'assert 5.825 < 5.0' on an in-process wall-clock bound around a 0.2s idle timeout: the bound was measuring the xdist worker's own scheduler starvation, not supervisor responsiveness. The test now runs the supervisor via subprocess.run([sys.executable, -m sase.monitor.supervise, ...], timeout=_NO_HANG_TIMEOUT) in _run_supervisor_subprocess, so the 5.0s no-hang guard is enforced against a child that the parent's GIL contention cannot stall, and a genuine hang still fails (subprocess.TimeoutExpired -> pytest.fail with captured stdout/stderr). The idle-timeout contract is intact and stronger: returncode == 1 plus monitor_state == timeout, monitor_timeout_kind == idle, monitor_timeout_message == 'no output for 0.2s' in both agent_meta.json and done.json, plus a new assertion that live_reply.md captured the child's 'started' output. No production code changed and the approval trigger did not fire -- the bound was reformulated, not weakened. Full-lane evidence: monitored just check-full 92836jkgezbw on HEAD f9ab15d9c reached the full pytest lane without this node failing, and a later full run (swk45sjycf4e, 31845 passed) did not name it either. Land agent retired the node's 3 pre-fix records (newest 2026-08-17T01:20:25Z, all predating the fix) with a # fixed-at: 2026-08-17T08:41:25Z entry in commit cf7eeee03; just selection-health --fail-on-new-flake no longer names it.

[2026-08-25T22:01:07Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-lk

## +1 Evidence

> **+1** by `toobig-2w.split_file.tests.ace.tui.test_agent_completion.0` · 2026-08-16 21:23:11 EDT
> **Observed since:** 2026-08-16 21:02:22 EDT
>
> Independent recurrence on 2026-08-16: a 13-worker full just check triggered by an unrelated test-file split failed test_run_supervisor_idle_timeout_fires_after_output_stalls; the immediate isolated rerun passed. This session touches only tests/ace/tui/test_agent_completion*.py.

> **+1** by `sase-ns.6.land` · 2026-08-16 22:00:14 EDT
> **Observed since:** 2026-08-16 21:49:18 EDT
>
> Independent observation while landing epic sase-ns.6 at HEAD 6000a54a1 (workspace sase_14, 2026-08-17): 'just selection-health --fail-on-new-flake' still names tests/monitor/test_monitor_supervise.py::test_run_supervisor_idle_timeout_fires_after_output_stalls as a reproducible flake above tests/reproducible_flake_baseline.txt, after the epic retired the nine sase-nv config nodes and the sase-md config-center node. The durable store's failure records for this node come from distinct workspaces with disjoint changed-file sets, which is exactly the evidence shape the gate requires, so it is not a single-run blip. Proposed as a PROPOSED FOLLOW-UP by phase sase-ns.6.1; this bead already covers it, so no new task was created.

## Lineage

```mermaid
flowchart TD
    n0["sase-nd: Flaky test_run_supervisor_idle_timeout_fires_after_output_stalls exceeds 5s no-hang bound [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:13o--4][1] | Distinguish the prior idle-timeout no-hang flake from the chatty-child false timeout | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.13o.md

<!-- sase:referenced-by:end -->

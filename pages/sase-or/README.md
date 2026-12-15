# Bead: sase-or — Replace the remaining multiprocessing-fork and os.fork sites in the test suite with in-process seams

[Bead Pages](../README.md) / sase-or

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ns.6.6.6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ns.6.6.6.land/README.md) · **Size:** large
**Created:** 2026-08-17 13:51:53 EDT · **Closed:** 2026-08-24 13:27:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | in-progress epic owning process-global state leaking between tests. Adjacent but not the same mechanism: this is fork-after-threads inheritance, not a leaked module global. That epic's leak detector (tests/_global_state_leak_detector.py)... |
| related | [bead:sase-nz][2] | the sibling node this hazard already broke (test_headless_epic_approval_submits_while_inflight_launch_holds_anchor). Closed as done by epic sase-ns.6.6 phase sase-ns.6.6.5; its fix commit b6246f1cf carries the _foreign_epic_launch_lock_h... |
| related | [bead:sase-o5][3] | the single-file predecessor of this task (tests/test_sdd_git_contention.py). Worked as phase sase-ns.6.6.6.4 of epic sase-ns.6.6.6; its landed diff is the nearest model for the thread-worker shape and is worth reading before starting. |
| related | [bead:sase-qk][4] | 'Replace the remaining multiprocessing-fork and os.fork sites in the test suite with in-process seams'. This test is one of the os.fork sites that bead would sweep, but the two defects are different and either can be fixed without the ot... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nz/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o5/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qk/README.md

<!-- sase:links:end -->

## Description

Forking from a multi-threaded process inherits only the calling thread, so any lock or buffer another thread held at fork time is inherited in an indeterminate state. Under xdist every worker carries a live execnet receiver thread, so every fork in a test is a fork-after-threads hazard.

This is proven twice, not theoretical. It was the root cause of tests/test_plan_approval_actions.py::test_headless_epic_approval_submits_while_inflight_launch_holds_anchor (bead sase-nz), which accumulated 12 full-run failure records across six workspaces and twelve heads between 2026-08-06 and 2026-08-17 before b6246f1cf replaced the fork with an in-process flock holder. Task sase-o5 then removed the four fork sites in tests/test_sdd_git_contention.py the same way (epic sase-ns.6.6.6 phase sase-ns.6.6.6.4).

DISCOVERED BY: epic sase-ns.6.6.6 phase sase-ns.6.6.6.4, which recorded this as a PROPOSED FOLLOW-UP rather than widening its own scope. Re-verified on master 5e58fb1c8 by the epic's land agent:

  $ grep -rln 'get_context("fork")|os\\.fork\\(\\)' tests/
  tests/test_prompt_artifact_staging.py
  tests/test_procs_supervisor.py
  tests/logs/test_run_log.py
  tests/monitor/test_monitor_proc_facade.py
  tests/agents_sync/test_publication_outbox.py

(tests/test_sdd_git_contention.py no longer matches; a docstring in it names the retired pattern in prose.)

SCOPE: replace each site with an in-process seam that still exercises genuine contention, following the two model fixes:

- tests/test_plan_approval_actions.py::_foreign_epic_launch_lock_holder (b6246f1cf) -- a contextmanager that takes the same flock on the real lock path, writes the same holder-identity JSON production writes, and self-checks that a second open() is refused with BlockingIOError before yielding.
- tests/test_sdd_git_contention.py::_ForeignEpicLaunchLockWorker -- a thread worker that runs the production lock helper inside a fresh contextvars.Context, so the ContextVar re-entrancy guard does not short-circuit the real flock wait, and re-raises the worker's assertion instead of flattening it into an exit code.

Preserve exactly what each test asserts. These tests exist to prove real contention or real process behavior, so a replacement that only pretends to contend would silently retire their value. Some sites may genuinely need a separate process -- spawn-based multiprocessing, or subprocess, is a legitimate answer where the test is really about process boundaries (spawn does not inherit threads and is not this hazard). Where an in-process seam cannot express what a site needs, say so in the bead note rather than weakening the assertion.

VERIFICATION: no 'fork' multiprocessing context or os.fork() call remains in tests/ outside prose; each touched file passes serially, under just test-contention with SASE_CONTENTION_REPEAT=3, and in a full parallel lane; just install && just check green.

## Notes

[2026-08-17T17:52:15Z · sase-ns.6.6.6.land] RELATED: sase-o5 — the single-file predecessor of this task (tests/test_sdd_git_contention.py). Worked as phase sase-ns.6.6.6.4 of epic sase-ns.6.6.6; its landed diff is the nearest model for the thread-worker shape and is worth reading before starting.

[2026-08-17T17:52:30Z · sase-ns.6.6.6.land] RELATED: sase-nz — the sibling node this hazard already broke (test_headless_epic_approval_submits_while_inflight_launch_holds_anchor). Closed as done by epic sase-ns.6.6 phase sase-ns.6.6.5; its fix commit b6246f1cf carries the _foreign_epic_launch_lock_holder contextmanager seam.

[2026-08-17T17:52:46Z · sase-ns.6.6.6.land] RELATED: sase-j7 — in-progress epic owning process-global state leaking between tests. Adjacent but not the same mechanism: this is fork-after-threads inheritance, not a leaked module global. That epic's leak detector (tests/_global_state_leak_detector.py) does not instrument interpreter thread count at fork time, which is already recorded as a DISCOVERED ISSUE note on sase-j7.

[2026-08-25T22:03:05Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-o5

[2026-08-25T22:03:06Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nz

[2026-08-25T22:03:08Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j7

## Lineage

```mermaid
flowchart TD
    n0["sase-or: Replace the remaining multiprocessing-fork and os.fork sites in the test suite with in-process seams [closed]"]
```

# Bead: sase-mb — CI flake: large publication-queue backlog exceeds 1.0s wall-clock bound

[Bead Pages](../README.md) / sase-mb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-m4.land--a](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m4.land.md) · **Size:** large
**Created:** 2026-08-15 05:18:06 EDT · **Closed:** 2026-08-16 00:15:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | retired umbrella; its close reason forbids +1 and requires a narrow node-specific task. This bead is that record for test_large_backlog_builds_one_inventory_and_publishes_each_hood_once, which sase-h8.10.5.3 previously tallied as a 1/3 c... |
| related | [bead:sase-h8.10.5.3][2] | 2026-08-08 combined-tree just test-contention recorded this exact node failing 1/3; no new task was filed then because it was treated as an sase-ct duplicate. |
| related | [bead:sase-j0][3] | the same scheduled CI run 31870783076 also failed test (3.13) only at the post-pytest test-cost budget gate. Distinct failure mode (suite cost budgets vs this node's 1.0s drain bound). |
| related | [bead:sase-mh][4] | current ready task covers a CI wall-clock bound on large publication-queue draining; this task is about a live finalizer stall after the push, in the same publication area but with a different user-visible failure and stack. |
| related | [bead:sase-xo][5] | Both are agents-sync publication-drain flakes that fail only in broad/load-sensitive runs and pass in isolation; sase-mb covered a different closed wall-clock backlog node. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-h8/sase-h8.10.5.3.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j0/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mh/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-xo/README.md

<!-- sase:links:end -->

## Description

REPRODUCTION: Scheduled master CI run 31870783076 (https://github.com/sase-org/sase/actions/runs/31870783076) for d19d08641246a2b0f9276fded07d93004815d640 failed job test (3.12) (job 94979384829) with exactly one node after 30157 passed / 56 skipped:

  tests/agents_sync/test_commit_publication_queue.py::test_large_backlog_builds_one_inventory_and_publishes_each_hood_once
  AssertionError: assert 1.5754990230000203 < 1.0
  at tests/agents_sync/test_commit_publication_queue.py:249

The same SHA's earlier push CI run 31861402259 had test (3.12) green, so this is load-sensitive rather than a deterministic break on that tip. Functional assertions in the failing node passed: result.error is None, drained == 2000, one integrate call, one inventory build, one publish per hood, 500-key updates, and the acknowledge set. Only the extra wall-clock guard `assert elapsed < 1.0` around `_publish_queued_locked` failed.

WHY IT MATTERS: this is now a required default-branch CI job failure, not only a local contention tally. sase-h8.10.5.3 already recorded this exact node as a 1/3 just test-contention flake (2026-08-08) and routed it to retired umbrella sase-ct / sase-h8. sase-ct's close reason forbids +1 and requires a narrow task.

SCOPE: decide whether `_publish_queued_locked` genuinely got slower on a 2000-item / 4-hood backlog, or whether the 1.0s perf_counter bound is too tight for GitHub Actions / contended hosts. Do not delete the performance contract. Prefer a contention-independent check (call counts already asserted in the test) or a bound calibrated from recorded CI/history, and keep a regression tripwire. Not attributable to stabilization commit 5601920c9 (ancestor; Python 3.12 passed on the same SHA's push run). Not a process-global leak for epic sase-j7.

VERIFY: the node stays green in isolation and under just test-contention, and a loaded CI-shaped run no longer fails only that wall-clock assert.

RELATED: sase-ct (retired umbrella; do not +1), sase-h8.10.5.3 (prior 1/3 contention tally), sase-j0 (separate 3.13 post-pytest cost-gate redness on the same scheduled run).

## Notes

[2026-08-15T09:18:34Z · sase-m4.land--a] RELATED: sase-ct — retired umbrella; its close reason forbids +1 and requires a narrow node-specific task. This bead is that record for test_large_backlog_builds_one_inventory_and_publishes_each_hood_once, which sase-h8.10.5.3 previously tallied as a 1/3 contention flake and routed to sase-ct/sase-h8.

[2026-08-15T09:18:51Z · sase-m4.land--a] RELATED: sase-h8.10.5.3 — 2026-08-08 combined-tree just test-contention recorded this exact node failing 1/3; no new task was filed then because it was treated as an sase-ct duplicate.

[2026-08-15T09:19:03Z · sase-m4.land--a] RELATED: sase-j0 — the same scheduled CI run 31870783076 also failed test (3.13) only at the post-pytest test-cost budget gate. Distinct failure mode (suite cost budgets vs this node's 1.0s drain bound).

[2026-08-16T01:21:56Z · sase-mi.5] IMPLEMENTATION NOTE: Replaced the single-sample elapsed < 1.0 wall-clock assertion in tests/agents_sync/test_commit_publication_queue.py with deterministic operation bounds for the 2,000-request backlog: one queue snapshot, two cleanup passes, one pull, one commit check, one ahead check, one integration, one inventory build, one publish per hood, four 500-key update groups, and one all-request acknowledgment batch. Verified exact node 4 total passes, contention lane 3/3 with no failed nodes, tests/agents_sync 281 passed, and escalated full pytest 30613 passed / 11 skipped. just check still stops at unrelated Symvision private-import lint failures outside this test-only diff.

[2026-08-16T03:51:16Z · sase-mi.7] CLOSEOUT sase-mi.7: large publication backlog contract remains deterministic-operation based in tests/agents_sync/test_commit_publication_queue.py. Verified full agents-sync suite plus commit-finalizer publication coverage (287 passed) and just test-contention on test_large_backlog_builds_one_inventory_and_publishes_each_hood_once passed 3/3 with zero failed nodes; old single-sample wall-clock flake is no longer the gate.

[2026-08-16T04:15:28Z · sase-mi.land] Fixed by epic sase-mi phase 5 (commit 51ac2c683). The brittle single-sample 'assert elapsed < 1.0' around _publish_queued_locked in tests/agents_sync/test_commit_publication_queue.py::test_large_backlog_builds_one_inventory_and_publishes_each_hood_once is replaced with deterministic operation-count bounds, so the tripwire is contention-independent instead of removed. The functional scaling contract is intact and now asserted explicitly: the 2,000-request / 4-hood workload is unchanged, and the test still pins one outbox listing, one integration, one inventory build, one publish per hood, one payload-clean pair, one pull, one commit check, one ahead check, grouped 500-key updates, and one acknowledgement of every request. A real per-request or per-hood regression still trips those counts; a loaded CI host or a contended local lane no longer fails the node on scheduler delay alone. Verified by the landing agent at HEAD daf933aa5: the exact node plus the whole tests/agents_sync suite are green in a 381-test focused batch; phase evidence additionally recorded just test-contention 3/3 with no failed nodes and an escalated full pytest lane (30613 passed / 11 skipped).

[2026-08-25T22:00:32Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

[2026-08-25T22:00:33Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-h8.10.5.3

[2026-08-25T22:00:35Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j0

## +1 Evidence

> **+1** by `sase-mc.5.land` · 2026-08-15 18:28:37 EDT
> **Observed since:** 2026-08-15 18:14:33 EDT
>
> Proposing bead sase-mc.5.2 independently observed tests/agents_sync/test_commit_publication_queue.py::test_large_backlog_builds_one_inventory_and_publishes_each_hood_once fail in monitored full verification zwa0sbh0xh0e, then pass immediately in a focused rerun. The provider-disable epic does not touch publication-queue code; this corroborates the same load-sensitive 1.0s wall-clock-bound defect.

## References

- file:explicit:0167861ff66ce13da5a5a282

## Lineage

```mermaid
flowchart TD
    n0["sase-mb: CI flake: large publication-queue backlog exceeds 1.0s wall-clock bound [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1kx.3][1] | Check whether this existing task covers the failing publication-drain test | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1kx.3/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-n6 — test\_child\_is\_exempt\_while\_repeat\_roots\_stay\_capped times out under the full parallel lane

[Bead Pages](../README.md) / sase-n6

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.03b--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.03b.md) · **Size:** large
**Created:** 2026-08-16 10:40:50 EDT

## Previously Closed

> ↺ Closed 2026-10-27T13:03:08Z · canceled
>
> not reproducing in 1,071 full-lane runs over 30 days; +1 to reopen
>
> Reopened 2026-11-19T20:05:37Z by a +1 from @sase-1tc.5.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u0][1] | Sibling runner-slot timeout; do not assume a shared cause until investigated |
| related | [bead:sase-1u1][2] | Sibling runner-slot timeout with distinct child-exemption contract |
| related | [bead:sase-v0][3] | Sibling runner-slots e2e flake in the same file, but a different node and assertion path. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u0/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u1/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-v0/README.md

<!-- sase:links:end -->

## Description

tests/fakey/test_runner_slots_e2e.py::test_child_is_exempt_while_repeat_roots_stay_capped failed on worker gw11 during monitored just check-full xbfsm7s2nb5e (2026-08-16, tree 30c9ba23b plus uncommitted proc_ownership_closeout remediations that do not touch fakey or runner-slot e2e). harness.join_all([child, repeats[1]]) raised AssertionError: agent parent.child failed: CalledProcessError(124, ['.venv/bin/fakey', '--model', 'fakey-large']). Exit 124 is the harness timeout. Call duration on the failing full-lane node was 25.87s.

Isolation: the exact node passed in 0.55s as part of a 5/5 -p no:randomly bundle immediately after the full-lane failure. No existing task bead names this node (searched test_child_is_exempt, runner_slots, fakey, CalledProcessError 124). This is not the sase-ct ACE TUI class and is not the sase-mv config-cache leak (different worker, different subsystem).

Scope: determine whether parent.child hung waiting for a runner slot under full-suite CPU/process pressure, whether the 124 timeout is just too tight for a loaded 14-worker lane, or whether a slot-accounting race lets the exempt child stall. Re-measure with just test-contention on tests/fakey/test_runner_slots_e2e.py and the exact node; do not treat a green file-scoped contention run as sufficient if the defect only appears in the whole-suite lane.

Not caused by proc_ownership_closeout.

## Notes

[2026-10-27T13:03:08Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_child_is_exempt_while_repeat_roots_stay_capped has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## +1 Evidence

> **+1** by `toobig-4h.init.0--3` · 2026-08-27 12:56:50 EDT
> **Observed since:** 2026-08-27 12:51:54 EDT
>
> Reproduced 2026-08-27 while verifying an unrelated modals/tui file-split task's just check-full run (worker/tree ~a646bdaf6, HEAD includes 'fix(agent): guard runner slots against pid recycling'): tests/fakey/test_runner_slots_e2e.py::test_child_is_exempt_while_repeat_roots_stay_capped failed in the full-suite check-full run, then passed in 0.55s when rerun in isolation alongside its sibling test_fakey_agents_respect_cap_and_release_in_fifo_order. Matches this bead's documented pass-in-isolation/fail-under-full-lane shape exactly; not caused by the modals split (confirmed by stashing that diff).

> **+1** by `sase-ud.13.1.3.1.1--2` · 2026-08-28 08:53:26 EDT
> **Observed since:** 2026-08-28 08:45:11 EDT
>
> Proposing phase sase-ud.13.1.3.1.1 note 1 independently observed test_child_is_exempt_while_repeat_roots_stay_capped fail in the parallel just check lane on master a646bdaf6 and pass in isolation on the unchanged tree. The node passes in the current focused runner-slots rerun; this records the matching historical fail-then-pass evidence.

> **+1** by `sase-1tc.5.1.land` · 2026-11-19 15:05:37 EST
> **Observed since:** 2026-11-19 14:56:34 EST
>
> Post-close recurrence reported by sase-1tc.5.1.2 proposal #5 and independently audited by the lander in retained check 203b10da45bc5567b16d396fbb323c64 at c756511c11 plus owner-projection-only changes: test_child_is_exempt_while_repeat_roots_stay_capped timed out waiting for repeat-3 to park; parent and parent.child each had fakey CalledProcessError(124). Phase notes #2/#6 report an isolated pass on the unchanged tree. One observed broad-lane failure and one reported isolated pass; long-run rate unknown. Same runner-slot timeout class as this task, with no owner suggestion in triage; observation is after the 2026-10-27 dormant-flake close. No causal link to the owner-projection changes or evidence tying it to an active epic.
> Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.
>
> **References:** file:explicit:d35dea9eedbf5dc21c83df1d

## References

- file:explicit:c336e6b753af7be80078a3ea
- file:explicit:d35dea9eedbf5dc21c83df1d

## Lineage

```mermaid
flowchart TD
    n0["sase-n6: test_child_is_exempt_while_repeat_roots_stay_capped times out under the full parallel lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tc.5.1.land][1] | Need causally related active scopes and runner-slot flake duplicate status | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md

<!-- sase:referenced-by:end -->

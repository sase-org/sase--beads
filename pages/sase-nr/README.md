# Bead: sase-nr — just check can fail after every selected test passes when the pytest-current tmpdir symlink disappears during xdist cleanup

[Bead Pages](../README.md) / sase-nr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-na.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-na.land/README.md) · **Size:** large
**Created:** 2026-08-16 16:58:42 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-26T02:05:31Z by a +1 from @sase-17m.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ft][1] | 'Share the import-graph cache host-locally across ephemeral workspaces' touches .pytest_cache layout across the same ephemeral sase_<N> workspaces, so whoever works this should check whether cross-workspace sharing of pytest state widens... |
| related | [bead:sase-j0][2] | 'just check-full is red on master' is the other standing whole-gate failure; keep the two separate, since that one is a budget overrun with named failing nodes and this one is a teardown failure after a green test report. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ft/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j0/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-na.1--1 (epic sase-na, plan 202608/word_completion_ranking.md) as a PROPOSED FOLLOW-UP, and carried forward here by sase-na.land because it is unrelated to that epic's word-ranking work.

Reported symptom: 'just check' can exit non-zero after its scoped pytest lane has already reported that every selected test passed. The reporter attributed this to a race in pytest's tmpdir cleanup that runs after xdist workers finish, where the 'pytest-current' symlink under the base temp directory is removed by one process while another is still resolving it, so the run fails during teardown rather than on any test assertion.

Honest state of the evidence: the original note is the only observation. sase-na.land did not reproduce it while landing the epic on master eba0eab73 in workspace sase_12 -- 'just test-scoped' passed 1493 tests cleanly, and several targeted pytest runs over tests/history, tests/ace/tui/widgets, and tests/ace/tui completed without a teardown failure. So this is an intermittent race whose trigger conditions are not yet characterized, not a deterministic defect. The sizing reflects that: the root cause is genuinely unknown and the first real work is reproducing it under load.

Impact if real: a spurious red on the mandatory pre-reply gate is expensive, because the failure appears after a fully green test report and gives an agent no failing node to act on, so the natural response is to rerun the whole gate.

Scope: reproduce the teardown failure (most likely under repeated parallel 'just check' / 'just test-scoped' runs, possibly with concurrent runs from sibling workspaces sharing a base temp directory), capture the actual traceback and exit path, then make the cleanup tolerate a concurrently removed 'pytest-current' link rather than failing the run. If it cannot be reproduced after a bounded effort, close with that finding recorded -- do not paper over it by suppressing teardown errors generally, which would hide real cleanup failures.

## Notes

[2026-08-16T20:59:51Z · sase-na.land] RELATED: sase-ft — 'Share the import-graph cache host-locally across ephemeral workspaces' touches .pytest_cache layout across the same ephemeral sase_<N> workspaces, so whoever works this should check whether cross-workspace sharing of pytest state widens or narrows the race window.

[2026-08-16T21:00:30Z · sase-na.land] RELATED: sase-j0 — 'just check-full is red on master' is the other standing whole-gate failure; keep the two separate, since that one is a budget overrun with named failing nodes and this one is a teardown failure after a green test report.

[2026-08-25T22:01:37Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ft

[2026-08-25T22:01:38Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j0

## +1 Evidence

> **+1** by `sase-17m.land` · 2026-09-25 22:05:31 EDT
> **Observed since:** 2026-09-25 20:00:25 EDT
>
> Recurred 2026-09-25 under sase tool run check ToolRun c6d5f40ed4db73e3a24e9460c0ee334d (full lane, master eba6b80d0 plus the sase-17m land diff). tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows failed with assert code == 0. Its nested child pytest passed its one test and then crashed in pytest_sessionfinish with FileNotFoundError: /var/tmp/sase-b9943262/pytest-of-bryan/pytest-current, the shared basetemp symlink removed by a concurrent session. It passes in isolation both with and without the land diff.

> **+1** by `sase-19f.6.4.land` · 2026-09-26 08:59:55 EDT
> **Observed since:** 2026-09-26 08:52:10 EDT
>
> Independent observation in phase sase-19f.6.1 note #1: tests/tool/test_nested_stage_recording.py::test_child_pytest_of_a_stageless_run_records_no_stage_rows failed in a full parallel just check lane, then passed serially and in a small -n 4 run on the unchanged tree. The original note did not retain a traceback, so confirm whether this recurrence used the same pytest-current symlink race before attributing root cause.

## Lineage

```mermaid
flowchart TD
    n0["sase-nr: just check can fail after every selected test passes when the pytest-current tmpdir symlink disappears during xdist cleanup [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need details of high-evidence product and CI candidate task beads for impact ranking | 1 |
| read-by | [agent:sase-19f.6.4.land][2] | Check whether the stageless test proposal duplicates an existing flake task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19f.6.4.land/README.md

<!-- sase:referenced-by:end -->

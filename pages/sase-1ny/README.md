# Bead: sase-1ny — test\_interruption\_kills\_process\_group\_with\_pipe\_holding\_descendant\[False\] reads descendant.pid before the grandchild can write it under a 50 ms timeout

[Bead Pages](../README.md) / sase-1ny

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1no.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1no.land.md) · **Size:** small
**Created:** 2026-10-24 09:20:10 EDT · **Closed:** 2026-11-17 11:03:09 EST

## Description

\## Flake report

- **Test:** `tests/sdd_store/test_sdd_git_streaming.py::test_interruption_kills_process_group_with_pipe_holding_descendant[False]`
- **Repro:** `just check (parallel lane)`

Proposed by phase sase-1no.6 (epic sase-1no, PROPOSED FOLLOW-UP note #1): during that phase's `just check` the `[False]` param failed once with `FileNotFoundError` on `descendant.pid`, then passed on rerun on an unchanged tree. Unrelated to the stranded-work epic, which never touches `sase.sdd`.

Likely root cause (from reading the test, triaged by the sase-1no land agent): in the `external_drain_alarm=False` case, `run_sdd_git(..., timeout=0.05)` can time out and kill the wrapper's process group before the grandchild `pipe-holder.py` interpreter has started and written `descendant.pid`. Python startup under a loaded parallel lane often exceeds 50 ms. Then `int(pid_file.read_text())` raises `FileNotFoundError` instead of proving the descendant was reaped. The wrapper already prints `child.pid` to stdout before it sleeps, so the test could read the pid from captured output, or wait for the pid file to exist before the timeout can fire.

Fail rate: 1 observed failure, then passed on rerun; observed in the parallel `just check` lane, not reproduced serially.

## Notes

[2026-11-03T16:16:26Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; recent Master Gate logs still show test_interruption_kills_process_group_with_pipe_holding_descendant failing. I will diagnose and fix or leave a proposed follow-up with evidence.

[2026-11-17T16:03:09Z · 1dg] Backlog triage: 26b50ca525 (2026-11-03) removed the external_drain_alarm parametrize (the [False] node no longer exists) and added the pid-file handshake for the kill half. Note: tests/reproducible_flake_baseline.txt still lists the deleted node under sase-1ny.

## +1 Evidence

> **+1** by `13o--3` · 2026-10-24 10:23:03 EDT
> **Observed since:** 2026-10-24 10:13:43 EDT
>
> Independent recurrence in monitor s5y9d6mrs0eg (2026-10-24), check ToolRun f828e8358ca62f99b9d51921556a45f2: test_interruption_kills_process_group_with_pipe_holding_descendant[False] failed at pid_file.read_text with FileNotFoundError for descendant.pid in the 14-worker suite. Triage labels KNOWN with witness 7c593d9817d9b64ace4c93325b5b44b2. Auto-questions implementation does not change SDD subprocess handling.
>
> **References:** file:monitor-retained-log:s5y9d6mrs0eg

> **+1** by `sase-1oh.5.1.land` · 2026-10-27 03:35:58 EDT
> **Observed since:** 2026-10-27 03:10:12 EDT
>
> Independent recurrence reported by sase-1oh.5.1.4 (PROPOSED FOLLOW-UP note #2 on that phase): test_interruption_kills_process_group_with_pipe_holding_descendant[False] failed once under the ~40-minute full-suite load in check ToolRun 30599690548f0ac8b508616ce02b6c12, then passed 5/5 in isolation. The sase-1oh.5.1 lander re-ran both params on current master f843bd8100 and they passed. The agents-sync epic never touches sase.sdd streaming.

## References

- file:monitor-retained-log:s5y9d6mrs0eg

## Lineage

```mermaid
flowchart TD
    n0["sase-1ny: test_interruption_kills_process_group_with_pipe_holding_descendant[False] reads descendant.pid before the grandchild can write it under a 50 ms timeout [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nn.8.4.3.2][1] | Need prior phase routing and owners for gate-test CI failures | 1 |
| read-by | [agent:sase-1ou.1][2] | verify open status and owned node for baseline entry | 1 |
| read-by | [agent:sase-1r2.3--3][3] | Verify TAKEN OVER note ownership before closing blocking-flakes phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nn.8.4.3.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1r2.3.md

<!-- sase:referenced-by:end -->

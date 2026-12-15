# Bead: sase-1rf — test\_streaming\_transfer\_succeeds\_while\_progress\_continues times out in the full lane but passes serially

[Bead Pages](../README.md) / sase-1rf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18y](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.18y/README.md) · **Size:** large
**Created:** 2026-11-05 18:00:19 EST

## Description

\## Flake report

- **Test:** `tests/sdd_store/test_sdd_git_streaming.py::test_streaming_transfer_succeeds_while_progress_continues`
- **Repro:** `sase tool run check`

Observed at HEAD 812ddbc3aed901f77385830432216598f8843e4c in ToolRun 9284154363a11646773177b11c5098b4: git operation test.clone stalled after 0.15s without progress. The full governed test lane ended 4 failed, 60208 passed, 18 skipped; the other failures have independent baseline witnesses. The exact node passed serially on the unchanged implementation tree (0.33s call), with no edits to the streaming test or implementation. Observed rate: one failure in one full-lane run, zero failures in one serial rerun. The test launches a Python child that flushes progress every 0.05s, with a 0.15s stall deadline; the underlying scheduler or state interaction is not yet established. Duplicate search and recent-task sweep found no report for this node; no causally related active epic found. Full failure and serial-pass evidence are attached.

## +1 Evidence

> **+1** by `sase-1rq.2.1.4.1.land` · 2026-11-07 23:37:37 EST
> **Observed since:** 2026-11-07 23:30:18 EST
>
> Relayed proposal from sase-1rq.2.1.4.1.3 note #4 and survival inventory .2 note #3: the same node failed with SddGitCommandTimeout in full contention repeat jc6gbkn1bdjd. Current src/sase/sdd/_git_runner.py checks the stall clock before draining readable stderr; a starved reader can false-timeout with progress buffered. 4a7ce0f330 changed the test child to sh and the window to 0.5s; production ordering remains. This is a mechanism lead for the existing node-specific report, not proof of fail/pass under matched conditions. Also routing to active publication-drain epic sase-1nf.10.1, whose phase .2 changed streaming cancellation.

## References

- file:explicit:b98e04146ed513bd467181fd

## Lineage

```mermaid
flowchart TD
    n0["sase-1rf: test_streaming_transfer_succeeds_while_progress_continues times out in the full lane but passes serially [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--1][1] | Check whether this triaged mechanism recurred in the py312 contention failures | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--2][1] | Need related contention failure mechanisms if they recur in y3mjfk inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--3][1] | Check whether related contention mechanism recurred in przd5aakw2gc inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--4][1] | Check whether related contention failure beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--5][1] | Check whether related contention failure family recurred in h1tfhztprh27 | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--6][1] | Check whether those related contention failure families recurred in monitor jt48add3fpnw | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--7][1] | Check whether related contention failure beads recur in this commits-pane inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--8][1] | Check whether related contention beads recur in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--9][1] | Check whether related contention failure beads recurred in this inventory | 1 |
| read-by | [agent:sase-1rq.2.1.4.1.5.2--a][1] | Check whether related contention beads recurred in this inventory | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1rq.2.1.4.1.5.2.md

<!-- sase:referenced-by:end -->

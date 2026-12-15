# Bead: sase-1tn — Gate-capacity end-to-end test failed in parallel check and passed serially

[Bead Pages](../README.md) / sase-1tn

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1e0--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1e0.md) · **Size:** large
**Created:** 2026-11-18 12:24:42 EST · **Closed:** 2026-11-27 10:10:45 EST

## Description

\## Flake report

- **Test:** `tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent`
- **Repro:** `just check` (full xdist suite after selection escalation)

It failed once in the broad check and passed on a serial rerun against the unchanged tree. Observed fail rate is 1 of 2 executions; it failed in parallel and passed serially. The broad check ran under heavy shared-host load.

---

\## Flake report

- **Test:** `tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent`
- **Repro:** `just check (full xdist suite after selection escalation)`

Failed once in the broad check and passed on a serial rerun on the same tree (1 failure in 2 observed executions); failure occurred in parallel and passed serially under lower load.

## Notes

[2026-11-19T20:05:49Z · sase-1tc.5.1.land] Relayed follow-up from sase-1tc.5.1.2 proposal #5: check 203b10da45bc5567b16d396fbb323c64 failed test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent under the broad lane, then the phase reports an isolated pass on the unchanged tree. This is the exact existing flake scope. Added this note, not +1, because that run already names sase-1tn as a possible owner. The proposal also cited sase-1q8, but that bead owns prompt-bar component teardown and is not the exact gate-capacity tracker.
Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.

[2026-11-27T15:10:45Z · 1h5] Backlog triage (2026-11-27): duplicate of sase-1q8. Same node and same parallel-only join failure as the older open sase-1q8, whose description names test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent as its primary Test (run_gate alive after join). The 11-19 land note claimed sase-1q8 only owns prompt-bar teardown, but its description shows otherwise. Carry sase-1tn's +3 evidence into sase-1q8 when closing.

## +1 Evidence

> **+1** by `sase-1tj.land` · 2026-11-18 13:04:08 EST
> **Observed since:** 2026-11-18 12:58:01 EST
>
> Independent reported impact from sase-1tj.1 note #2: check c8fbf549a33e3fd56ae2869a4674661a also listed test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent as KNOWN (witness 6a06e0823754c1c7dc7499d26219cc77), outside its docs-only change. During landing on fbfaf07123, the exact node passes serially with the four cancellation nodes and 13 guard tests (18 passed in 6.55s). This corroborates the existing intermittent broad-lane failure report, not a new deterministic defect; retain the existing flake task.

> **+1** by `sase-1tz.2.1.land` · 2026-11-20 07:06:47 EST
> **Observed since:** 2026-11-20 06:41:17 EST
>
> Relayed by the sase-1tz.2.1 land agent from sase-1tz.2.1.1 note #2 (also cited by sase-1tz.2.1.8 note #2 and sase-1tz.2.1.11 note #5): tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent failed once in a 42-minute loaded full-suite xdist run (57 s call under load) and passed standalone in 7 s on the unchanged tree. sase-1tz.2.1.11's full lane (ToolRun dd0fd741) classified it KNOWN. Epic sase-1tz.2.1 (publication de-flap, error digests, TUI stalls) touches no runner-slot or gate-capacity code. Same intermittent broad-lane failure; no new deterministic defect, no lander reproduction claimed.

> **+1** by `sase-1tz.3.1.land` · 2026-11-20 13:36:53 EST
> **Observed since:** 2026-11-20 13:22:04 EST
>
> Relayed by the sase-1tz.3.1 land agent from sase-1tz.3.1.2 (swap_repro) note #6: its sase tool run check escalated to the full suite (62291 passed, 2 failed) and failed tests/fakey/test_gate_capacity_custom_e2e.py::test_synchronous_gate_answer_claims_and_releases_runner_slot_capacity_like_an_agent (gate thread join timeout under load). It passed in isolation on the same tree. The phase added only test-only swap harness files and tools/swap_overlap_census, with no runner-slot or gate code. Same intermittent broad-lane failure; no lander reproduction claimed.

## References

- file:explicit:555cbeffb7d71f78742413d6

## Lineage

```mermaid
flowchart TD
    n0["sase-1tn: Gate-capacity end-to-end test failed in parallel check and passed serially [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tc.5.1.land][1] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 1 |
| read-by | [agent:sase-1tz.2.1.land][2] | Candidate duplicate for gate_capacity_custom flake (item 1) | 1 |
| read-by | [agent:sase-1tz.3.1.land][3] | Check whether sase-1tn is the gate-capacity flake sase-1tz.3.1.2 hit | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md

<!-- sase:referenced-by:end -->

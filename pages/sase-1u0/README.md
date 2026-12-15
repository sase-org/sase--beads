# Bead: sase-1u0 — test\_fakey\_agents\_respect\_cap\_and\_release\_in\_fifo\_order times out parking under the broad lane

[Bead Pages](../README.md) / sase-1u0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tc.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md) · **Size:** large
**Created:** 2026-11-19 15:06:14 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u1][1] | Different runner-slot node in the same check and harness; potential common contention mechanism |
| related | [bead:sase-n6][2] | Sibling runner-slot timeout; do not assume a shared cause until investigated |
| related | [bead:sase-uw][3] | Old repaired identity regression mentions an earlier FIFO timeout as a separate lead |
| related | [bead:sase-v0][4] | Sibling runner-slot priority-admission flake in the same harness |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n6/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uw/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-v0/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1tc.5.1.2, note #5, and audited by sase-1tc.5.1.land. Node: tests/fakey/test_runner_slots_e2e.py::test_fakey_agents_respect_cap_and_release_in_fifo_order.

Recorded check 203b10da45bc5567b16d396fbb323c64 on c756511c11 plus the owner-projection diff failed this node: timed out waiting for slot-3 to park; slot-0 and slot-1 had fakey CalledProcessError(124). The phase reports a subsequent isolated pass on the unchanged tree in notes #2/#6. Observed evidence is one broad-lane failure and one reported isolated pass; the long-run rate is unknown. The lander inspected the retained check failure and verified the phase implementation files against the recorded fingerprints; no runner-slot file changed in this epic. Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.

Investigate the runner-slot fakey harness/process lifecycle and contention. Record fail/pass behavior under comparable load and find the mechanism before choosing a repair. Do not weaken assertions, add skips, or merely increase timeouts. Size large because the precise cause has not been established; this needs diagnosis and a plan.

Duplicate review: searched exact node, sibling node names, runner-slot variants, all task types/statuses, and the last-week task inventory. sase-n6 and sase-v0 track different sibling nodes and are being corroborated separately. sase-uw is a repaired deterministic process-identity contract regression, explicitly distinct from contention timeouts. No evidence causally ties this recurrence to active epic sase-1sl's capacity-scan optimization or sase-j7's process-global-state leaks; topic overlap is insufficient. Keep the node-specific scope until a common root cause is demonstrated.

---

\## Flake report

- **Test:** `tests/fakey/test_runner_slots_e2e.py::test_fakey_agents_respect_cap_and_release_in_fifo_order`
- **Repro:** `sase tool run check (broad lane); then isolate the exact pytest node on unchanged source`

Proposed by phase sase-1tc.5.1.2, note #5, and audited by sase-1tc.5.1.land. Node: tests/fakey/test_runner_slots_e2e.py::test_fakey_agents_respect_cap_and_release_in_fifo_order.

Recorded check 203b10da45bc5567b16d396fbb323c64 on c756511c11 plus the owner-projection diff failed this node: timed out waiting for slot-3 to park; slot-0 and slot-1 had fakey CalledProcessError(124). The phase reports a subsequent isolated pass on the unchanged tree in notes #2/#6. Observed evidence is one broad-lane failure and one reported isolated pass; the long-run rate is unknown. The lander inspected the retained check failure and verified the phase implementation files against the recorded fingerprints; no runner-slot file changed in this epic. Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.

Investigate the runner-slot fakey harness/process lifecycle and contention. Record fail/pass behavior under comparable load and find the mechanism before choosing a repair. Do not weaken assertions, add skips, or merely increase timeouts. Size large because the precise cause has not been established; this needs diagnosis and a plan.

Duplicate review: searched exact node, sibling node names, runner-slot variants, all task types/statuses, and the last-week task inventory. sase-n6 and sase-v0 track different sibling nodes and are being corroborated separately. sase-uw is a repaired deterministic process-identity contract regression, explicitly distinct from contention timeouts. No evidence causally ties this recurrence to active epic sase-1sl's capacity-scan optimization or sase-j7's process-global-state leaks; topic overlap is insufficient. Keep the node-specific scope until a common root cause is demonstrated.

## +1 Evidence

> **+1** by `sase-1vd.land` · 2026-11-26 19:15:15 EST
> **Observed since:** 2026-11-26 18:20:52 EST
>
> sase-1vd land agent: reproduced in sase tool run check 8df1ff7a71078558549a3415646c1d1e (scoped lane escalated to ~63.8k tests, tree RSS peak 18.5 GiB, load1 peak ~119) on master a29a587104 plus a qa_markdown/docs-only diff, and passed in an isolated rerun on the unchanged tree. No runner-slot code changed.

## References

- file:explicit:d35dea9eedbf5dc21c83df1d

## Lineage

```mermaid
flowchart TD
    n0["sase-1u0: test_fakey_agents_respect_cap_and_release_in_fifo_order times out parking under the broad lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tc.5.1.land][1] | Confirm final epic, phase, and follow-up states before declaration | 1 |
| read-by | [agent:sase-1vd.land][2] | Need the candidate report to judge duplicates of sase-1vd follow-ups | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md

<!-- sase:referenced-by:end -->

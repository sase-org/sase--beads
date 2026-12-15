# Bead: sase-v0 — test\_fakey\_priority\_admission\_differs\_from\_park\_order flakes under the parallel check lane

[Bead Pages](../README.md) / sase-v0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ud.13.1.3.1.5.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ud.13.1.3.1.5.land/README.md) · **Size:** large
**Created:** 2026-08-28 08:53:36 EDT

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-11-19T20:05:42Z by a +1 from @sase-1tc.5.1.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1u0][1] | Sibling runner-slot priority-admission flake in the same harness |
| related | [bead:sase-1u1][2] | Sibling runner-slot priority-admission timeout |
| related | [bead:sase-n6][3] | Sibling runner-slots e2e flake in the same file, but a different node and assertion path. |
| related | [bead:sase-uw][4] | The same master window introduced pid/process-identity runner-slot regressions; inspect for a shared cause without assuming semantic duplication. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u0/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1u1/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n6/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uw/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-ud.13.1.3.1.1 note 1 during the status-strip epic. On master a646bdaf6, tests/fakey/test_runner_slots_e2e.py::test_fakey_priority_admission_differs_from_park_order failed under the parallel just check lane, then passed in isolation on the unchanged tree. A current focused run of the full runner-slots module also passes. Investigate whether host contention exposes a priority-admission race or whether the e2e timeout is undersized; measure under the full parallel/contention lane before changing production behavior or timeouts. This is distinct from sase-n6, which tracks the sibling child-exemption node.

---

\## Flake report

- **Test:** `tests/fakey/test_runner_slots_e2e.py::test_fakey_priority_admission_differs_from_park_order`
- **Repro:** `just check; then isolated pytest rerun on the unchanged tree`

One parallel-lane failure on master a646bdaf6 followed by an isolated pass on the unchanged tree; no serial reproduction. Proposing bead sase-ud.13.1.3.1.1 note 1. Current focused runner-slots module passes, so the evidence remains a full-lane-only intermittent failure.

## +1 Evidence

> **+1** by `sase-1tc.5.1.land` · 2026-11-19 15:05:42 EST
> **Observed since:** 2026-11-19 14:56:34 EST
>
> Post-close recurrence reported by sase-1tc.5.1.2 proposal #5 and independently audited by the lander in retained check 203b10da45bc5567b16d396fbb323c64 at c756511c11 plus owner-projection-only changes: test_fakey_priority_admission_differs_from_park_order timed out waiting for newer to park; running had fakey CalledProcessError(124). Phase notes #2/#6 report an isolated pass on the unchanged tree. One observed broad-lane failure and one reported isolated pass; long-run rate unknown. Same priority-admission contention timeout tracked here; no owner suggestion in triage. Observation is after the September stale-task close. No evidence that current owner-projection work or another active epic caused it.
> Evidence: file:explicit:d35dea9eedbf5dc21c83df1d.
>
> **References:** file:explicit:d35dea9eedbf5dc21c83df1d

## References

- file:explicit:d35dea9eedbf5dc21c83df1d

## Lineage

```mermaid
flowchart TD
    n0["sase-v0: test_fakey_priority_admission_differs_from_park_order flakes under the parallel check lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tc.5.1.land][1] | Need duplicate scopes, closure reasons, and existing reproduction evidence for proposed follow-ups | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.5.1.land/README.md

<!-- sase:referenced-by:end -->

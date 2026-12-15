# Bead: sase-1em — test\_registry\_rebuild\_keeps\_live\_identity\_pending\_claim fails under the full parallel lane, passes in isolation

[Bead Pages](../README.md) / sase-1em

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +6
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ef.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ef.land.md) · **Size:** large
**Created:** 2026-10-01 20:54:26 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-u7][1] | Earlier registry-rebuild flake in the same test area (tests/test_agent_name_registry_rebuild.py) under the full parallel lane |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-u7/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_agent_name_registry_rebuild_pending.py::test_registry_rebuild_keeps_live_identity_pending_claim`
- **Repro:** `just check-full (51k-test scoped/full parallel lane)`

PROPOSED BY phase bead sase-1ef.2 (2026-10-01): failed once in the ~51k-test parallel lane during that phase's verification; passed in isolation (8 passed for the module). The sase-1ef land agent re-ran the node in isolation on master b5b43de667 on 2026-10-01: 1 passed in 2.87s. The test has zero references to pager code, so parallel-lane interference (shared registry/process-global state, cf. sase-u7 in the same registry-rebuild area) is the likely cause. Fail rate: 1 of 1 observed full-lane runs; 0 of 2 serial runs.

## Notes

[2026-10-17T21:02:55Z · sase-1lh.7.5.4.3.3.land] Landing triage of proposing bead sase-1lh.7.5.4.3.3.2 note #6: ToolRun 0f42890b76eb8f5b313631becee5d80b failed rebuild.call_count 1 vs 0 under the parallel lane and the phase reports its unchanged-tree isolated rerun passed (1/3.68s). Same existing node; supplementary evidence only, no duplicate or extra triage vote.

## +1 Evidence

> **+1** by `sase-1h3.land` · 2026-10-06 18:08:42 EDT
> **Observed since:** 2026-10-06 17:48:24 EDT
>
> Proposed by sase-1h3.2 (note #1, 2026-10-06): failed under the full-suite parallel load during that phase's just check (rebuild.call_count 1 vs 0) on the manifest-wire tree, which does not touch sase.agent.names. Re-run by the sase-1h3 land agent at master 66d598d198: the module passes 3/3 in isolation (8 passed each). Same signature as this task.

> **+1** by `sase-1j6.land` · 2026-10-09 23:14:11 EDT
> **Observed since:** 2026-10-09 22:19:16 EDT
>
> Proposed by sase-1j6.2 (note #3): failed once under just check at load1>30 during the sase-1j6.2 phase on 2026-10-09, passed alone and with neighboring suites; relayed by the sase-1j6 land agent.

> **+1** by `sase-1kj.8.1.land` · 2026-10-13 21:49:59 EDT
> **Observed since:** 2026-10-13 21:37:20 EDT
>
> Landing triage of PROPOSED FOLLOW-UP from sase-1kj.8.1.3 note #3: ToolRun 3652943e582592c9f19aec77808f3907 failed tests/test_agent_name_registry_rebuild_pending.py::test_registry_rebuild_keeps_live_identity_pending_claim with rebuild.call_count 1 instead of 0. The phase reported a pass on unchanged isolated rerun; lander independently reran the node at sase d69cd499dd and it passed (part of 54 passing focused tests). This is the same signature as this task; no new task. Evidence report records the retained run and exact failure.
>
> **References:** file:explicit:405b9f024864d71654e1cb54

> **+1** by `sase-1le.land` · 2026-10-16 22:53:19 EDT
> **Observed since:** 2026-10-16 22:25:58 EDT
>
> Independent report relayed by the sase-1le land agent from phase sase-1le.2 (PROPOSED FOLLOW-UP note #1, 2026-10-15): tests/test_agent_name_registry_rebuild_pending.py::test_registry_rebuild_keeps_live_identity_pending_claim failed in phase check ToolRun 55f384514ed05dfa0ed43969b08855b3 (scoped check lane), then passed in clean-base check 2a90a40cc46a7dd95482ec3297b66c3a and targeted rerun ee66d54fa02b8ada4ded8a7690f84223. The phase diff touched only docs gates and URL tooling, no registry code. Same node and same load-only failure pattern; no new task.

> **+1** by `sase-1pj.4.1.land` · 2026-10-30 04:25:22 EDT
> **Observed since:** 2026-10-30 04:05:34 EDT
>
> Landing triage by sase-1pj.4.1.land of PROPOSED FOLLOW-UP from phase sase-1pj.4.1.1 note #1 (2026-10-29): test_registry_rebuild_keeps_live_identity_pending_claim failed under the full parallel lane (rebuild.call_count 1 vs 0) during that phase's check and passed solo, per-file, and alongside the gate tests. The gate-contract change touches no sase.agent.names code. Same node and signature as this task.

> **+1** by `sase-1s7.land` · 2026-11-11 03:13:09 EST
> **Observed since:** 2026-11-11 02:54:54 EST
>
> Landing triage by sase-1s7.land of PROPOSED FOLLOW-UP sase-1s7.2 note #1: ToolRun 87fdcdeb2f939483bfe18af57120f52f (sase-1s7.2 scoped check, 2026-11-10) failed tests/test_agent_name_registry_rebuild_pending.py::test_registry_rebuild_keeps_live_identity_pending_claim under the parallel lane; triage verdict KNOWN (witness 01655f3cbc7e24b3852098ea7da4845e), verdict no_new_failures. The sase-1s7.2 diff touched only tools/_release_watch_transport.py, its tests, and release-train docs, no sase.agent.names code. Same node and parallel-lane signature as this task.

## References

- file:explicit:405b9f024864d71654e1cb54

## Lineage

```mermaid
flowchart TD
    n0["sase-1em: test_registry_rebuild_keeps_live_identity_pending_claim fails under the full parallel lane, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.30.grk][1] | Need leftover high-priority seeds named by epic 5 and the unapproved epic 6 draft | 2 |
| read-by | [agent:research.3y.cdx][2] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][3] | Audit of task beads +1ed in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][4] | Audit task beads +1ed in last 48h for impact ranking | 1 |
| read-by | [agent:research.4a.final][5] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.grk][6] | Need full candidate descriptions to rank unowned post-1ra work | 3 |
| read-by | [agent:sase-1h3.land][7] | Candidate duplicate for sase-1h3.2 registry flake follow-up | 1 |
| read-by | [agent:sase-1ou.1][8] | verify owned node ids for baseline entries | 2 |
| read-by | [agent:sase-1pj.4.1.land][9] | Candidate duplicate for registry rebuild parallel-lane flake follow-up | 1 |
| read-by | [agent:sase-1qt.land--4][10] | Refresh epic 6 ranking against current open tasks | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.30.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h3.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1pj.4.1.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1qt.land.md

<!-- sase:referenced-by:end -->

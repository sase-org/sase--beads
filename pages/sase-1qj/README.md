# Bead: sase-1qj — Host restart leaves %w waiters and land agents stranded with no auto-recovery

[Bead Pages](../README.md) / sase-1qj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.16p--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.16p.md) · **Size:** large
**Created:** 2026-11-01 10:29:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sh][1] | Same stranded-waiter impact class: land agents parked with no auto-recovery |

_Plus 13 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sh/README.md

<!-- sase:links:end -->

## Description

\## Bug
- **Location:** sase agent auto-restart (covers live updates only) + sase bead work manual recovery
Nothing relaunches %w waiters or land agents after a host restart. On 2026-11-01, 27 FAILED dependency waiters (16 land + 11 phase) had no LLM work started and no done.json; recovery required manual sase bead work per epic. Compare sase agent auto-restart, which covers live updates only.
Repro: reboot host with waiting %w/land agents; observe FAILED with dead PID, no auto-relaunch; sase bead work per epic required.
Impact: 16 epic clans stalled after every host restart until manual recovery.

---

\## Bug

- **Location:** `sase agent auto-restart + sase bead work recovery`

Reboot with waiting agents; observe FAILED dead-PID waiters with no auto-relaunch

16 epic clans stalled on 2026-11-01 until manual bead work

## +1 Evidence

> **+1** by `17s` · 2026-11-03 17:35:31 EST
> **Observed since:** 2026-11-03 17:04:41 EST
>
> Still unrecovered on 2026-11-03, 2.5 days after the 2026-11-01 07:26 reboot. Beads sase-1qh.7, sase-1pi.1, sase-1oe.4, sase-1q2.9.2, sase-1nv.5.1.4, sase-1nv.5.1.5, .5.1.6, .5.1.7, and sase-1nv.5.1 are in_progress, assigned to agents with no live process, so sase-1nv.land has been WAITING since 11-01 10:19. systemd SIGKILLed the sase-1nv.5.1.6 and sase-1nv.5.1.land waiters (journal: Stopping timed out. Killing.), so they have no done.json. Recovery gap: 7 of 8 .f0 agents launched 11-01 13:17 died with 'Failed to claim bead X ... already in_progress and assigned to X', because the dead owner still held the claim. Settlement for SIGTERMed monitors also crashed on update skew: an auto-update ff landed 18 min before the reboot, giving release_workspace() artifacts_timestamp and missing decide_workspace_retention binding errors.
>
> **References:** file:explicit:f74a4a55895bd4bf85391571

## References

- file:explicit:f74a4a55895bd4bf85391571

## Lineage

```mermaid
flowchart TD
    n0["sase-1qj: Host restart leaves %w waiters and land agents stranded with no auto-recovery [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:17s][1] | Research: check whether the open host-restart bead already covers the reboot-stranded agents | 1 |
| read-by | [agent:research.3a.cdx][2] | Independently assess high-impact task candidates and current evidence | 1 |
| read-by | [agent:research.3a.cld][3] | Final validation of a top-10 ranked task bead before writing the research report | 1 |
| read-by | [agent:research.3a.final][4] | Resolve disagreement on whether reboot-recovery bead sase-1qj conflicts with sase-1qz/sase-1r2 work | 1 |
| read-by | [agent:research.3a.grk][5] | Need live epic scopes and high-impact candidate task details to rank work without colliding with in-flight epics | 2 |
| read-by | [agent:research.3a.mus][6] | top-10 prioritization research | 1 |
| read-by | [agent:research.4a.cdx][7] | Separate fresh lifecycle defects from tasks already owned by active epics and investigate host safety candidates | 1 |
| read-by | [agent:research.4a.cld][8] | Evaluate candidate task beads for next-7 impact ranking research | 1 |
| read-by | [agent:research.4a.final][9] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.mus][10] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:research.6j.cdx][11] | Check high-impact bug evidence, current status, and reproduction before ranking | 1 |
| read-by | [agent:research.6j.final][12] | Adjudicating researcher disagreement: is reboot recovery owned by epic sase-1ra.11, and is sase-1w6 already claimed | 1 |
| read-by | [agent:research.6j.mus][13] | Review task beads for real bugs for epic ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.17s/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.mus/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.final/README.md
[13]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->

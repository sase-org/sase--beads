# Bead: sase-1re — Done monitor with stale followup\_pending owns its bead forever

[Bead Pages](../README.md) / sase-1re

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.18g--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18g.md) · **Size:** medium
**Created:** 2026-11-05 07:09:22 EST · **Closed:** 2026-11-12 19:16:16 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sh][1] | Shape 2 of the same stranded staged-handoff survey (done monitor with stale followup_pending); this bead is the never-started staged-member shape |
| related | [bead:sase-1so][2] | sase-1sd.3 fixed the classifier half (dead pending monitors strand); this bead is the settlement half for pid-less proc-backed monitors |

_Plus 9 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sh/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1so/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `crates/sase_core/src/stranded_work/classify.rs` (`owner_kind()` monitor/gate branch) in the linked `sase-core` repo

A monitor member that is already `done` but still reports `followup_pending = true`
(a stale `next_action` with `followup_outcome` absent) owns its bead through
`owner_kind()`'s monitor/gate branch forever, so the bead can never become stranded.
This is the second "dead member owns forever" shape surfaced by the
`202611/stranded_adopted_staged_handoff.md` survey (the first shape — delivered staged
handoffs owning forever — is fixed on this turn).

Examples: `sase-1ih.2` (`--mon-0` done, `turn_state=running`), `sase-kp`
(`sase-kp.land--mon` done, `turn_state=failed`), `sase-ru.6` and `sase-s5`
(`turn_state=stopped`).

Repro: build a `StrandedWorkMemberFactsWire` with `turn_kind: "monitor"`,
`lifecycle: "done"`, `followup_pending: true`, no `followup_outcome`, cold
timestamps, and reduce — verdict is `owned/monitor` instead of `stranded`.
Or on live data: `collect_stranded_work_input` plus `reduce_stranded_work` for any of
the example beads above.

Impact: finished monitor turns hold their beads open indefinitely; ACE never shows
STRANDED, waiters on those beads stay parked, and the stale `next_action` is never
investigated. Needs its own root-cause check of why the follow-up never launched
before changing the ownership rule.

---

\## Bug

- **Location:** `crates/sase_core/src/stranded_work/classify.rs owner_kind() monitor/gate branch`

Reduce a done monitor member with followup_pending=true, no followup_outcome, cold timestamps; verdict is owned/monitor instead of stranded. Live examples: sase-1ih.2, sase-kp, sase-ru.6, sase-s5.

Finished monitor turns hold beads open indefinitely; ACE never shows STRANDED and waiters stay parked.

## Notes

[2026-11-13T00:16:16Z · sase-1sd.land] Fixed by epic sase-1sd phase .3: sase-core afc64b10 makes owner_kind() require process_live or remote before a monitor or gate turn_state or followup_pending owns the bead, and a dead abandoned pending follow-up strands as followup_failed. Sase commit 8eef093fa9 records followup_outcome=suppressed for stopped shells (root cause A: sase-s5.land--mon) and moves the pin. The lander verified both diffs. Settlement of pid-less dead monitors (root cause B: sase-1ih.2--mon-0) is filed separately as sase-1so, and the sase-kp zombie example is noted on sase-1ra.12.

## +1 Evidence

> **+1** by `18g--1` · 2026-11-05 08:46:02 EST
> **Observed since:** 2026-11-05 08:17:48 EST
>
> Reproduced on live data 2026-11-05 after the staged-handoff fix (release binding 0.43.3): sase-1ih.2 owned/monitor via --mon-0, sase-kp owned/monitor via land--mon, sase-ru.6 owned/monitor via --mon-1, sase-s5 owned/monitor via land--mon; all four hold their beads open through done monitors with stale followup_pending, confirming the second dead-member shape is still live and independent of the delivered-stage fix.

## Lineage

```mermaid
flowchart TD
    n0["sase-1re: Done monitor with stale followup_pending owns its bead forever [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:18g--1][1] | Need the previously filed followup_pending follow-up bead to avoid duplication | 1 |
| read-by | [agent:research.4a.cdx][2] | Final eligibility check for seven independently recommended existing task beads | 3 |
| read-by | [agent:research.4a.cld][3] | Evaluate candidate task beads for next-7 impact ranking research | 2 |
| read-by | [agent:research.4a.final][4] | Verify status and assignment of candidate beads for consolidated next-seven ranking | 1 |
| read-by | [agent:research.4a.gem][5] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.grk][6] | Need 1ra.1 closeout, release/CI epic remainder, and candidate bodies truncated earlier | 3 |
| read-by | [agent:research.4a.mus][7] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1sd.3][8] | Need assigned task status and whether it is already tracked before the TASK RESOLVED note | 2 |
| read-by | [agent:sase-1sd.land][9] | Need task bead status for epic landing | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.18g.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.grk/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.3/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->

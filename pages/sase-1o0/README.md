# Bead: sase-1o0 — Warn when a monitor handoff starts with a dirty workspace and a --next that waits on master

[Bead Pages](../README.md) / sase-1o0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1no.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1no.land.md) · **Size:** large
**Created:** 2026-10-24 09:21:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1no][1] | Prevention-side companion to sase-1no's stranded detection; both come from the sase-1n6 E2 stall report |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1no/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Warn when an agent starts a long monitor handoff while its workspace is dirty and the monitor's `--next` follow-up waits on master, for example a follow-up that waits for a CI or master-gate result on a SHA that cannot exist until the dirty work is committed.

This is the second "close the hole" recommendation of the research report that motivated epic sase-1no: `research:202610/sase_1n6_e2_stall_culprits.md`, the analysis of the about-68-hour sase-1n6 E2 stall. The stuck phase's turns chained through monitor handoffs whose follow-ups could never see the uncommitted work, and the final turn ended with `bead_action: keep`.

sase-1no covers the detection side: the stranded flag reports the bead once nothing resumes it. This proposal covers prevention at handoff time. A cheap check in the monitor start path (`sase monitor start` or the `/sase_monitor` handoff) would:
- compare the workspace's dirty state against the `--next` prompt and wait targets;
- refuse, or loudly warn, when the follow-up depends on master state that the uncommitted changes would produce.


The sase-1no epic plan (plan:202610/stranded_epic_work.md, "Non-goals and follow-ups") states that the report's second recommendation is separate from the stranded-work flag. That epic changed no monitor, handoff, prompt, or finalizer behavior by design ("No change to agent prompts, bead_action semantics, or finalizers").

## Lineage

```mermaid
flowchart TD
    n0["sase-1o0: Warn when a monitor handoff starts with a dirty workspace and a --next that waits on master [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.5f.cld][1] | Related monitor dirty-workspace handoff task; check overlap with staged-handoff research | 1 |
| read-by | [agent:research.5f.final][2] | Check the dirty-monitor-wait bead cited as related evidence | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5f.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5f.final/README.md

<!-- sase:referenced-by:end -->

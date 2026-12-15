# Bead: sase-1ub — Monitor whose supervisor dies after persisting a terminal monitor\_state but before monitor\_settled is never reconciled

[Bead Pages](../README.md) / sase-1ub

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1em--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1em.md) · **Size:** large
**Created:** 2026-11-20 12:46:22 EST · **Closed:** 2026-12-12 21:48:08 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1so][1] | Same should_reconcile_dead_supervisor predicate; a fix for either reconcile gap could collide with the other |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1so/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/monitor/reconcile.py:should_reconcile_dead_supervisor (gated on monitor_state == 'running'); src/sase/monitor/supervise_finish.py:finish_monitor`

finish_monitor persists agent_meta.json with a terminal monitor_state (and stopped_at popped) before settle_claim_and_followup_under_lane_lock and wait_for_followup_started; only afterwards does it write monitor_settled: true, stopped_at, and done.json. should_reconcile_dead_supervisor returns False for any monitor_state other than 'running', and no other monitor path (store_lane, reconcile, _proc_adapter_followup) recovers a terminal-but-unsettled record. Repro: start a monitor whose command fails, SIGKILL the supervisor after the terminal meta write but before monitor_settled (e.g. during the follow-up launch / wait_for_followup_started window), then run any store_lane read that reconciles: the record stays terminal, unsettled, without done.json or a follow-up disposition.

The lane's workspace claim and follow-up are never settled (no follow-up launch or recorded disposition), %wait / sase monitor show --follow keep waiting on a monitor that will never settle, and the Agents tab can only show the command's own Failed bucket. The TUI fix for the clan FAILED flicker deliberately keeps this case reading Failed (liveness-guarded settling) so it still surfaces.

## Notes

[2026-12-13T02:48:08Z · sase-1xe.land] Phase 6, f712a4c775: a terminal but unsettled monitor settles once, with at most one follow-up

## Lineage

```mermaid
flowchart TD
    n0["sase-1ub: Monitor whose supervisor dies after persisting a terminal monitor_state but before monitor_settled is never reconciled [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.grk][3] | Need lifecycle, install, and recovery bug evidence for ranking | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-1sh — Staged monitor from a failed turn is never adopted and silently strands its epic phase

[Bead Pages](../README.md) / sase-1sh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1bv](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1bv/README.md) · **Size:** large
**Created:** 2026-11-12 12:57:51 EST · **Closed:** 2026-11-28 02:39:00 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1qj][1] | Same stranded-waiter impact class: land agents parked with no auto-recovery |
| related | [bead:sase-1r4][2] | Update-skew TypeErrors also leave staged monitors as zombies; rule its mechanism in or out during root-cause check |
| related | [bead:sase-1re][3] | Shape 2 of the same stranded staged-handoff survey (done monitor with stale followup_pending); this bead is the never-started staged-member shape |
| related | [bead:sase-1sk][4] | Staged-monitor adoption failures strand epic phases whose runners then poll forever; a runner liveness contract must treat this case |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1qj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1r4/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1re/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sk/README.md

<!-- sase:links:end -->

## Description

Observed live on athena, 2026-11-07 through 2026-11-12, while diagnosing why epic
sase-1r2 (v0.19.0 release) sat stalled for five days.

Sequence:

1. Phase agent fork `sase-1r2.6--2` staged monitor `3w69pb9ezmfy` (member
   `sase-1r2.6--mon-2`, "Full CI round 2", 12h budget) at 2026-11-07 11:50 EST
   (bead sase-1r2.6 note #9).
2. That provider turn later ended `DONE (failed)` (after ~125 blocked-on-landing
   heartbeat notes, #11-#136).
3. The staged monitor was never adopted: five days later `sase monitor show 3w69pb`
   still reports status `? staged`, no pid, ELAPSED `—`, and `sase agent list` never
   showed `sase-1r2.6--mon-2`.
4. Phase bead sase-1r2.6 stayed IN_PROGRESS with its dead agent as assignee, land
   agent sase-1r2.land stayed parked on `waiting_for: ["sase-1r2.6"]`, and nothing
   surfaced STRANDED or notified anyone. Recovery only happened manually: a takeover
   under a different plan's stale-owner rule (note #137) and a human-prompted unstall
   tale on 2026-11-12.

This is a third shape beyond the `202611/stranded_adopted_staged_handoff.md` survey:
shape 1 (delivered staged handoffs owning forever) was fixed 2026-11-05 (binding
0.43.3), and shape 2 (done monitor with stale followup_pending, bead sase-1re) requires
lifecycle `done` — this member was never started at all, staged two days AFTER the
shape-1 fix by a turn whose outcome was `failed`.

Root-cause check needed before fixing:

- Does host completion intentionally skip adopting staged handoffs when the turn
  outcome is `failed`? If yes, the staged record must be expired or surfaced
  (STRANDED/notification), not left as a silent zombie that future turns treat as a
  pending handoff (it also blocked `sase questions` escalation, note #16).
- Does `stranded_work` classification (owner_kind() in sase-core) treat a staged
  never-started member as a live owner of its bead the way shape 2's done-monitor
  branch does?

---

\## Bug

- **Location:** `host completion staged-handoff adoption + crates/sase_core/src/stranded_work/classify.rs owner_kind() (linked sase-core repo)`

sase monitor show 3w69pb (status '? staged', no pid, staged 2026-11-07 by sase-1r2.6--2 whose turn ended DONE failed); sase agent show sase-1r2.6 (Outcome: failed); bead sase-1r2.6 stayed IN_PROGRESS with sase-1r2.land parked on it for 5 days

An epic phase whose worker fails after staging a monitor strands the whole epic silently: the handoff never runs, the bead never goes STRANDED, waiters park forever, and question escalation is blocked by the zombie staged handoff

## Notes

[2026-11-28T07:39:00Z · sase-1vn.land] RESOLVED by epic sase-1vn phase sase-1vn.3 through child epic sase-1vn.3.1. Commits: sase-core 34461b7f (shared inactive-stage policy, pinned via sase-core-revision.txt d7416921), plus sase c783119ffd and 7d1a7f1810. Verified by the sase-1vn land agent on master 8610438838.

Root-cause answers:
(1) Host completion holds, and never adopts, a staged handoff whose finalizer did not settle. That is the fail-closed behaviour required by decisions:handoffs-end-through-host-completion, and it is kept.
(2) stranded_work no longer treats a never-started staged member from an ended, failed turn as a live owner. The core policy returns inactive/settlement-eligible. The collector stops counting unstarted listed monitors as process-live, so the bead classifies as stranded and the existing stranded notification and recovery paths take over.
(3) Settlement runs after the durable failed done.json in finalize_loop. It is identity-scoped and idempotent, stays retryable on incomplete cleanup, preserves the origin's saved stage against same-turn overwrite, and leaves later turns' `sase questions` on a fresh artifacts dir. Explicit readopt still requires finalizer proof.

Regression coverage: tests/test_staged_inactive_host.py and its split _test_staged_inactive_host_* modules reproduce the failed-turn staged-monitor shape. They pass on 8610438838 among the epic's 322 regression tests.

Legacy incident record: monitor 3w69pb9ezmfy (origin sase-1r2.6--2, artifacts 20261107104958) predates this fix. Its dir holds finalizer_result.json status=failed and .sase_handoff_adopted.json outcome=handoff_not_adopted, but no done.json; most Nov-7 artifact dirs lack done.json, while current turns write one. The policy therefore reports origin_not_failed and correctly withholds settlement. `sase monitor show 3w69pb` now renders it as `? held` instead of a silent `? staged`. Phase sase-1r2.6 was closed manually on 2026-11-12, so nothing is stranded by it. Not adopted, run, or reopened.

Out of scope and untouched, per plan: sase-1r4 (owned by sase-1ra), sase-1si, sase-1sj.

## +1 Evidence

> **+1** by `1bx--code` · 2026-11-12 13:37:54 EST
> **Observed since:** 2026-11-12 13:28:04 EST
>
> Independent reproduction 2026-11-12: sase monitor show 3w69pb still reports status staged, no pid, 5 days after sase-1r2.6--2 turn ended failed; sase monitor stop 3w69pb refuses with 'Monitor 3w69pb is already staged; nothing to do.' Phase bead sase-1r2.6 stayed IN_PROGRESS until direct close today on verified first-attempt green runs 42414511192 @dd5567e580 and 42942621559 @39cdbd548a. Impact: epic sase-1r2 stalled silently; staged zombie also blocked sase questions escalation (bead note #16).

## Lineage

```mermaid
flowchart TD
    n0["sase-1sh: Staged monitor from a failed turn is never adopted and silently strands its epic phase [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1cc][1] | Check if this stranded-monitor bug explains the sase-1n6.11.4 agent stopping | 1 |
| read-by | [agent:sase-1sd.land][2] | Need the candidate report for epic sase-1sd follow-up triage | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1cc/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-1so — Proc-backed running monitor with no recorded pid is never reconciled after its supervisor dies

[Bead Pages](../README.md) / sase-1so

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1sd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md) · **Size:** medium
**Created:** 2026-11-12 19:08:29 EST · **Closed:** 2026-12-12 21:48:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ra.8][1] | Adjacent orphaned-monitor settlement surface: 1ra.8 settles staged monitors whose adopter died; this bead settles running proc-backed monitors with no pid |
| related | [bead:sase-1re][2] | sase-1sd.3 fixed the classifier half (dead pending monitors strand); this bead is the settlement half for pid-less proc-backed monitors |
| related | [bead:sase-1ub][3] | Same should_reconcile_dead_supervisor predicate; a fix for either reconcile gap could collide with the other |
| related | [bead:sase-1v0][4] | Monitor-side analog: a pid-less proc-backed running monitor is never reconciled; same pid=None blind spot |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ra/sase-1ra.8.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1re/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ub/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1v0/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1sd.3 (PROPOSED FOLLOW-UP note #3) of epic sase-1sd; filed by the
sase-1sd land agent on 2026-11-12 after re-verifying on athena.

Live example: monitor `gvw2ee77qc5a` (member `sase-1ih.2--mon-0`, lane `sase-1ih.2`,
command `sase tool run check`, label `tool:check (joined)`), started
2026-10-09T00:10:39Z. On 2026-11-12, `sase monitor list -a -j` still reports
`monitor_state: running`, `is_terminal: false`, `pid: null`, `exit_code: null`,
`followup_outcome: null`, elapsed ~35 days, with a stale `next_action`. Its
`agent_meta.json` has `monitor_state=running`, `monitor_settled=false`, `pid=None`,
`proc_id=gvw2ee77qc5a`, and there is no `done.json`. `sase proc show gvw2ee77qc5a` says
no proc matches. The host has rebooted at least twice since then (11-01, 11-07).

Root cause (from source): `should_reconcile_dead_supervisor` in
`src/sase/monitor/reconcile.py` returns False as soon as `record.pid is None`, before
both the `named_proc_owns(...)` check and the `_is_pre_reboot_monitor(...)` check. A
proc-backed monitor (`proc_id` set) whose proc died before a supervisor pid was recorded
is therefore never reconciled: not by liveness, not by a missing proc, and not by
reboot. The member stays `running` forever, its artifact stays half-settled, and
`settle_claim_and_followup` never runs.

Repro: build a MonitorRecord with `monitor_state="running"`, `pid=None`, a `proc_id`
with no entry in the proc snapshot, and a pre-reboot or cold start time.
`should_reconcile_dead_supervisor` returns False. Expected: it reconciles the record as
lost or dead-supervisor, the same way a dead pid is handled.

Fix shape: when `pid is None`, settle the monitor as lost if it predates the current
boot, or if its `proc_id` has no live owning proc and a start grace window has passed.
Keep a fresh pid-less monitor that is still starting up (inside grace, or proc live)
untouched, and add regressions for all three cases. Sase-1sd.3 already made the
stranded-work classifier strand the dead member (sase-core afc64b10). This bead covers
the settlement half, which that phase left open.

---

\## Bug

- **Location:** `src/sase/monitor/reconcile.py should_reconcile_dead_supervisor (pid is None short-circuit)`

Running MonitorRecord with pid=None and a proc_id absent from the proc store (live example gvw2ee77qc5a on athena) is never reconciled; should_reconcile_dead_supervisor returns False before the proc-ownership and pre-reboot checks.

Proc-backed monitors whose proc died before recording a supervisor pid stay running forever across reboots; their follow-up and claim settlement never runs and the monitor list shows them as live.

## Notes

[2026-12-13T02:48:15Z · sase-1xe.land] Phase 6, f712a4c775: a PID-less running monitor settles as lost; confirming gvw2ee77qc5a waits for the install

## Lineage

```mermaid
flowchart TD
    n0["sase-1so: Proc-backed running monitor with no recorded pid is never reconciled after its supervisor dies [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][2] | Final detail check for top-ranked bug beads | 1 |
| read-by | [agent:sase-1sd.land][3] | Verify links and status after timed-out link commands | 1 |
| read-by | [agent:sase-1t2.11.1.land][4] | Check overlap with monitor hijack custody dead-supervisor reconciliation | 1 |
| read-by | [agent:sase-1ux.land][5] | Need the candidate report for dead-pid gate follow-up from sase-1ux.2 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.11.1.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md

<!-- sase:referenced-by:end -->

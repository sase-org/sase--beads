# Bead: sase-1x9 — Footprint files plan-approval dialog keys under tui:app, so tui:gate.\* undercounts

[Bead Pages](../README.md) / sase-1x9

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md) · **Size:** small
**Created:** 2026-12-12 09:04:13 EST · **Closed:** 2026-12-12 12:33:56 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1p8][1] | Found ahead of the first Footprint review; fix before trusting its Cold list |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1p8/README.md

<!-- sase:links:end -->

## Description

The Footprint TUI recorder derives an action's scope from fragments of the namespace class name (`_SCOPE_HINTS` in `src/sase/ace/tui/_app_watchers_footprint.py`). Modals that use the gate keymap but have no "gate" in their class name, such as `PlanApprovalModal`, fall back to scope `app`. Their keys are recorded as `tui:app.next_control`, `tui:app.submit_primary` and so on. Those IDs are not in the catalog, so the fold collapses them into `tui:~other`, and the catalogued `tui:gate.*` IDs undercount.

Evidence from the retained raw spool (2026-12-05 to 2026-12-12, human actor, athena + apollo): 185 `tui:app.next_control`, 95 `tui:app.submit_primary`, 50 `tui:app.toggle_option`, 42 `tui:app.previous_control`. Over the whole 46 recorded days the ledger holds only 24 `tui:gate.next_control` and 84 `tui:gate.submit_primary`, against 1,104 plan-approval dialog opens.

A smaller, similar leak: 43 `tui:app.next_option` / `prev_option` hits match IDs catalogued under `machines`, `projects` or `tool_runs`.

Impact: `tui:gate.*` evidence is wrong, which matters once the Cold lens gate opens on 2026-12-26.

Root cause is known. Fix: let modals declare their Footprint scope (or map the gate-keymap modals explicitly) instead of relying on the class name, and add a test that a `PlanApprovalModal` action records under `tui:gate.*`.

---

\## Bug

- **Location:** `src/sase/ace/tui/_app_watchers_footprint.py (_SCOPE_HINTS, _scope_for)`

Open a plan-approval dialog, press j a few times, wait 60s, then grep today's ~/.sase/footprint/spool file: the hits are tui:app.next_control, not tui:gate.next_control.

tui:gate.* features look rarely used or unused, and tui:~other grows.

## Notes

[2026-12-12T16:19:55Z · sase-1xa.2] Fixed by sase-1xa.2 and ready to close. _SCOPE_HINTS is gone; classes declare FOOTPRINT_SCOPE. Verified live that j in PlanApprovalModal records exactly one tui:gate.next_control, and the parity test checks every gate binding on PlanApprovalModal, CustomGateModal, and GateInputPanel. The gate input panel also recorded its submit key as tui:gate.submit (49 hits in 7 days); that now records tui:gate.submit_branch.

[2026-12-12T17:33:56Z · sase-1xa.land] Verified by the sase-1xa land agent on master 4420f8a9ff. _SCOPE_HINTS is gone, PlanApprovalModal, CustomGateModal, and GateInputPanel declare FOOTPRINT_SCOPE = gate, and the live pilot and parity test pass. tui:gate.* is marked measured_from 2026-12-13, so the 2026-12-26 dry run lists no gate key.

## Lineage

```mermaid
flowchart TD
    n0["sase-1x9: Footprint files plan-approval dialog keys under tui:app, so tui:gate.* undercounts [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1m3][1] | Check status and links after a timed-out batch | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:sase-1xa.2][3] | Phase recorder closes these; need details | 1 |
| read-by | [agent:sase-1xa.4][4] | Check which IDs the recorder bugs affected | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1m3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xa.4/README.md

<!-- sase:referenced-by:end -->

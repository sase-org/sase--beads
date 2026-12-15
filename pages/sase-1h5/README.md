# Bead: sase-1h5 — TUI Beads pane refresh is O(epics x issues) and forced every 10 s: 2.8 s per tick today, ~48 s at 4x the store

[Bead Pages](../README.md) / sase-1h5

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.3u.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3u.final/README.md) · **Size:** small
**Created:** 2026-10-06 17:38:33 EDT · **Closed:** 2026-10-09 06:12:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-zn][1] | Same class of O(corpus) ACE refresh work that the typing-lag epic fixed elsewhere; the Beads pane was not in its scope |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-zn/README.md

<!-- sase:links:end -->

## Description

`load_beads_snapshot` groups phases under epics with a nested scan: for every epic it re-scans all issues (`for epic in project_epics: sorted(issue for issue in issues if PHASE and parent_id == epic.id)`), which is O(epics x issues). `BeadsPane.on_refresh` then calls `self._request_load(force=True)`, bypassing the existing store mtime key, so the full load (list + ready + blocked = three full event-store replays, plus the grouping) re-runs on every 10 s auto-refresh while the pane is visible.

Reproduce: open the Artifacts -> Beads pane on the sase project (7,034 beads, 949 epics) and time one refresh, or run a replica of beads_data.py:141-154 over the store's issues. Measured (research cld, verified by the lead): load_project_beads 2.24 s + grouping loop 0.56 s = ~2.8 s per refresh at 1x; at 2x the grouping alone is 3.41 s, at 4x 37.9 s (refresh ~48 s, longer than the 10 s interval, holding the GIL).

Fix: group phases by parent_id in one dict pass (O(n)); drop force=True from on_refresh so the store mtime key decides whether to reload. Optionally derive ready/blocked from a single store snapshot instead of three replays (ready/blocked semantics are core logic, so that part goes through sase_core).

---

\## Bug

- **Location:** `src/sase/ace/tui/widgets/artifacts/beads_data.py:141-154; src/sase/ace/tui/widgets/artifacts/beads_pane.py:149-150`

`load_beads_snapshot` groups phases under epics with a nested scan: for every epic it re-scans all issues (`for epic in project_epics: sorted(issue for issue in issues if PHASE and parent_id == epic.id)`), which is O(epics x issues). `BeadsPane.on_refresh` then calls `self._request_load(force=True)`, bypassing the existing store mtime key, so the full load (list + ready + blocked = three full event-store replays, plus the grouping) re-runs on every 10 s auto-refresh while the pane is visible.

Reproduce: open the Artifacts -> Beads pane on the sase project (7,034 beads, 949 epics) and time one refresh, or run a replica of beads_data.py:141-154 over the store's issues. Measured (research cld, verified by the lead): load_project_beads 2.24 s + grouping loop 0.56 s = ~2.8 s per refresh at 1x; at 2x the grouping alone is 3.41 s, at 4x 37.9 s (refresh ~48 s, longer than the 10 s interval, holding the GIL).

Fix: group phases by parent_id in one dict pass (O(n)); drop force=True from on_refresh so the store mtime key decides whether to reload. Optionally derive ready/blocked from a single store snapshot instead of three replays (ready/blocked semantics are core logic, so that part goes through sase_core).


Every visible Beads pane tick costs ~2.8 s of replay and GIL-held grouping today and grows quadratically (8.2 s at 2x, ~48 s at 4x the current 7,034 beads), stalling the ACE UI.

## Notes

[2026-10-09T10:12:48Z · sase-1h8.land] Superseded by sase-1h8.6 (tui-board, 7615e253d8 + sase-core 0506689b); verified by the sase-1h8 land agent on master 563f046a85. load_beads_snapshot now groups phases in one pass with a phases_by_parent dict (beads_data.py:141-153). BeadsPane.on_refresh and PlansPane.on_refresh call _request_load(force=False), and only on_explicit_refresh forces, so the fingerprint store key decides on auto-refresh ticks. load_project_beads reads list, ready, and blocked from one core bead_board_snapshot read. Remaining no-change cost is linear in active rows (133 ms at 8x); that is filed as sase-1ix.

## References

- research:202610/bead\_history\_cost\_and\_lossless\_archival/bead\_history\_cost\_and\_lossless\_archival\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1h5: TUI Beads pane refresh is O(epics x issues) and forced every 10 s: 2.8 s per tick today, ~48 s at 4x the store [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3y.cdx][1] | Independently audit every task bead created or +1ed in the fixed 48-hour window; evaluate impact, evidence, status, and overlap for cdx research | 1 |
| read-by | [agent:research.3y.cld][2] | Audit of task beads created in last 48h to rank most impactful work (research swarm cld) | 1 |
| read-by | [agent:research.3y.grk][3] | Audit recently created task beads for 48h impact ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md

<!-- sase:referenced-by:end -->

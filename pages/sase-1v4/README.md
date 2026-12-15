# Bead: sase-1v4 — Failed incident visual goldens show pre-NEEDS ATTENTION detail panel

[Bead Pages](../README.md) / sase-1v4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ux.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md) · **Size:** small
**Created:** 2026-11-22 16:04:18 EST · **Closed:** 2026-11-27 10:09:01 EST

## Description

Run the targeted visual check on a clean tree (no uncommitted changes):

  just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py::test_failed_clan_incident_by_status_collapsed_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_sessions.py::test_failed_session_incident_by_status_expanded_png_snapshot

Result: `counts: created=0 updated=2 unchanged=4 stale=0`; the two `*_120x40` goldens drift. Reproduces identically with `TZ=UTC`, and reproduces with the cause-chip resize changes stashed, so it is independent of that work. The `*_80x40` goldens and both `*_needs_attention_*` panel goldens are unchanged.

---

\## Bug

- **Location:** `tests/ace/tui/visual/snapshots/png/agents_failed_clan_incident_by_status_collapsed_120x40.png, tests/ace/tui/visual/snapshots/png/agents_failed_session_incident_by_status_expanded_120x40.png (tests: test_ace_png_snapshots_agents_clans.py::test_failed_clan_incident_by_status_collapsed_png_snapshot, test_ace_png_snapshots_agents_agent_sessions.py::test_failed_session_incident_by_status_expanded_png_snapshot)`

Run the targeted visual check on a clean tree (no uncommitted changes):

  just test-visual -- tests/ace/tui/visual/test_ace_png_snapshots_agents_clans.py::test_failed_clan_incident_by_status_collapsed_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_sessions.py::test_failed_session_incident_by_status_expanded_png_snapshot

Result: `counts: created=0 updated=2 unchanged=4 stale=0`; the two `*_120x40` goldens drift. Reproduces identically with `TZ=UTC`, and reproduces with the cause-chip resize changes stashed, so it is independent of that work. The `*_80x40` goldens and both `*_needs_attention_*` panel goldens are unchanged.


just test-visual drifts on master for these two nodes; the agent rows are pixel-identical (cause chips intact) and only the detail panel differs, so no user-facing defect, but the visual lane cannot go green until the goldens are regenerated.

## Notes

[2026-11-26T17:47:00Z · sase-1vb.land] sase-1vb land agent: the reported drift no longer reproduces on master f1eaded87c. A targeted 'just test-visual -- <both nodes>' run was check clean (created=0 updated=0 unchanged=4). Commit 232204f5f8 (2026-11-24, 'jump l to clan lone failed member or session failed turn') regenerated both *_120x40 goldens and both *_80x40 goldens after this bead was filed. Full CI visual-test also passed on 1e017d0def (run 45849428321). This task looks resolved and can be closed at triage.

[2026-11-27T15:09:01Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: 232204f5f8 (2026-11-24, ancestor of HEAD) regenerated both *_120x40 and *_80x40 failed incident goldens after filing; it is the latest commit touching them, and the sase-1vb.land note reports a clean targeted test-visual run on f1eaded87c plus green Full CI visual-test.

## Lineage

```mermaid
flowchart TD
    n0["sase-1v4: Failed incident visual goldens show pre-NEEDS ATTENTION detail panel [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vb.land][1] | Check whether sase-1vb visual-drift rebaseline interacts with this golden report | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vb.land/README.md

<!-- sase:referenced-by:end -->

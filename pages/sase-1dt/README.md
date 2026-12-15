# Bead: sase-1dt — Agents tab-strip PNG goldens (empty, query\_hides, feed\_unavailable) time out in wait\_for\_svg\_contains under load

[Bead Pages](../README.md) / sase-1dt

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1d7.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1d7.land.md) · **Size:** large
**Created:** 2026-09-30 19:56:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18n][1] | Same visual-harness wait-for-render timeout pattern under shared-host load |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18n/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1d7.7 (PROPOSED FOLLOW-UP note 2); filed by the sase-1d7 land agent on 2026-09-30.

---

\## Flake report

- **Test:** `tests/ace/tui/visual/test_ace_png_snapshots_agent_tab_strip.py::test_agents_tab_strip_empty_png_snapshot`
- **Repro:** `just fix-tui-screenshots --check -- tests/ace/tui/visual/test_ace_png_snapshots_agent_tab_strip.py`

Reported by phase sase-1d7.7 (note 2, 2026-09-30, while landing bulk-ack-scope-and-undo): the Agents tab-strip PNG goldens `test_agents_tab_strip_empty_png_snapshot`, `test_agents_tab_strip_query_hides_png_snapshot` and `test_agents_tab_strip_feed_unavailable_png_snapshot` in `tests/ace/tui/visual/test_ace_png_snapshots_agent_tab_strip.py` timed out in `wait_for_svg_contains` on the clean base tree (the phase's diff stashed) under shared-host load. The same run's attention golden (with off-tab unread) passed. One observation so far; fail rate unknown and not yet reproduced serially. Likely the same load-sensitive wait pattern as other visual-harness timeouts (for example sase-18n).

## Lineage

```mermaid
flowchart TD
    n0["sase-1dt: Agents tab-strip PNG goldens (empty, query_hides, feed_unavailable) time out in wait_for_svg_contains under load [ready]"]
```

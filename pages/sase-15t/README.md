# Bead: sase-15t — Stale visual goldens: wait\_modal and agent\_workspace\_tmux\_modal PNGs fail at HEAD

[Bead Pages](../README.md) / sase-15t

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ov--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ov.md) · **Size:** small
**Created:** 2026-09-21 18:09:58 EDT · **Closed:** 2026-10-26 13:52:02 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16a][1] | sibling stale-golden report for different PNG nodes; same regeneration remedy, different source drift |
| related | [bead:sase-16o][2] | Sibling stale-golden report for different PNG nodes (wait_modal, tmux_modal); same deliberate-regeneration remedy, different source drift |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16a/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16o/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_modals.py::test_wait_modal_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_agents_modals.py::test_wait_modal_beads_focused_png_snapshot tests/ace/tui/visual/test_ace_png_snapshots_agents_modals.py::test_agent_workspace_tmux_modal_png_snapshot`

Deterministic pixel diffs reproduce identically across runs: with the Agents-tab footer change fully stashed (pristine src) and HEAD goldens restored, just test-visual on the modals module fails the same three snapshots with byte-identical pixel counts (wait 3148/2804 material, tmux 17582/15666 material). Unrelated to the auto-approve toggle work; the goldens drifted before this change.

## Notes

[2026-10-26T17:52:02Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. test_agent_workspace_tmux_modal_png_snapshot, test_wait_modal_png_snapshot and test_wait_modal_beads_focused_png_snapshot all pass on HEAD (TZ=UTC -m visual, 3 passed); Full CI visual-test was green at 7423fa8380.

## Lineage

```mermaid
flowchart TD
    n0["sase-15t: Stale visual goldens: wait_modal and agent_workspace_tmux_modal PNGs fail at HEAD [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pb--1][1] | Need the candidate stale-goldens report to judge duplication | 1 |
| read-by | [agent:0pp--code][2] | Check sibling stale-golden report scope vs my drift list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pb.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pp.md

<!-- sase:referenced-by:end -->

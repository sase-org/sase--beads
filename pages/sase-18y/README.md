# Bead: sase-18y — Session panel fold-levels PNG test times out on the agent-xprompt anchor since sase-18g.2 detached xprompts into identity headers

[Bead Pages](../README.md) / sase-18y

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17m.5.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17m.5.1.land.md) · **Size:** small
**Created:** 2026-09-25 04:32:37 EDT · **Closed:** 2026-09-25 09:20:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-18g][1] | sase-18g.2 commit 4af219eba made the session-panel AGENT XPROMPT section conditional on non-detached xprompts, removing the anchor this test scrolls to |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-18g/README.md

<!-- sase:links:end -->

## Description

The session-panel fold-levels PNG test waits for an agent-xprompt Main-deck anchor that no longer exists for detached-xprompt sessions since sase-18g.2 (4af219eba). Root cause, impact, and fix direction are in the CI failure section below.

---

\## CI failure

- **Node:** `tests/ace/tui/visual/test_ace_png_snapshots_agents_agent_session_panel.py::test_agent_session_panel_fold_levels_and_member_override_png_snapshots`

Deterministic, not a flake: the test fails in its initial capture and both serial recovery attempts (sase-17m.5.1.4 visual run 9145426c3c614970a237fdbe8d04e83f), and again identically on a clean base tree during sase-17m.5.1.5.

Root cause: sase-18g.2 commit 4af219eba ("feat(ace): detach agent xprompts into identity headers") made the session-panel renderer emit the `AGENT XPROMPT` section only when the xprompt does NOT detach into the identity header (`src/sase/ace/tui/widgets/prompt_panel/_agent_display_agent_session_render.py`, `if not xprompt_detached: append_section_heading(header_text, "AGENT XPROMPT")`). In the test fixture the xprompt detaches, so the Main deck never has an `agent-xprompt` section anchor, and `scroll_main_section_to_top(page, "agent-xprompt")` times out after 15s. Later assertions `resolved_main_section(page) == "agent-xprompt"` are stale for the same reason.

Impact: blocks pixel proof and re-baselining of goldens `agents_session_conversation_level_1_120x40`, `agents_session_conversation_level_2_120x40`, and `agents_session_panel_level_2_120x40`, and leaves every full `just fix-tui-screenshots` run `partial`.

Fix direction: retarget the scroll/assert steps at the first conversation section that still exists for a detached-xprompt session (for example `agent-prompt`), or render the fixture non-detached if the conversation-at-xprompt capture is still wanted; then re-baseline the three goldens through a targeted `just fix-tui-screenshots` run and inspect each diff. Also check whether `_FOLD_INERT_AGENT_SECTION_IDS` in `src/sase/ace/tui/actions/navigation/_fold.py` still needs `agent-xprompt`.

Proposed by sase-17m.5.1.4 note #1 and sase-17m.5.1.5 note #1; routed by the sase-17m.5.1 land agent. Not caused by epic sase-17m.5.1 (the renamed test file carries the same failure the pre-rename `test_ace_png_snapshots_agents_family_panel.py` had after 4af219eba).

## Notes

[2026-09-25T12:38:44Z · sase-17d.land] Being fixed as epic work: sase-17d's land agent found that 4af219ebae (sase-18g.2) landed before sase-17d.10.1.4's a674dc91f1, so the epic's migrated test was wrong on landing (reproduced failing at master 8fd6a054fd). Moved into the child epic of sase-17d (phase files-spread-probe), which closes this task when fixed.

[2026-09-25T13:20:03Z · sase-17d.12.1] Fixed in phase sase-17d.12.1 (host-committed). test_agent_session_panel_fold_levels_and_member_override_png_snapshots now scrolls to and asserts the agent-prompt Main section (the first conversation section that still exists once the xprompt detaches into the identity header) instead of agent-xprompt. Re-baselined and inspected agents_session_conversation_level_1_120x40, agents_session_conversation_level_2_120x40, agents_session_panel_level_2_120x40, plus agents_session_panel_level_1_120x40, which was also stale from 4af219ebae (identity header now carries the detached xprompt). The test passes.

## +1 Evidence

> **+1** by `sase-17x.13.land` · 2026-09-25 08:30:10 EDT
> **Observed since:** 2026-09-25 06:59:04 EDT
>
> Independent repro by sase-17x.13.land at master ea130c678 (2026-09-25): test_agent_session_panel_fold_levels_and_member_override_png_snapshots fails in both the full just test-visual run and a targeted rerun with 'Timed out after 15.00s waiting for Main section anchor agent-xprompt'; it keeps every full visual check at status failed (drift counts are not computed).

## Lineage

```mermaid
flowchart TD
    n0["sase-18y: Session panel fold-levels PNG test times out on the agent-xprompt anchor since sase-18g.2 detached xprompts into identity headers [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-17d.12.1][1] | Task bead for fold levels PNG test I own | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17d.12.1/README.md

<!-- sase:referenced-by:end -->

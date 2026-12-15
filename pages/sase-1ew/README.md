# Bead: sase-1ew — test\_empty\_panel\_escape\_follows\_the\_hide\_panel\_binding flakes under parallel check, passes in isolation

[Bead Pages](../README.md) / sase-1ew

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.1.1.land.md) · **Size:** large
**Created:** 2026-10-02 14:51:32 EDT · **Closed:** 2026-10-26 13:58:52 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202610/prompt_space_and_project_cycle_latency.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-1al][2] | Adjacent ACE command-line panel pilot node with the same parallel-lane-only failure pattern; a shared timing fix may cover both |

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/prompt_space_and_project_cycle_latency.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1al/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1eq.1.1.7 (PROPOSED FOLLOW-UP note #2) and triaged by the sase-1eq.1.1 land agent. Not caused by epic sase-1eq.1.1: the epic changed only sase-core, and this ACE command-line test does not consume the directive or macro catalog surfaces it changed.

The test opens the command-line panel with `hide_panel` rebound to `f8`, then presses Escape inside `asyncio.wait_for(page.press("escape"), timeout=1.0)`. The likely cause is the fixed 1-second pilot-press budget, which a loaded parallel pytest lane can exceed. That is not proven yet; investigate before changing anything. Never weaken the assertion. Adjacent family: sase-1al (a different node in `test_panel_shell.py` with the same parallel-lane-only failure pattern).

---

\## Flake report

- **Test:** `tests/ace/tui/command_line/test_panel_shell_pilot.py::test_empty_panel_escape_follows_the_hide_panel_binding`
- **Repro:** `just check`

Failed in sase check ToolRun be10642d5e6eb75dc01985981dba118c (scoped lane with 7 workers, 51601 passed and 5 failed, run for sase-1eq.1.1.7). Triage marked it KNOWN with witness ToolRun 113a355046bd2d7071046552723af448 (sase-1es.3 landing check). Phase 7 reported KNOWN witnesses from 6 agents and 6 workspaces. On 2026-10-02 the land agent ran it in isolation (`pytest tests/ace/tui/command_line/test_panel_shell_pilot.py::test_empty_panel_escape_follows_the_hide_panel_binding`) on sase acac8d83e0..e34386fee4: it passed. It fails only under parallel load and passes serially.

## Notes

[2026-10-26T17:58:52Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-1al. Same file and same grammar-readiness wait (page.wait_for(not is_command_line_grammar_pending), added by 3569571a73) as sase-1al; both nodes failed together with identical 'wait_for() timed out' in ToolRun 681db152 (10-11); one fix covers both. (Its plan link to prompt_space_and_project_cycle_latency.md is a mis-derived sase-1ex link.)

## Lineage

```mermaid
flowchart TD
    n0["sase-1ew: test_empty_panel_escape_follows_the_hide_panel_binding flakes under parallel check, passes in isolation [closed]"]
```

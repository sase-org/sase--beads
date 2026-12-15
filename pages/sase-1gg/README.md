# Bead: sase-1gg — test\_cancel\_saves\_once\_submit\_path\_quiet fails under full just check with FrontmatterPanel NoMatches

[Bead Pages](../README.md) / sase-1gg

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1g4.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1g4.1.1.land.md) · **Size:** large
**Created:** 2026-10-05 01:18:09 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1fy][1] | Same FrontmatterPanel.on_mount NoMatches('#frontmatter-raw') class; different pytest node, so this stays node-specific |
| related | [bead:sase-1g4.1.1.4][2] | Proposing phase note #2 |
| related | [bead:sase-1g5][3] | Same missing-widget class under a parallel just check; different pytest node |
| related | [bead:sase-j7][4] | Parallel-lane flake class epic. This node is a Textual compose race, not a confirmed process-global leak; sase-j7 note #85 already records it |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1fy/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g4/sase-1g4.1.1.4.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1g5/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1g4.1.1.4 note #2 during surface verification of epic sase-1g4.1.1.

just check ToolRun d1031947d02a0922a64213d8bde089ef failed this node under the 14-worker lane. FrontmatterPanel.on_mount raised textual.css.query.NoMatches('#frontmatter-raw') on FrontmatterPanel(id=frontmatter-panel, classes=hidden). An immediate isolation pytest of the same node on that tree passed (3.64s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. The surface diff did not edit frontmatter_panel.py.

Same missing-widget class as ready tasks sase-1fy and sase-1g5, and closed sase-pe, but a different pytest node. Those beads stay node-specific. Open epic sase-j7 already has DISCOVERED ISSUE note #85 for this node; the symptom is a Textual compose race, not a confirmed process-global leak, so this stays a node-specific flake rather than more sase-j7 scope.

---

\## Flake report

- **Test:** `tests/ace/tui/test_prompt_bar_hot_spare.py::test_cancel_saves_once_submit_path_quiet`
- **Repro:** `just check`

Proposed by sase-1g4.1.1.4 note #2 during surface verification of epic sase-1g4.1.1.

just check ToolRun d1031947d02a0922a64213d8bde089ef failed this node under the 14-worker lane. FrontmatterPanel.on_mount raised textual.css.query.NoMatches('#frontmatter-raw') on FrontmatterPanel(id=frontmatter-panel, classes=hidden). An immediate isolation pytest of the same node on that tree passed (3.64s call). Fail rate was not measured beyond that one full-lane failure and one isolation pass. The surface diff did not edit frontmatter_panel.py.

Same missing-widget class as ready tasks sase-1fy and sase-1g5, and closed sase-pe, but a different pytest node. Those beads stay node-specific. Open epic sase-j7 already has DISCOVERED ISSUE note #85 for this node; the symptom is a Textual compose race, not a confirmed process-global leak, so this stays a node-specific flake rather than more sase-j7 scope.

## Notes

[2026-11-03T16:23:23Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; Master Gate run 415340 reproduced this test's parallel Textual compose failure on 2026-11-03. I will diagnose whether it is still live and fix or leave a proposed follow-up with evidence.

## +1 Evidence

> **+1** by `toobig-8w.prompt_artifact_staging.0` · 2026-10-30 18:58:00 EDT
> **Observed since:** 2026-10-30 18:05:13 EDT
>
> Independent reproduction during prompt_artifact_staging split verification on 2026-10-30. sase tool run check 0d467feeeaae777248cd489a1b8bbb23 failed tests/ace/tui/test_prompt_bar_hot_spare.py::test_cancel_saves_once_submit_path_quiet with KeyError: "No 'text-area--gutter' key in COMPONENT_CLASSES" (triage NEW). Immediate isolation rerun on the same tree passed: 1 passed in 5.56s. Split only touched src/sase/core/prompt_artifact_staging*.py and tests/test_prompt_artifact_staging.py plus one goals import retarget; it did not edit ACE TUI or Textual CSS. Same node as this bead (fail in the parallel scoped lane, pass in isolation); this observation is a different exception than the original FrontmatterPanel NoMatches.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gg: test_cancel_saves_once_submit_path_quiet fails under full just check with FrontmatterPanel NoMatches [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1nf.2][1] | Need to identify existing ownership for unrelated check failures before noting the phase result | 1 |
| read-by | [agent:toobig-8w.prompt_artifact_staging.0][2] | Need the existing flake report before corroborating the prompt-bar NEW failure | 1 |
| read-by | [agent:toobig-am.archive_controller_build.0][3] | Need to check whether an existing active TUI test-flake effort causally owns the Archive focus failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-8w.prompt_artifact_staging.0/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-am.archive_controller_build.0/README.md

<!-- sase:referenced-by:end -->

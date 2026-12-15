# Bead: sase-1js — just symvision red: 11 unused public helpers in ace/tui/modals/update\_failure\_geometry.py

[Bead Pages](../README.md) / sase-1js

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md) · **Size:** small
**Created:** 2026-10-10 19:59:34 EDT · **Closed:** 2026-10-11 08:06:31 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1jp][1] | Sibling symvision unused-public failure on the same master; separate file and owner |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jp/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just symvision (lint (symvision) stage of just check)`

`just _lint-symvision` is deterministic static analysis (same tree, same result). At master 77ad508a6c it reports 11 unused public functions in `src/sase/ace/tui/modals/update_failure_geometry.py`: action_footer_lines, choose_outer_width, content_cell_width, footer_groups_for_width, hint_lines, is_cramped, logical_lines, max_cell_width, max_outer_size, pack_footer_lines, required_outer_width. All were added by 217a5439f5 ("feat(ace): adapt update failure dialog to content and terminal size", an ad-hoc apollo agent with no bead), so no epic owns them.

Usage outside the module (git grep): only `logical_lines` (8 src sites) and `hint_lines` (1 src site) are referenced from other src files; the rest are used only inside the module and by tests (choose_outer_width, is_cramped, max_outer_size, action_footer_lines, content_cell_width, pack_footer_lines) or not at all outside it (footer_groups_for_width, max_cell_width, required_outer_width). Fix per the symvision memory note: privatize module-internal helpers (adjusting tests to exercise the public entry points), keep genuinely shared ones public with a real cross-file caller, and delete any that are dead. Do not add blanket pragmas.

Proposed by sase-1jc.9 note #1, sase-1jc.11 note #3, and sase-1jc.12 note #4; reproduced by the sase-1jc land agent (ToolRun d149ccc8b78c563c53d20f299b833378, triaged KNOWN with witness 17dede15e22dfe4cc121a29f9489d6e8). Not caused by sase-1jc.

## Notes

[2026-10-11T12:06:31Z · 0zm--code] Privatized in-module-only helpers (including count_wrapped_rows) in update_failure_geometry.py, deleted dead choose_outer_width, and renamed project_for_done to _project_for_done. just _lint-symvision exited 0 with 'All public/private classes/functions are used properly!' Targeted tests (42) passed; sase tool run check 4201c8cc6ca82039c17b742c3d7bd418 succeeded (symvision stage included).

## Lineage

```mermaid
flowchart TD
    n0["sase-1js: just symvision red: 11 unused public helpers in ace/tui/modals/update_failure_geometry.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:6p--code][1] | Need the candidate report for symvision update_failure_geometry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.6p.md

<!-- sase:referenced-by:end -->

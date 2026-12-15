# Bead: sase-l9 — Stabilize test\_frontmatter\_panel\_populated\_png\_snapshot

[Bead Pages](../README.md) / sase-l9

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.zx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.zx.md) · **Size:** large
**Created:** 2026-08-13 15:39:18 EDT · **Closed:** 2026-08-14 10:46:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-dl][1] | retired broad-drift umbrella; this task narrows the work to one reproducible six-node signature. |
| related | [bead:sase-lo][2] | three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather tha... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-dl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lo/README.md

<!-- sase:links:end -->

## Description

On 2026-08-13, an isolated strict visual run on current HEAD fails test_frontmatter_panel_populated_png_snapshot and five sibling frontmatter-panel nodes (error, cell_edit, ghost_row, raw_diagnostics, saved_feedback) with the same exact 325 changed/material-pixel signature. The snippet-pane-frame diff does not affect solo prompt panes or frontmatter styling, and restoring the unrelated update-mode rewrites makes all six failures reproduce unchanged against HEAD. Diagnose and pin the shared alpha/rendering source for these six nodes, preserving exact local pixel equality rather than blindly accepting drift. Retired umbrella sase-dl forbids another broad +1, so this is the required node-specific follow-up.

## Notes

[2026-08-13T19:39:46Z · zx] RELATED: sase-dl — retired broad-drift umbrella; this task narrows the work to one reproducible six-node signature.

[2026-08-14T14:46:36Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are per-node visual-snapshot stabilizations (artifacts/beads provider inventory, frontmatter panel, preview panel reference, the low-alpha xterm-256 palette audit) plus the just test-visual-update blast-radius defect. The PNG suite is excluded from 'just test' and 'just test-cov', so none of these blocks the shared check/check-full gates, and today's 'tools/selection_health --fail-on-new-flake' run names 12 reproducible flakes, none of them a PNG node. The update-mode hazard in sase-lo is real but mitigated by review discipline (goldens land in a diff). Re-file with a +1 if a golden mismatch blocks a landing.

[2026-08-25T21:59:54Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-dl

## Lineage

```mermaid
flowchart TD
    n0["sase-l9: Stabilize test_frontmatter_panel_populated_png_snapshot [closed]"]
```

# Bead: sase-la — Stabilize test\_preview\_panel\_reference\_png\_snapshot

[Bead Pages](../README.md) / sase-la

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.zx](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.zx.md) · **Size:** large
**Created:** 2026-08-13 15:40:30 EDT · **Closed:** 2026-08-14 10:46:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-dl][1] | retired broad-drift umbrella; this task isolates the one PreviewPanel node whose siblings pass. |
| related | [bead:sase-lo][2] | 'Stabilize test_preview_panel_reference_png_snapshot' describes the same mechanism from the other side ('the mismatch reproduces unchanged after restoring its unrelated update-mode golden rewrite'), i.e. another agent independently had a... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-dl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-lo/README.md

<!-- sase:links:end -->

## Description

On 2026-08-13, an isolated strict visual run on current HEAD fails test_preview_panel_reference_png_snapshot with 9,125 changed and 9,100 material pixels while 10 other PreviewPanel visual tests in the same file pass. The snippet-pane-frame diff does not touch PreviewPanel code or a mounted multi-pane prompt, and the mismatch reproduces unchanged after restoring its unrelated update-mode golden rewrite. Diagnose whether the reference-render fixture, theme/font inputs, or expected golden is stale and make this single node deterministic. Retired umbrella sase-dl forbids reopening broad drift, so this is the required node-specific follow-up.

## Notes

[2026-08-13T19:41:16Z · zx] RELATED: sase-dl — retired broad-drift umbrella; this task isolates the one PreviewPanel node whose siblings pass.

[2026-08-14T14:46:36Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are per-node visual-snapshot stabilizations (artifacts/beads provider inventory, frontmatter panel, preview panel reference, the low-alpha xterm-256 palette audit) plus the just test-visual-update blast-radius defect. The PNG suite is excluded from 'just test' and 'just test-cov', so none of these blocks the shared check/check-full gates, and today's 'tools/selection_health --fail-on-new-flake' run names 12 reproducible flakes, none of them a PNG node. The update-mode hazard in sase-lo is real but mitigated by review discipline (goldens land in a diff). Re-file with a +1 if a golden mismatch blocks a landing.

[2026-08-25T21:59:55Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-dl

## Lineage

```mermaid
flowchart TD
    n0["sase-la: Stabilize test_preview_panel_reference_png_snapshot [closed]"]
```

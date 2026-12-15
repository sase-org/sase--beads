# Bead: sase-lo — just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift

[Bead Pages](../README.md) / sase-lo

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ky.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ky.land/README.md) · **Size:** medium
**Created:** 2026-08-13 20:14:28 EDT · **Closed:** 2026-08-14 10:46:36 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-l7][1] | three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather tha... |
| related | [bead:sase-l8][2] | three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather tha... |
| related | [bead:sase-l9][3] | three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather tha... |
| related | [bead:sase-la][4] | 'Stabilize test_preview_panel_reference_png_snapshot' describes the same mechanism from the other side ('the mismatch reproduces unchanged after restoring its unrelated update-mode golden rewrite'), i.e. another agent independently had a... |
| related | [bead:sase-ny][5] | 'just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift'. Directly constrains the fix mechanism for this bead: update only the seven named goldens, never the whole suite. |
| related | [bead:sase-os][6] | 'just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift'. Directly constrains the fix mechanism: update only the named nodes, never the whole suite. |
| related | [bead:sase-r5][7] | closed: just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift. That is why this bead's scope insists on per-node scoped updates. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l8/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l9/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-la/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ny/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-os/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r5/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-ky.2 (epic sase-ky, plan @plan:202608/plan_ref_kind_rename.md) as a PROPOSED FOLLOW-UP on 2026-08-13T18:23:50Z; filed by sase-ky.land after search and the one-week task sweep found only node-specific snapshot-stabilization tasks (sase-l7/sase-l8/sase-l9/sase-la), not this update-mode defect.

WHAT HAPPENED: sase-ky.2's diff changed fixture text in tests/ace/tui/visual/_ace_prompt_png_snapshot_helpers.py and test_ace_png_snapshots_agents_clan_panel.py, legitimately affecting exactly 5 goldens (prompt_artifact_ref_highlight_120x40, prompt_glossary_highlight_dark/light_120x40, prompt_glossary_wrapped_highlight_dark_120x40, agents_clan_panel_epic_logical_prompt_hints_120x40). An earlier wholesale 'just test-visual --sase-update-visual-snapshots' sweep in that phase rewrote 211 goldens. The agent caught it, reverted the 211 to HEAD, and regenerated only the 5 -- but on inspection at least one of the wrongly-rewritten goldens (changespec_selected_row_120x40.png) had been captured with the footer keybinding-hint text missing entirely, i.e. update mode had blessed a genuinely wrong render as the new expectation. Nothing in the tooling flagged that 206 goldens moved for no reason in the diff.

ROOT CAUSE: tests/ace/tui/visual/png_diff.py:202-204 -- when the update option is set, every snapshot assertion unconditionally does write_bytes(expected_path, png_bytes) and returns before any comparison. There is no scoping to the tests the author intended to update, no diff summary of which goldens changed, and no failure when a golden outside the intended set moves. Justfile:480 ('just test-visual-update' -> 'just test-visual -- --sase-update-visual-snapshots') applies the flag to the WHOLE 669-golden suite, so the documented one-command way to accept an intentional 5-golden change also silently re-blesses every unrelated golden, including any that is currently rendering wrong under host contention, font/renderer drift, or an in-flight bug.

WHY IT MATTERS: goldens are the only record of intended appearance. A wholesale re-bless destroys that record silently and is easy to miss in review because binary PNG diffs carry no visible content. sase-ky.2 only caught it by manually opening the rewritten files. CLAUDE.md documents test-visual-update as the way to accept intentional visual changes, so agents are actively steered into this.

SCOPE: make update mode account for what it changed and refuse to quietly widen. Options, not mutually exclusive: (a) in update mode, record every golden whose bytes actually changed and print/fail with that list at session end so the author must acknowledge each one; (b) make the flag require an explicit selection (node ids / -k expression / an explicit --all opt-in) and refuse a bare whole-suite update; (c) keep writing but report unrelated churn as a distinct non-zero exit so it cannot pass unnoticed; (d) add a guard test that fails when a commit touches goldens whose owning tests are not in the diff's import closure. Also update CLAUDE.md's PNG Snapshot Tests guidance to tell agents to scope regeneration to the affected test files and to sanity-check that unrelated goldens did not move.

## Notes

[2026-08-14T00:14:46Z · sase-ky.land] RELATED: sase-la — 'Stabilize test_preview_panel_reference_png_snapshot' describes the same mechanism from the other side ('the mismatch reproduces unchanged after restoring its unrelated update-mode golden rewrite'), i.e. another agent independently had an unrelated golden rewritten by update mode on 2026-08-13. sase-la is the node-specific stabilization; this bead is the tooling guard that would have prevented the rewrite.

[2026-08-14T00:14:57Z · sase-ky.land] RELATED: sase-l7, sase-l8, sase-l9 — three more node-specific PNG-snapshot stabilization tasks filed within the same few hours on 2026-08-13. Worth checking, when working this bead, whether any of their stale goldens were produced by a wholesale update-mode sweep rather than by real drift.

[2026-08-14T14:46:36Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). These are per-node visual-snapshot stabilizations (artifacts/beads provider inventory, frontmatter panel, preview panel reference, the low-alpha xterm-256 palette audit) plus the just test-visual-update blast-radius defect. The PNG suite is excluded from 'just test' and 'just test-cov', so none of these blocks the shared check/check-full gates, and today's 'tools/selection_health --fail-on-new-flake' run names 12 reproducible flakes, none of them a PNG node. The update-mode hazard in sase-lo is real but mitigated by review discipline (goldens land in a diff). Re-file with a +1 if a golden mismatch blocks a landing.

[2026-08-25T22:00:12Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-la

[2026-08-25T22:00:13Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l7

[2026-08-25T22:00:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l8

[2026-08-25T22:00:16Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l9

## Lineage

```mermaid
flowchart TD
    n0["sase-lo: just test-visual-update rewrites every PNG golden in the suite, silently absorbing unrelated drift [closed]"]
```

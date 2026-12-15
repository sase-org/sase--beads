# Bead: sase-ma — Stabilize Models panel effort-picker PNG snapshot drift

[Bead Pages](../README.md) / sase-ma

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-m9.1.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-m9.1.1.land.md) · **Size:** small
**Created:** 2026-08-14 21:25:45 EDT · **Closed:** 2026-08-15 20:24:27 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-dl][1] | retired broad ACE PNG drift umbrella. This new task is intentionally narrower: one Models panel effort-picker snapshot with repeatable 111-pixel local drift, not the broad multi-surface renderer/provider drift tracked and canceled on sas... |
| related | [bead:sase-nq][2] | closed different Models-panel effort-picker drift; useful precedent for inspecting focused artifacts and accepting only an intentional golden change. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-dl/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nq/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-m9.1.1.2 while landing the shell-taxonomy epic. The Models panel effort-picker visual snapshot has a repeatable local 111-pixel PNG drift unrelated to shell terminology. Keep this distinct from the Artifacts/Beads select_entry_target failure routed to active epic sase-m6 and distinct from the retired broad PNG drift umbrella sase-dl. Scope: reproduce the specific Models effort-picker visual snapshot, inspect the actual/expected/diff artifacts under .pytest_cache/sase-visual, decide whether the UI changed intentionally or the fixture/renderer setup is unstable, and update only the focused code or golden needed for that node.

## Notes

[2026-08-15T01:26:09Z · sase-m9.1.1.land] RELATED: sase-dl — retired broad ACE PNG drift umbrella. This new task is intentionally narrower: one Models panel effort-picker snapshot with repeatable 111-pixel local drift, not the broad multi-surface renderer/provider drift tracked and canceled on sase-dl.

[2026-08-16T00:24:27Z · sase-mi.1] AUDIT sase-mi.1 at HEAD de83c802d: commit 28da68d4e redesigned the Models panel and regenerated models_panel_*effort_picker* goldens. just test-visual on test_models_panel_builtin_selection_effort_step_png_snapshot and test_models_panel_alias_selection_effort_step_png_snapshot: 2 passed in 7.18s. The old 111-pixel drift is not present against current goldens. Matrix: file:explicit:f844d28a2e9d3118782bcdfe

[2026-08-25T22:00:30Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-dl

## Lineage

```mermaid
flowchart TD
    n0["sase-ma: Stabilize Models panel effort-picker PNG snapshot drift [closed]"]
```

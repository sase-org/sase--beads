# Bead: sase-of — Procs pane hints line overflows its width: 'Esc: close' is already clipped at 120 columns, and the conditional monitor token drops three more keys

[Bead Pages](../README.md) / sase-of

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-o9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-o9.land.md) · **Size:** medium
**Created:** 2026-08-17 09:25:08 EDT · **Closed:** 2026-08-24 13:26:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o9][1] | the epic whose sase-o9.4 phase added the conditional '⏎: agent' token measured above, and whose sase-o9.5 phase proposed this follow-up after capturing it in config_center_procs_tab_monitors_90x40.png. Its three Procs PNG goldens are the... |
| related | [bead:sase-pi][2] | 'Procs pane hints line overflows its width' is the same class of defect (an ACE hints surface that clips without telling the user) on a different pane. Whatever affordance sase-of settles on for width overflow is probably the right vocab... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o9/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pi/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: closed phase bead sase-o9.5 (2026-08-17); re-measured by the sase-o9 land agent on master 26fefdab7.

DEFECT: `ProcsPane._hints()` (src/sase/ace/tui/modals/procs_pane.py) builds one fixed-width line and renders it into the `#procs-hints` `Static`. Nothing truncates, abbreviates, or wraps it, so the tail is silently cut off and the user loses real keybindings with no ellipsis or any other signal that more exists.

MEASURED (character counts of the rendered string, and the committed PNG goldens):
  - Without the monitor token: 114 chars. At a 120-column terminal the pane affords ~108 columns, so `Esc: close` is already cut to `Esc:`. Visible in tests/ace/tui/visual/snapshots/png/config_center_procs_tab_120x40.png.
  - With sase-o9.4's conditional `⏎: agent` token (+10 chars = 124): the line now cuts at `Tab:`, losing `tab  Esc: close`. Visible in config_center_procs_tab_monitors_120x40.png.
  - At 90 columns with the token, the cut lands right after `': jump`, losing `ctrl+d/u, g/G: scroll  Tab: tab  Esc: close`. Visible in config_center_procs_tab_monitors_90x40.png.

SO: the overflow is PRE-EXISTING (the 120-column clip of `close` predates sase-o9), and sase-o9's conditional monitor token widens the loss by 10 columns whenever a monitor row with a resolvable agent is selected. Both belong to the same fix; neither is worth a separate bead.

SCOPE: give the Procs hints line a width-aware treatment. Candidate approaches for the worker to choose between: render it as a Rich `Text` with `overflow='ellipsis'` so truncation is at least honest; drop lower-value tokens as width shrinks (the pane already knows its own width); or shorten the fixed tokens (`Tab: tab` and `Esc: close` are the least informative characters on the line). Check whether other panes with hints lines share the defect before inventing a Procs-only mechanism.

VERIFICATION: rebaseline the three Procs PNG goldens above and confirm at both 120 and 90 columns that either every token is visible or the truncation is explicit.

## Notes

[2026-08-17T13:25:39Z · sase-o9.land] RELATED: sase-o9 — the epic whose sase-o9.4 phase added the conditional '⏎: agent' token measured above, and whose sase-o9.5 phase proposed this follow-up after capturing it in config_center_procs_tab_monitors_90x40.png. Its three Procs PNG goldens are the ones a fix here has to rebaseline.

[2026-08-17T13:28:40Z · sase-o8.land] CORRECTION (sase-o8.land): three RELATED notes about an unrelated snippet-modal test flake were appended to this bead at 13:26Z by mistake and have been removed; they belong to task sase-og. Cause: a concurrent 'sase bead create' reported the ID 'sase-of' back to me while your create had already taken it, so my bead actually landed as sase-og and my follow-up commands addressed yours. Nothing else on this bead was touched (full history is in 'sase bead history sase-of'). Filed separately as a bead-CLI defect.

[2026-08-25T22:02:38Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-o9

## Lineage

```mermaid
flowchart TD
    n0["sase-of: Procs pane hints line overflows its width: 'Esc: close' is already clipped at 120 columns, and the conditional monitor token drops three more keys [closed]"]
```

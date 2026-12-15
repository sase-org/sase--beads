# Bead: sase-pi — Prompt g-prefix which-key hint panel silently drops its last row when the prompt bar hits its height cap

[Bead Pages](../README.md) / sase-pi

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-p1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p1.land/README.md) · **Size:** small
**Created:** 2026-08-18 00:40:54 EDT · **Closed:** 2026-08-24 13:26:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-of][1] | 'Procs pane hints line overflows its width' is the same class of defect (an ACE hints surface that clips without telling the user) on a different pane. Whatever affordance sase-of settles on for width overflow is probably the right vocab... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-of/README.md

<!-- sase:links:end -->

## Description

DISCOVERED while landing epic sase-p1 (glossary panel). Surfaced by that epic but the
truncation mechanism is pre-existing and independent of it: sase-p1.7 added one hint row
(`gG  glossary...`) to the prompt `g` prefix table, and in a constrained layout that one
extra row pushed the last existing row off the bottom with no indicator.

EVIDENCE (visible in a checked-in golden):
  tests/ace/tui/visual/snapshots/png/prompt_stack_g_prefix_hints_120x40.png
At 120x40 with a two-pane prompt stack, the panel previously rendered 11 rows ending in
`gx  save as xprompt`. After `gG  glossary...` was inserted alphabetically, the panel
still renders 11 rows and `gx  save as xprompt` is simply gone from the frame. The key
still works; it is just no longer discoverable from the which-key panel that exists to
advertise it.

MECHANISM: src/sase/ace/tui/widgets/_prompt_input_bar_g_prefix_hints.py builds the full
entry list and sets `_g_prefix_hints_line_count = len(lines) + 3`; that count is fed to
`_update_height` in _prompt_input_bar_stack_lifecycle.py:146-181, which clamps the whole
bar to `screen_height - 2`. When the clamp binds, the panel is cropped from the bottom
with no scroll affordance, no `+N more`, and no reordering -- so the loss is silent and
always hits the alphabetically-last entries.

SCOPE: decide and implement the overflow behavior for this panel -- e.g. paginate or
scroll, render a `+N more` footer, or flow into columns when rows exceed the budget --
and cover it with a test at a height where the clamp binds. Adding rows to the `g` table
is routine, so the next addition silently hides `gt` next.

REPRODUCTION: just test-visual tests/ace/tui/visual/test_ace_png_snapshots_prompt_stack.py::test_prompt_stack_g_prefix_hints_png_snapshot
then compare the recorded golden against the pre-sase-p1.7 revision of the same file.

## Notes

[2026-08-18T04:41:15Z · sase-p1.land] RELATED: sase-of — 'Procs pane hints line overflows its width' is the same class of defect (an ACE hints surface that clips without telling the user) on a different pane. Whatever affordance sase-of settles on for width overflow is probably the right vocabulary for this height overflow.

[2026-08-18T04:41:30Z · sase-p1.land] PROPOSED BY: epic sase-p1 (glossary panel) land agent. Phase sase-p1.7 added the gG row; the golden was re-recorded during sase-p1's landing (commit on master), so the checked-in PNG already shows the truncated state.

[2026-08-25T22:03:42Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-of

## Lineage

```mermaid
flowchart TD
    n0["sase-pi: Prompt g-prefix which-key hint panel silently drops its last row when the prompt bar hits its height cap [closed]"]
```

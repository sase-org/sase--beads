# Bead: sase-wo — TUI modals bind bare uppercase keys without shift+letter twins, dead under CSI-u key reporting

[Bead Pages](../README.md) / sase-wo

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.p` · **Size:** medium
**Created:** 2026-09-04 12:16:41 EDT · **Closed:** 2026-09-18 14:52:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-192][1] | Sibling terminal key-encoding defect: modifier+letter bindings mis-delivered under tmux/CSI-u; a shared audit of shifted/ctrl-shifted defaults may fix both |
| related | [bead:sase-wk][2] | Adjacent kill-UX work: sase-wk hardens ,X kill of un-admitted launch bundles while sase-wo fixes uppercase kill/other mnemonics being unreachable under CSI-u key reporting; both touch how users stop work from the TUI |
| related | [bead:sase-wz][3] | The Choose clan removal deletes the cleanup panel's bare-uppercase C binding that sase-wo inventories as dead under CSI-u; sase-wo's remaining scope shrinks by one modal key |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-192/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wz/README.md

<!-- sase:links:end -->

## Description

Roughly 27 ACE TUI modal/pane modules bind bare uppercase mnemonic keys (for
example `("K", ...)`, `("D", ...)`, `("A", ...)`) without the paired
`shift+<letter>` alias that this codebase's own convention requires (see
`G`/`shift+g` in `procs_pane.py` + `TaskList`, `Y`/`shift+y` and `Z`/`shift+z`
in `repo_preview_modal.py`/`glossary_preview_modal.py`/`preview_panel_modal.py`,
and `shift+n` in `preview_panel_modal.py`).

Textual's extended-key parser (`textual/_xterm_parser.py`,
`_sequence_to_key_events`) always lowercases the letter and prefixes modifiers
when a terminal reports a shifted letter as a CSI-u sequence, so those events
arrive as key `"shift+k"` etc. and a bare `("K", ...)` binding never matches.
Terminals/muxers that re-encode shifted letters this way (tmux with
`extended-keys on/always`, foot, WezTerm/Ghostty CSI-u modes) therefore get
silent dead keys for every unpaired uppercase binding, while kitty-direct and
legacy terminals deliver plain text `"K"` and work.

Verified empirically against the installed Textual 8.0.1:
`XTermParser().feed("\x1b[107;2u")` and `feed("\x1b[75;2u")` both yield key
`shift+k` (character None), while `feed("K")` yields key `K`.

Affected files (audited 2026-09-04 by scanning `src/sase/ace/tui/modals/*.py`
for single-uppercase binding keys with no matching `shift+<lower>` twin):
agent_cleanup_panel_modal (C, D, K); artifact_files_modal (+ rendering) (A, Y);
axe_entry_editor_modal, config_edit_modal, config_pane_widget,
custom_gate_modal, gate_action_output_modal, statistics_help_modal,
launch_approval_modal (G); disabled_provider_launch_modal (A); gate_debug_modal
(G, Y); gate_retry_modal (R); mentor_review_modal (A, K, N, P);
models_panel_selector_builder (E, J, K, W); models_panel (H);
notification_modal (M, R, S, V, Y); plan_approval_gate_data (G, Y);
plugins_browser_pane (A, H, I, U); prompt_submit_choice_modal (X);
stashed_prompts_modal (D); update_panel (A, E, P, S); user_question_modal (S);
xprompt_browser_pane (E); zoom_panel_modal (E, G, H, L); zoom_panel_search (E).
(`procs_pane.py` (D, K) is being fixed separately by the tale plan
"Fix silent no-op K (kill) keymap on the Admin Center Procs tab".)

The fix is mechanical: for each bare uppercase binding add the
`("shift+<letter>", same_action, same_description)` twin (and mirror any
`on_key` checks that compare `event.key` to the bare uppercase form, as the
existing `event.key in ("G", "shift+g")` handlers already do). Consider a small
shared helper or a lint/test that asserts every single-uppercase binding key in
`src/sase/ace/tui` has its shift twin, so new modals cannot regress.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/*.py BINDINGS lists (~27 modules, see description)`

In a terminal that reports shifted letters as CSI-u (e.g. tmux extended-keys on), open any listed modal and press an unpaired uppercase key such as M in the notification modal; the bound action never fires. Parser-level: uv run python -c 'from textual._xterm_parser import XTermParser; print([e.key for e in XTermParser().feed("\x1b[75;2u")])' prints ["shift+k"], which no bare ("K", ...) binding matches.

Every unpaired uppercase keymap in those modals is silently dead for users on CSI-u key-reporting terminal stacks; the same defect class already bit the Procs pane's K (kill) key.

## Lineage

```mermaid
flowchart TD
    n0["sase-wo: TUI modals bind bare uppercase keys without shift+letter twins, dead under CSI-u key reporting [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2j.cld][1] | Check whether ctrl+shift+o under tmux is a duplicate of this CSI-u key bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2j.cld/README.md

<!-- sase:referenced-by:end -->

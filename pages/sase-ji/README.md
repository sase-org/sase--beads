# Bead: sase-ji — Accept the '=' glyph in ACE keymap overrides

[Bead Pages](../README.md) / sase-ji

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j9.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j9.land.md) · **Size:** small
**Created:** 2026-08-10 20:15:53 EDT · **Closed:** 2026-08-12 08:03:11 EDT

## Description

Proposed by epic phase sase-j9.1 while adding the sibling '-' glyph alias. Reproduction at master c0238421b: .venv/bin/python confirms sase.ace.tui.keymaps.key_validation.is_valid_key('=') is False even though isolate_panels is bound to '=' by default and Textual names the glyph equals_sign. A user override written as isolate_panels: '=' is therefore rejected and reverted. Scope: add '=': 'equals_sign' to _KEY_ALIASES in src/sase/ace/tui/keymaps/key_validation.py, add focused validation/canonicalization coverage, and verify keymap loading accepts the raw glyph. This is a pre-existing latent gap, not caused by sase-j9.

## Notes

[2026-08-12T12:03:11Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): confirmed still live at HEAD 62951abcb -- is_valid_key('=') returns False while is_valid_key('-') returns True, because _KEY_ALIASES in src/sase/ace/tui/keymaps/key_validation.py maps '+' and '-' but not '='. So an override written as isolate_panels: '=' is still rejected and reverted, matching the report exactly. Kept out of the seven purely on impact: it affects a user who rebinds the one default already bound to '=', and the fix stays a one-line alias addition whenever someone picks it up. Reopen with a +1 if it bites in practice.

## Lineage

```mermaid
flowchart TD
    n0["sase-ji: Accept the '=' glyph in ACE keymap overrides [closed]"]
```

# Bead: sase-25g — Enter on the Sudo Request modal deselects the first command instead of running

[Bead Pages](../README.md) / sase-25g

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-259.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-259.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 03:54:40 EST

## Description

Proposed by phase bead `sase-259.1.2` (note #1); filed by the `sase-259.1` land agent, who reproduced it on master aaf7844031.

The Sudo Request footer and `docs/reference/automation/sudo.md` say `Enter` is "authenticate & run". The modal binds `enter` to `action_run` without priority. The focused `SelectionList` inherits its own `enter` binding from `OptionList` and takes the key first, so `Enter` toggles the highlighted command instead.

It predates the epic, which only added the `y` copy key to this modal.

Root cause and fix: make the `enter` binding in `SudoRequestModal.BINDINGS` a priority binding that stands aside while the feedback box or a button has focus. `Space` already toggles a command. Otherwise correct the footer and the docs. Add a test that presses `Enter` on the freshly opened modal.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/sudo_request_modal.py:SudoRequestModal.BINDINGS`

Open `SudoRequestModal` with two commands in a headless app and press `Enter`. The modal stays open with no result, and the selection goes from `['install', 'verify']` to `['verify']`.


A reviewer who presses `Enter` to run silently deselects the first command. Pressing the button afterward runs the request without it.

## Lineage

```mermaid
flowchart TD
    n0["sase-25g: Enter on the Sudo Request modal deselects the first command instead of running [open]"]
```

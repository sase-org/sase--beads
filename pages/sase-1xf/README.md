# Bead: sase-1xf — Custom-mode "action" keys never run: run\_action is called without being awaited

[Bead Pages](../README.md) / sase-1xf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xa.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xa.land.md) · **Size:** small
**Created:** 2026-12-12 12:30:25 EST

## Description

Proposed by epic phase sase-1xa.2 (note #1); confirmed in source by the sase-1xa land agent on master 4420f8a9ff.

Custom prefix modes let a sub-key run either a `shell` command or a built-in `action`. The `action` form has never worked. `CustomModeMixin._run_custom_mode_action` is a plain function that calls `self.run_action(action_name)`. `run_action` is a coroutine, so the call builds it and drops it. The action never runs and the user sees nothing. The phase agent saw this live, with the warning `coroutine 'FootprintTuiMixin.run_action' was never awaited`. Shell sub-keys work because they go through `asyncio.ensure_future`.

The bug dates from the commit that added custom modes (801096345c, 2026-03-13). It is not caused by sase-1xa.

Fix: run the coroutine (for example with the pump-task helper in `util/pump_tasks.py`, or by awaiting it in the caller), and tell the user when it fails, as the shell path does. Add a pilot test in which a custom-mode `action` key changes real app state. Running through `run_action` also records the action for Footprint under its own ID, so check that `_footprint_record_mode_key("custom", ...)` does not count it twice in a confusing way.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/custom_modes.py (CustomModeMixin._run_custom_mode_action)`

Configure a custom mode in ace.keymaps with a sub-key of the form {key: x, action: refresh}. In the TUI press the mode prefix, then x. The action does not run, and Python warns that the run_action coroutine was never awaited.

Every custom-mode sub-key that uses action instead of shell is dead, with no error shown.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xf: Custom-mode \"action\" keys never run: run_action is called without being awaited [ready]"]
```

# Bead: sase-26x — Ctrl+G then :q on an untouched draft launches an agent with only a project tag

[Bead Pages](../README.md) / sase-26x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26w](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26w/README.md) · **Size:** small
**Created:** 2026-12-28 19:44:57 EST

## Description

Ctrl+G on the main TUI screen (`start_last_vcs_macro_in_editor`) opens the external editor prefilled with the last project tag, for example `+dev `. If the user pressed it by mistake and leaves the editor normally with `:q`, SASE treats the untouched prefill as a finished prompt and launches an agent whose whole prompt is `+dev`. Only a nonzero exit (`:cq`) cancels.

Root cause: `EditorMixin._open_editor_for_agent_prompt` returns the file's content on exit 0 without comparing it with `initial_content` (it compares only on a nonzero exit). `_select_and_open_editor_for_home` then passes any non-empty result to `_finish_agent_launch`. No later check for a tag-only prompt was found in the launch code by search; a real launch was deliberately not tried.

Suggested fix: in `_select_and_open_editor_for_home`, treat an unchanged prefill as "cancelled" and show the existing "No prompt from editor - cancelled" toast. Keep the change there, because other callers of `_open_editor_for_agent_prompt` (such as editing a prompt from history) may intend an unchanged prompt to launch. Cover exit 0 unchanged, exit 0 edited, and exit 1.

Two related gaps in the same path, worth deciding on in the same change: it calls `self.suspend()` directly, so it prints no "waiting for your editor" line and writes no `external_tool_wait` record, unlike callers of `suspend_for_external_tool`.

---

\## Bug

- **Location:** `src/sase/ace/tui/actions/agent_workflow/_prompt_bar_mount_home.py::_select_and_open_editor_for_home`

Stubbed reproduction at 14c543784c, nothing launched: build a host from HomeMixin + EditorMixin, stub `resolve_editor` with a script that only runs `exit 0`, stub `_finish_agent_launch` to record its argument, and call `_select_and_open_editor_for_home("+dev ")`. Recorded launches: ['+dev']. With `exit 1` instead: no launch, toast "No prompt from editor - cancelled". By hand: press Ctrl+G on the Agents tab, then `:q` without typing (this launches an agent).


Anyone who hits Ctrl+G by accident and leaves with :q spends an agent run and a runner slot on an empty request.

## Lineage

```mermaid
flowchart TD
    n0["sase-26x: Ctrl+G then :q on an untouched draft launches an agent with only a project tag [open]"]
```

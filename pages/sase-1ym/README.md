# Bead: sase-1ym — Tmux modals show /home/anna as ~a when home is /home/ann, one of about 60 copied path helpers

[Bead Pages](../README.md) / sase-1ym

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:42:03 EST

## Description

About 60 small path helpers are copied around `src/`: the report counts 21 `display_path`, 14 `same_path`, and 27 normalizers. `content_layout.py:display_path` already exists, and its docstring warns against the substring replacement that some copies use.

Start with the visible bug. Both TUI tmux modals shorten the home directory with `path.startswith(home)`, so another user's home that shares the prefix is shown wrongly. With home `/home/ann`, the path `/home/anna/foo` is shown as `~a/foo`.

Then settle `same_path`: some copies resolve symlinks and others compare text, and none says which it means. Use one name for each meaning. `sase.core.paths.is_under` and `Path.is_relative_to` already split containment checks that way.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Bug

- **Location:** `src/sase/ace/tui/modals/agent_workspace_tmux_modal.py:_compact_path and src/sase/ace/tui/modals/tmux_agent_modal.py:_compact_path`

With `Path.home()` patched to `/home/ann`, `_compact_path("/home/anna/foo")` returns `~a/foo` in both modules; expected `/home/anna/foo`. The cause is `path.startswith(home)` followed by slicing. Reproduced on 534c897997 (+ the path-containment cleanup).


The TUI shows a wrong path. Only hosts with two home directories that share a prefix are affected, so this is cosmetic; the larger cost is the copies drifting apart.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1ym: Tmux modals show /home/anna as ~a when home is /home/ann, one of about 60 copied path helpers [ready]"]
```

# Bead: sase-1y5 — History, recents and the launch toast misread prompts that pick projects with %{+a \| +b}

[Bead Pages](../README.md) / sase-1y5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:56:43 EST

## Description

Proposed by sase-1xx.5 note #2 (epic sase-1xx); confirmed by the land agent on 370040eb26. It predates the epic.

For a prompt that picks projects with a group, the readers return either nothing or the last branch with a stray brace. Recents, history rows, the `project:` filter and the launch toast all build on them. They should treat a group whose branches only pick projects like a run of tags: the first project is the prompt's project, and every member counts for recents and filters. `_picks_only_projects` in `src/sase/macro/_parsing_vcs_targets.py` already finds such groups.

---

\## Bug

- **Location:** `src/sase/project_tags/tags.py effective_find_vcs_workflow_tag / effective_vcs_workflow_tag`

For `%{+bob-cli | +sase} do x`, `effective_find_vcs_workflow_tag` returns `#gh:gh_sase-org__sase} ` (wrong branch, stray brace) and `effective_vcs_workflow_tag` returns None.

Display and filtering only; launches use the right projects.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y5: History, recents and the launch toast misread prompts that pick projects with %{+a | +b} [ready]"]
```

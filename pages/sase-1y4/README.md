# Bead: sase-1y4 — A prompt that starts with a code fence loses the fence when #git:home is added

[Bead Pages](../README.md) / sase-1y4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** small
**Created:** 2026-12-14 09:56:34 EST

## Description

Proposed by sase-1xx.6 note #2 (epic sase-1xx); confirmed by the land agent. The pre-epic tree does the same.

The default ref is written at the start of the segment, on the fence's own line, so the opening fence is no longer at the start of a line. Put the ref on its own line when the body starts with a fence.

---

\## Bug

- **Location:** `src/sase/macro/_parsing_vcs_tags.py normalize_default_vcs_workflow_segment`

`normalize_default_vcs_workflow('```\n%{a | b}\n```\ndo x')` returns text starting '#git:home ```'. `plan_launch_slots` on that prompt gives 2 agents instead of 1.

Prompts that start with a fenced block and name no project. The shown count matches what launches.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y4: A prompt that starts with a code fence loses the fence when #git:home is added [ready]"]
```

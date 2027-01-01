# Bead: sase-2aq — bob-cli: let bob query read and filter the sase block inside a task

[Bead Pages](../README.md) / sase-2aq

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) · **Size:** medium
**Created:** 2027-01-01 07:18:11 EST

## Description

Proposed by phase `sase-29t.1.5` (note 2) and filed by the `sase-29t.1` land agent.

`bob query` cannot search inside a task's sase block. Neither Dataview's `T.text` nor the task fields of `bob query --tasks` include the nested code block. The JSON has `lineNumber` and `childLineNumbers` but no text for the lines below the task.

The phase needed the open tasks that contain a fixed `%q:N`. It had to read each note and cut the block out by line number. That script works, but every such question needs one.

**Proposal:** add a field to each task in `bob query --format json --tasks` with the text of its sase block, and make it usable in a filter. Use bob-cli's own block parser to find the block.

Nearby: `bob-cli-19v` (a list item's `parent` is an index, not a line number).

---

\## Feature proposal

Give each task in bob query --tasks a field with its sase block text, and allow filters on it.

Epic sase-29t.1 changes agent roles in sase. This is a bob-cli query feature that one of its checks would have used.

## Lineage

```mermaid
flowchart TD
    n0["sase-2aq: bob-cli: let bob query read and filter the sase block inside a task [open]"]
```

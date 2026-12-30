# Bead: sase-28m — Hook, mentor and comment writers can glue a section onto the last line of a project file

[Bead Pages](../README.md) / sase-28m

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.land/README.md) · **Size:** small
**Created:** 2026-12-29 22:52:41 EST

## Description

\## Bug

- **Location:** `readlines() in src/sase/ace/hooks/persistence.py:51, src/sase/ace/mentors/entries.py:70 and :270, src/sase/ace/mentors/status.py:119, :252 and :316, src/sase/ace/comments/operations.py:155`

Give a project file no newline at the end, then add a hook, mentor or comment entry to its last Patch. Whatever is inserted after the last line becomes a part of it. read_patch_lines in src/sase/ace/patch/locking.py returns the lines with that newline added, and ad8f0cb657 uses it for the commit writers. The damage was reproduced there, not in these writers.

It damages the last entry of the file as well as the new one. Suggested fix: use read_patch_lines in all of them, with one test per writer.

## Lineage

```mermaid
flowchart TD
    n0["sase-28m: Hook, mentor and comment writers can glue a section onto the last line of a project file [open]"]
```

# Bead: sase-28t — sase memory log hides the memory path on an 80-column terminal

[Bead Pages](../README.md) / sase-28t

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.land/README.md) · **Size:** small
**Created:** 2026-12-30 05:47:14 EST

## Description

Found while landing epic sase-27k.1 (reproduced on f943d8a048 and, with the same data, on the pre-epic tree 98d53ceaa6~1, so the epic did not cause it).

`_paths_panel` marks Reads, Agents, Last read and Last agent as `no_wrap`. Rich then takes all missing width from the columns that may wrap. One long agent name in "Last agent" is enough to shrink "Memory path" and "Last reason" to nothing. `_other_projects_panel` is built the same way.

The epic added a "From other projects" column and a `+project` chip in "Last agent", so between 90 and 110 columns the path is now cut to a few letters as well.

Fix direction: give "Memory path" a `min_width`, let "Last agent" shorten with an ellipsis, and drop "Last reason" first when space is short.

---

\## Bug

- **Location:** `src/sase/memory/cli_log.py:_paths_panel and _other_projects_panel`

COLUMNS=80 sase memory log -p bob-cli prints Reads, Agents, Last read and Last agent, but no Memory path and no Last reason. COLUMNS=170 shows them.

Agents and piped output get 80 columns by default, so the log does not say which file was read. --json is unaffected.

## Lineage

```mermaid
flowchart TD
    n0["sase-28t: sase memory log hides the memory path on an 80-column terminal [open]"]
```

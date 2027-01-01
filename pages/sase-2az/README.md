# Bead: sase-2az — Dismissing a finished agent before its standing run is judged records the run as interrupted

[Bead Pages](../README.md) / sase-2az

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ax.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2ax.cld/README.md) · **Size:** small
**Created:** 2027-01-01 14:15:57 EST

## Description

A standing run is judged only after its project's primary checkout has the run's commit, which can take hours. `look_at_agents` reads each agent's outcome from `done.json` at that later moment. Dismissing an agent in the Agents tab deletes `done.json` (`delete_agent_artifacts` in `src/sase/ace/tui/actions/agents/_killing_utils.py`), so `_endings` in `src/sase/axe/standing_agents.py` finds no outcome and calls the finished agent interrupted.

Root cause: the run's end is read again at settlement instead of being kept when its last agent ends. `tend_open_runs` in `src/sase/axe/standing_settle.py` already saves `ended_at` at that moment.

Possible fix:

- When the last agent has ended, save how each agent ended in the `OpenRun` file and judge from that.
- In sase-core `axe_chop/standing.rs`, an interrupted run whose items are all gone returns `Interrupted`. `docs/reference/work-units/standing-tasks.md` says `interrupted` means that an item is still found. Return `Fixed` there.

---

\## Bug

- **Location:** `src/sase/axe/standing_agents.py:_endings; src/sase/axe/standing_settle.py:tend_open_runs`

Observed on athena: the agent of run sase-2al finished at 05:32 EST on 2027-01-01 and landed 383e8c0eca. It was dismissed at 07:36:31 and the run settled at 07:37:41 as interrupted, with the summary 'no longer found, was 1029 lines'. To see the mechanism now, call look_at_agents for job run 20261230T213309_566070: it reports 'interrupted' although sase-29s was settled as fixed, because its agent was dismissed later.

A success shows as a failure, and an interruption on an item that is still false uses up its free retry.

## Lineage

```mermaid
flowchart TD
    n0["sase-2az: Dismissing a finished agent before its standing run is judged records the run as interrupted [open]"]
```

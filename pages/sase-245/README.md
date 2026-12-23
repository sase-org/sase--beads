# Bead: sase-245 — SASE block analysis misses #plan and swarm calls nested inside user macros

[Bead Pages](../README.md) / sase-245

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-244](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-244/README.md) · **Size:** large
**Created:** 2026-12-23 15:01:53 EST

## Description

SASE block analysis reads only the macro names an author typed. A user macro that expands to a planning macro or to a `task_dispatch` swarm is analyzed as if it did neither, and nothing warns about it.

Found while researching bead sase-244, by compiling test blocks in memory with the installed SASE (sase ef744258fc, sase-core 7d6e2daffb). Nothing was launched.

Possible fixes: expand such macros before analysis, compute these facts from macro bodies when the catalog loads, or refuse a block whose expansion disagrees with its analysis. The shared logic belongs in sase-core.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/editor/sase_block/analyze.rs (resolve_macro, PLANNING_MARKERS); sase src/sase/bead/work_sase_block.py`

Define a user macro whose body is `%m:opus #grill #plan` (called `build` here) and a second whose body is `#research_swarm(plan=true,grok=true):: <text>` (called `deep`). Compile a `bob` task with `compile_sase_block_task_prompt(..., dry_run=True)` for each block:

- `%m:opus #grill #plan`: `plan_requested=True`, `is_planner=True`, output stores include `plans`.
- `#build`: `plan_requested=False`, `is_planner=False`, no `plans` store. The expanded prompt still tells the agent to plan.
- `#research_swarm(plan=true,grok=true):: ...`: compiled as a swarm.
- `#deep`: compiled as one ordinary worker, not a swarm, with no error. The first swarm member's `%id(cdx, clan=...)` line lands inside that worker's prompt.

Root cause: `resolve_macro` in sase-core compares only the authored call name with `PLANNING_MARKERS` (`plan`, `tale`, `epic`, `if_so_plan`) and reads `task_dispatch` only from that same macro. The catalog entries it receives carry no macro body, so it cannot look inside.


Any Bob task whose sase block uses such a wrapper macro. sase-bob gives it the wrong mode and size, and its visibility check never looks at the plans or research store. No block launched so far is known to hit this.

## Lineage

```mermaid
flowchart TD
    n0["sase-245: SASE block analysis misses #plan and swarm calls nested inside user macros [open]"]
```

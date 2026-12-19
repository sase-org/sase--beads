# Bead: sase-20j — sase run returns before detached runner writes agent\_meta.json, so immediate sase agent wait -a exits early

[Bead Pages](../README.md) / sase-20j

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.land/README.md) · **Size:** large
**Created:** 2026-12-18 20:48:11 EST

## Description

\## Bug

- **Location:** `src/sase/main/query_handler/_launch.py`

Launch a detached agent via `sase run` (which prints `Agent started (PID ...)` at `src/sase/main/query_handler/_launch.py:413,491`) and immediately invoke `sase agent wait -a` in a fresh `SASE_HOME`. Because the detached `run_agent_runner` child takes ~0.8-1s to finish Python startup (`_BOOT_CODE_IDENTITY`, imports) and write `agent_meta.json` / `submitted_prompt.md`, `sase agent wait -a` scans zero artifact dirs and exits 0 with `nothing to wait for: no matching agents are currently running` while the child is still starting.

Observed deterministically across all 4 `exercise-legs` in `release.yml` rehearse run 50210213481 (`https://github.com/sase-org/sase/actions/runs/50210213481`) and reproduced locally by phase `sase-1zz.4` (`sase-1zz.4` note #1). Worked around for the release exerciser in commit `5854e7dcd1` (`tools/exercise_release::_await_prompt_artifacts`), leaving the underlying CLI race unfixed. Consider seeding bootstrap `agent_meta.json` in the spawner before returning or making `sase agent wait` account for in-flight spawns.


Any script, automation, or CLI user that runs sase agent wait -a immediately after sase run misses the just-spawned agent and exits 0 with 'nothing to wait for'.

## Lineage

```mermaid
flowchart TD
    n0["sase-20j: sase run returns before detached runner writes agent_meta.json, so immediate sase agent wait -a exits early [open]"]
```

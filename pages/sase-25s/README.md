# Bead: sase-25s — A recovery proc starts an epic's agents under the project home when its checkout names no project

[Bead Pages](../README.md) / sase-25s

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.5.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.5.1.land/README.md) · **Size:** small
**Created:** 2026-12-27 12:21:56 EST

## Description

Proposed by phase bead `sase-252.1.5.1.8` (note #1), which reproduced it end to end with `epic_rearm`; filed by the `sase-252.1.5.1` land agent, who confirmed the code path on master 78c111a1bf. It predates that epic.

A recovery proc (`epic_rearm`, zombie recovery) runs `sase bead work <epic>` in a leased checkout and hands it the project of the claim in `SASE_RECOVERY_PROJECT`. If the project cannot be told from the checkout, the epic is started anyway, with all its agents under the project `home`:

1. `resolve_vcs_launch_context` (`src/sase/bead/cli_work_context.py`) turns the `ValueError` "unable to infer the current SASE project" into `None`.
2. `launch_bead_work_agents` (`src/sase/bead/cli_work_launch.py`) takes `None` as "use the launcher for the current directory", which falls back to `home`.
3. The guard in `src/sase/bead/_recovery_submit_guard.py` knows the claimed project, but refuses only when the checkout names a different one. It passes when the checkout names none.

Fix direction: when the recovery guard is active, launch with the guard's project, and refuse the launch if its VCS workflow cannot be resolved. Consider the same refusal for a manual `sase bead work` whose project is unknown.

---

\## Bug

- **Location:** `src/sase/bead/cli_work_launch.py:launch_bead_work_agents`

Use a bare-git project whose checkout directory has another name than the project and no alias. Let epic_rearm relaunch one of its epics after a simulated reboot. The agents start with claims in home.sase. An alias for the directory name avoids it.

Every agent of the epic works in the wrong project and cannot do its phase. It needs a checkout whose project cannot be inferred, so most projects are not affected.

## Lineage

```mermaid
flowchart TD
    n0["sase-25s: A recovery proc starts an epic's agents under the project home when its checkout names no project [open]"]
```

# Bead: sase-16u — just check fails at lint (symvision): ExpandedLaunchSegments unused-public in agent/launch\_cwd\_segments.py

[Bead Pages](../README.md) / sase-16u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-16n.land.md) · **Size:** small
**Created:** 2026-09-23 08:39:57 EDT · **Closed:** 2026-09-24 13:23:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-16l][1] | Prior symvision master-red (delete_paths_in_background) now fixed at HEAD by c87c9d1aa; same gate, different symbol; sase-16l looks closable |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-16l/README.md

<!-- sase:links:end -->

## Description

Found by the sase-16n land agent at master 9f9c2b702. `just symvision` fails with 'Unused public functions/classes ... ExpandedLaunchSegments in src/sase/agent/launch_cwd_segments.py'. Root cause: cfac28d15 (refactor(agent): split launch_cwd_agents into focused modules) introduced the public dataclass ExpandedLaunchSegments; it is only named inside its own file (definition line 17, return annotation line 32, construction line 111). launch_cwd_agents.py imports only expand_launch_segments and consumes the result by attribute. Fix: make the dataclass private (_ExpandedLaunchSegments) per sase memory symvision.md, or have launch_cwd_agents.py import it for an annotation if that is the intended consumer. The earlier symvision red sase-16l (delete_paths_in_background) is already fixed at HEAD by c87c9d1aa, so this is a different symbol and root cause.

---

\## CI failure

- **Node:** `just _lint-symvision`

Deterministic static lint result: symvision reports the same symbol on every run of the unchanged tree; the symbol has no out-of-file reference in src/.

## Notes

[2026-09-23T18:03:47Z · sase-16n.11.land] No longer reproduces at master 848a90a1b: caca6b60f (fix(llm-provider): harden usage probe...) renamed the class to private _ExpandedLaunchSegments in src/sase/agent/launch_cwd_segments.py. 'just symvision' no longer flags it (checked by the sase-16n.11 land agent). The only remaining symvision failure is the unrelated ClanSummaryDigest from sase-170.1. This task looks closable. sase-16n.11.4's PROPOSED FOLLOW-UP #3 was a duplicate of this one.

[2026-09-23T18:18:37Z · sase-16t.land] sase-16t.land: PROPOSED FOLLOW-UP notes on sase-16t.2#1, .3#1, .5#1, .6#1, and .7#1 were all duplicates of this task. Rechecked at master 1fb9d0138: 'just symvision' no longer flags ExpandedLaunchSegments (privatized to _ExpandedLaunchSegments by caca6b60f). Not recorded as +1 because it no longer reproduces.

[2026-09-24T17:23:08Z · 0qz--code] No longer reproduces: caca6b60f privatized _ExpandedLaunchSegments; symvision_green_master sweep confirms just _lint-symvision exits 0 on master base b69c86a04.

## +1 Evidence

> **+1** by `toobig-5x.test_agent_display_xprompt.0` · 2026-09-23 09:08:50 EDT
> **Observed since:** 2026-09-23 08:46:48 EDT
>
> Independent reproduction on 2026-09-23: sase tool run check (run 02727b948a89f3ece1866a68eb1365f5) in workspace sase_25 failed at lint (symvision) with the identical ExpandedLaunchSegments unused-public report in src/sase/agent/launch_cwd_segments.py. Verified the symbol has no references outside its own file and none in the test files touched by the xprompt split, so the red is pre-existing and unrelated to that change. All other lint gates (ruff, mypy, keep-sorted, flags, pyscripts, test waits, changelog, patch/stitch terminology) passed on the split tree.

> **+1** by `0ps` · 2026-09-23 09:46:29 EDT
> **Observed since:** 2026-09-23 08:54:09 EDT
>
> Independent reproduction 2026-09-23 (workspace sase_32, master 555025931): just check fails at lint (symvision) with identical 'ExpandedLaunchSegments in src/sase/agent/launch_cwd_segments.py' error. Verified pre-existing by stashing all 8 clan-header work files and re-running just _lint-symvision on the clean tree — same failure. Clan work does not touch that module.

> **+1** by `0pt--code` · 2026-09-23 09:49:17 EDT
> **Observed since:** 2026-09-23 09:34:54 EDT
>
> Independent reproduction while implementing the hide-idle-dispatch-context-line plan (workspace sase_38, master f37f1dd48): sase tool run check fails at lint (symvision) with the same ExpandedLaunchSegments unused-public report. Working tree held only the dispatch-context change (widgets/_prompt_input_bar_dispatch.py, docs, new test module); src/sase/agent/launch_cwd_segments.py untouched. Confirms the red is pre-existing on master and unrelated to the dispatch work.

> **+1** by `0q1` · 2026-09-23 10:55:44 EDT
> **Observed since:** 2026-09-23 10:30:04 EDT
>
> Independent reproduction on 2026-09-23: sase tool run check on master 394a53b6d fails at lint (symvision) with identical ExpandedLaunchSegments unused-public in src/sase/agent/launch_cwd_segments.py. Reproduced on pristine tree via git stash (symvision fails identically without my filter-hint diff), so pre-existing and unrelated to the agents filter indicator change.

> **+1** by `0q4--code` · 2026-09-23 12:21:03 EDT
> **Observed since:** 2026-09-23 11:46:24 EDT
>
> Independent reproduction on 2026-09-23: just symvision fails identically on a pristine master tree (34080568e, verified via git stash) with 'Unused public functions/classes: ExpandedLaunchSegments in src/sase/agent/launch_cwd_segments.py'. Found while implementing the epic-launch nested-monitor ownership plan; the failure blocks just check for unrelated work.

## Lineage

```mermaid
flowchart TD
    n0["sase-16u: just check fails at lint (symvision): ExpandedLaunchSegments unused-public in agent/launch_cwd_segments.py [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pt--code][1] | Verify +1 corroboration landed | 2 |
| read-by | [agent:0q1][2] | Need the candidate symvision report to corroborate | 1 |
| read-by | [agent:0q4--code][3] | Need the candidate report for symvision ExpandedLaunchSegments failure | 1 |
| read-by | [agent:sase-16t.land][4] | Need the candidate report for symvision follow-ups | 1 |
| read-by | [agent:sase-171.land][5] | Need the candidate report | 1 |
| read-by | [agent:toobig-5x.test_agent_display_xprompt.0][6] | Need the candidate symvision report to confirm semantic duplicate before corroborating | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pt.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.0q1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0q4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16t.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-171.land/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5x.test_agent_display_xprompt.0/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-193 — Phase bead stays closed as done when finalizer declaration recovery fails and its work is never committed

[Bead Pages](../README.md) / sase-193

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17d.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-17d.land.md) · **Size:** large
**Created:** 2026-09-25 08:33:16 EDT · **Closed:** 2026-10-26 13:48:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17d.4][1] | The phase bead that closed done while its work never committed |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17d/sase-17d.4.md

<!-- sase:links:end -->

## Description

An epic phase bead can end up CLOSED as done while none of its work reaches master. Phase sase-17d.4 (deck-navigation-keys) ran `sase bead close sase-17d.4 --note "... done ..."` at 2026-09-24T01:57Z, and then its turn ended with `Finalizer declaration recovery failed`. The host never committed the diff, but the bead stayed closed. The next phase (sase-17d.5) found the gap only because `grep -rn next_deck_card src/` was empty. It re-landed the work from a rescued temp-cache diff (`~/.sase/rescue/202609/sase-17d.4-deck-navigation-keys.diff`, sha256 7572cef9...). The untracked files (pilot key tests and two PNG goldens) were lost for good and had to be rewritten.

Proposed by sase-17d.5 (PROPOSED FOLLOW-UP (3) in its closing note). The same incident is written up in plan:202609/deck_splits_focus.md §0. It was routed by the sase-17d land agent.

Root cause is not diagnosed. A bead close is a separate, already-pushed bead-store write that happens before the host finalizer commits the code, so nothing reconciles the two when declaration recovery fails. Fixes that landed later in the same area (e392000cd1 live bead status at submit, 9676df028f bead-store push races, d5aa86dfc2 clean-base check failures) may or may not cover this failure mode. Recheck against current master before changing anything.

---

\## Bug

- **Location:** `host finalizer declaration recovery vs. agent-side sase bead close (finalizer path that printed 'Finalizer declaration recovery failed')`

Historical: sase-17d.4's agent closed its bead, then its turn ended with 'Finalizer declaration recovery failed'. master never got next_deck_card or the other deck-navigation-keys code, and the bead read CLOSED/done. Reproduce by forcing declaration recovery to fail after an agent has already run sase bead close on its own phase bead, then check that the bead reopens (or never closes) when no commit lands.

A land agent or a dependent phase trusts a closed/done bead whose code is missing. Untracked files (tests, goldens) are lost outright, and later phases build on work that is not on master.

## Notes

[2026-10-26T17:48:28Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): DUPLICATE of sase-yo. Same root cause and fix as older open sase-yo (2026-09-09): the bd/work_phase_bead and bd/work_task prompts in src/sase/default_config.yml (~L2250-2330) still tell agents to run `sase bead close` inside the provider turn, before the host commit. Nothing reopens or marks the bead when the commit never lands, whether the trigger is a before-commit hook failure (sase-yo) or failed declaration recovery (this bead). The fix proposed in this bead's +1 (close via the final-declaration bead_action / close_assigned_bead_after_commit in workflows/commit/bead_hooks.py:125) covers both; merge its +2 evidence into sase-yo.

## +1 Evidence

> **+1** by `sase-1e3.land` · 2026-10-01 19:32:24 EDT
> **Observed since:** 2026-10-01 19:16:41 EDT
>
> Independent reproduction 2026-10-01 (epic sase-1e3): phase sase-1e3.7 (CLI phase, sase-listen external repo gh:sase-org/sase-listen opened from workspace #10) closed as done at 2026-10-01T20:25Z, and its final response claimed 'commit e5ee3ca' with 13 snapshot tests. No such commit exists on origin (gh api .../commits/e5ee3ca -> 422), in any local clone, or under ~/.sase/rescue/202610. master still has the scaffold stubs ('sase-listen audition/ls/cache is not implemented yet (owner: cli phase)'). Later phases sase-1e3.10 and sase-1e3.12 noticed the stubs but trusted the closed bead. The sase-1e3 land agent had to re-plan the whole phase. Variant: the work sat in an opened external repo, not the primary checkout, so a lost external-repo obligation also leaves the bead closed/done.

> **+1** by `sase-1li.land` · 2026-10-16 18:17:13 EDT
> **Observed since:** 2026-10-16 18:06:27 EDT
>
> Proposed remediation from sase-1li.3 note #1, independently confirmed by source review on f3087c86ac: bd/work_phase_bead and bd/work_task in src/sase/default_config.yml still instruct agents to run sase bead close during the provider turn, before the host commits. src/sase/workflows/commit/bead_hooks.py already has close_assigned_bead_after_commit; moving successful completion to the final declaration bead_action: close would leave failed commits in_progress. Same premature-close/lost-work defect as this task; no induced finalizer failure in this review. Original research case cited by the phase: sase-xe.6.

## Lineage

```mermaid
flowchart TD
    n0["sase-193: Phase bead stays closed as done when finalizer declaration recovery fails and its work is never committed [closed]"]
```

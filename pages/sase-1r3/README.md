# Bead: sase-1r3 — Define staged plan and carry handoff semantics for PR-mode projects

[Bead Pages](../README.md) / sase-1r3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1pj.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1pj.land.md) · **Size:** large
**Created:** 2026-11-03 12:11:22 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1pj][1] | Epic that introduced staged handoffs and listed PR-mode projects as a non-goal |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pj/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Define and implement staged-handoff semantics for PR-mode projects, where `builtin@commit` opens a pull request instead of pushing to the default branch. Epic sase-1pj (plan:202610/staged_handoffs.md, "Non-goals") made every turn-ending command stage its handoff and adopt it only after host finalizers settle; for plan proposals a dirty repository must commit (or file a typed deferral) before the plan gate publishes. In a PR-mode project that commit lands on a PR branch, not on master, so epic phase agents launched after approval start from a base that lacks the lander's or planner's commit. The proposal: decide whether PR-mode plan/epic handoffs should wait for the PR to merge, base successors on the PR branch, or refuse dirty plan proposals with a typed reason, and cover monitor/questions/pipe carry semantics for PR-mode the same way. Proposed by sase-1pj.1 (note #2), carried forward by sase-1pj.1.1.land (note on sase-1pj.1 #4), and triaged by the sase-1pj land agent.


The approved staged-handoffs plan lists PR-mode projects as an explicit non-goal ("record it as a PROPOSED FOLLOW-UP note"), and sase (this project) runs in direct-push mode, so the epic's acceptance never exercised PR-mode. Defining successor-base semantics for PR-mode is a new capability, not a defect the epic introduced.

## Lineage

```mermaid
flowchart TD
    n0["sase-1r3: Define staged plan and carry handoff semantics for PR-mode projects [ready]"]
```

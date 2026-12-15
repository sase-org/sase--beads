# Bead: sase-1y1 — A project branch that also sets a model sends later swarm agents to home

[Bead Pages](../README.md) / sase-1y1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:50:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xv][1] | Same symptom; sase-1xv fixed the case where each branch is only a project |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xv/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1xx.3 note #1 (epic sase-1xx); confirmed by the land agent on 370040eb26.

`%{+a | +b} #swarm` now runs one full swarm per project. That split only happens when every branch is exactly one workspace target. A branch with more in it, such as `+sase %m:opus`, is not a project axis, so only the swarm's first segment gets the group and every later agent gets the default `#git:home`.

Fix: let the axis accept a branch that has one target plus directives and carry the directives into each copy, or raise a launch error.

---

\## Bug

- **Location:** `src/sase/agent/project_axis.py _plan_axis (rejects a branch when `len(ref.split()) != 1`)`

`plan_launch_slots('%{+sase %m:opus | +bob-cli %m:sonnet} #research_swarm: foo')` gives 5 slots. The first two are in sase and bob-cli; the other three hold `#git:home`.

Three of five agents run in home, with no warning.

## Lineage

```mermaid
flowchart TD
    n0["sase-1y1: A project branch that also sets a model sends later swarm agents to home [ready]"]
```

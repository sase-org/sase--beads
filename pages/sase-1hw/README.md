# Bead: sase-1hw — sase agent wait --for-epic/--no-for-epic: follow a planner into the epic it launches from the shell

[Bead Pages](../README.md) / sase-1hw

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h7.land/README.md) · **Size:** large
**Created:** 2026-10-08 01:19:42 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h7][1] | Epic that added the %wait for_epic follow semantics this CLI flag would mirror |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h7/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-1h7.10 note #2 (PROPOSED FOLLOW-UP), triaged by the sase-1h7 land agent.
Explicitly listed as out of scope in plan 202610/wait_for_epic.md ("Out of Scope", research Q2).

`%wait` now follows a target into every epic it launches by default (`for_epic=true`), with a
per-occurrence `for_epic=false` opt-out. The shell-side `sase agent wait NAME...` command
("Block until the agents you name ... reach a terminal state") still returns as soon as a
planner finishes, even when that planner just launched an epic. Scripts like
`sase agent wait planner && just check-full` therefore race the epic's phases.

Proposal: add `--for-epic/--no-for-epic` to `sase agent wait`, reusing the shared
epic-follow decision (`sase.core.wait_dependency_resolution.resolve_wait_release` and the
sase-core `wait_epic_follow_reduce` reducer) so the CLI, `%wait`, and the TUI agree. Decide
the CLI default (the research recommended matching `%wait`'s default), how the JSON envelope
reports followed epics (reuse `describe_epic_follow` phrasing and the `epic_follows` shape
from `sase agent list -j`), and how exit codes treat a BLOCKED follow (likely exit 3,
"blocked on a human").

---

\## Feature proposal

Add --for-epic/--no-for-epic to sase agent wait, reusing the shared epic-follow release decision so the CLI, %wait, and TUI agree on when a planner-plus-epic wait settles, including JSON envelope and exit-code semantics for following/blocked states.

Plan 202610/wait_for_epic.md lists sase agent wait --for-epic/--no-for-epic (research Q2) under Out of Scope; sase-1h7.10 recorded it as a PROPOSED FOLLOW-UP.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hw: sase agent wait --for-epic/--no-for-epic: follow a planner into the epic it launches from the shell [ready]"]
```

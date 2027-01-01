# Bead: sase-2ah — Task swarm refusal test expects several\_projects for a second-step #git:dev but gets project\_position

[Bead Pages](../README.md) / sase-2ah

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29z--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29z.md) · **Size:** small
**Created:** 2026-12-31 19:43:09 EST

## Description

For the block 'SECRET / --- / #git:dev B' the plan is refused with project_position instead of several_projects. Found while verifying sase-29z on athena. Not checked on another machine, so it may depend on which projects are registered on the host.

---

\## CI failure

- **Node:** `tests/test_bead/test_task_swarm_plan.py::test_a_refusal_says_what_to_write_and_never_quotes_the_block[SECRET\n---\n#git:dev B-several_projects]`

Failed in all five runs on athena: the full lane, serial reruns, a clean export of 234b2ad03e, without the plan variables, and with an empty environment apart from HOME and PATH.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ah: Task swarm refusal test expects several_projects for a second-step #git:dev but gets project_position [open]"]
```

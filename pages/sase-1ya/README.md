# Bead: sase-1ya — %repeat with a %{a \| b} fan-out makes round two wait for an agent that never exists

[Bead Pages](../README.md) / sase-1ya

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xx.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xx.land.md) · **Size:** medium
**Created:** 2026-12-14 09:59:12 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1yh][1] | Same rebuild of each %repeat round's prompt in repeat_launcher.py; the fixes may collide |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yh/README.md

<!-- sase:links:end -->

## Description

Listed as a follow-up in the sase-1xx plan; confirmed by the land agent on 370040eb26. It predates the epic. Project groups are not affected: each project gets its own chain.

Round one's agents are named `audit.1.1` and `audit.1.2`, but round two gets `%wait:audit.1`. Round two should wait for every agent of round one, or the prompt should split into one chain per branch as it does for projects.

---

\## Bug

- **Location:** `src/sase/agent/repeat_launcher.py (the wait written for each round)`

`plan_launch_slots('%r:2 %id:audit %{a | b} do x')`: the third slot is `%id:audit.2.1` with `%wait:audit.1`, and no slot is named `audit.1`.

Repeated prompts with a model or text fan-out.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ya: %repeat with a %{a | b} fan-out makes round two wait for an agent that never exists [ready]"]
```

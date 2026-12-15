# Bead: sase-1xy — Swarms that use %if, %proc, %dispatch, or %hold lose their shared clan, wait context, and waiting rows

[Bead Pages](../README.md) / sase-1xy

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1mj.f0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mj.f0.md) · **Size:** large
**Created:** 2026-12-14 07:30:49 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xm][1] | Both are gaps in how typed admission handles agents that wait on each other. |
| related | [bead:sase-1xz][2] | Widening typed admission to cover these waits would expose more swarms to this bug. |
| related | [bead:sase-1y0][3] | Both are typed-admission launches that use %hold |
| related | [bead:sase-1y3][4] | Same typed-admission route; that bead covers clans and waits |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xm/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xz/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1y0/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1y3/README.md

<!-- sase:links:end -->

## Description

Typed admission starts each unit as its own one-segment launch, so a swarm that also uses
`%if`, `%proc`, `%dispatch`, or `%hold` does not behave like the same swarm without them:

1. `%clan(<name>, ...)` is create-only. When an earlier member already joined with
   `clan=<name>`, the declaring member dies with
   `ClanMembershipError: clan '<name>' already exists`. The batch launcher avoids this by
   reserving the clan once and passing `SASE_AGENT_CLAN_MEMBERSHIP` to every member
   (`prepare_clan_launches`); `dispatch_agent_unit` never sets it.
2. `agent_unit_dispatch_prompt` (sase-core) writes no `%wait` line for a wait the
   coordinator resolved. The agent starts with an empty `wait.artifacts` and
   `wait_chats`, and its metadata has no `wait_for`, so the Agents tab shows no waves.
3. A unit that is still waiting has no Agents-tab row, so the launch looks smaller than
   it is. The clan also has no tribe until its declaring member starts.

Seen live on 2026-12-14 in an agent-requested research swarm (request
`launch-041c3a3a-1161-44f1-b0de-8d53f5a1f283`). Plan `fix_agent_launched_swarms` moves
swarms without those directives to the ordinary launcher. This bead is for the prompts
that must stay on typed admission, including user launches.

---

\## Bug

- **Location:** `src/sase/agent/launch_admission_runtime.py (dispatch_agent_unit) and sase-core agent_launch/admission.rs (agent_unit_dispatch_prompt)`

Plan a swarm whose first segment joins a clan with clan=c.x, whose second declares %clan(c.x) and waits on the first, and whose third is a %proc. Admit it. The second agent is dispatched without %wait or the clan membership environment and fails with ClanMembershipError.

The member that declares the clan crashes at startup and its dependents run without it or never start. Affects user and approved launches that mix these directives with a swarm.

## Notes

[2026-12-14T13:34:05Z · 1mj.f0--code] Update from the fix that routed ordinary approved launches off admission: problem 1's crash no longer strands waiters. A named agent that exits before recording its name now settles as failed (launch_producer_settlement.py). Problems 1, 2, and 4 remain for swarms that must use admission.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xy: Swarms that use %if, %proc, %dispatch, or %hold lose their shared clan, wait context, and waiting rows [ready]"]
```

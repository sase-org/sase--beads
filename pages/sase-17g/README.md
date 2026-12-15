# Bead: sase-17g — SASE-owned inline-then-escalate for ToolRuns: sase tool run --detach, ceiling-bounded sase tool wait, sase monitor start --join

[Bead Pages](../README.md) / sase-17g

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-177.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-177.land/README.md) · **Size:** xlarge
**Created:** 2026-09-23 19:21:50 EDT · **Closed:** 2026-09-30 15:54:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17e][1] | Alternative/complement to up-front mechanical routing |
| related | [bead:sase-1pv][2] | inline-then-escalate design that only escalates when a provider ceiling exists |

_Plus 10 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17e/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1pv/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 3; the `sase tool`
roadmap's E2). Remove the need for an up-front inline-vs-monitor guess:

- `sase tool run --detach` starts a ToolRun without blocking.
- `sase tool wait <id>` waits bounded by the caller's synchronous ceiling.
- `sase monitor start --join <id>` adopts an already-running ToolRun into a monitor.

This lets an agent start a check inline and escalate to a monitor without cancelling
and rerunning it, making the cancel-and-restart failure mode (46+ Muse occurrences Sep
20-23) impossible. Likely crosses the sase-core boundary for ToolRun state.

---

\## Feature proposal

Proposed by phase sase-177.4 (epic sase-177; plan "Follow-ups" item 3; the `sase tool`
roadmap's E2). Remove the need for an up-front inline-vs-monitor guess:

- `sase tool run --detach` starts a ToolRun without blocking.
- `sase tool wait <id>` waits bounded by the caller's synchronous ceiling.
- `sase monitor start --join <id>` adopts an already-running ToolRun into a monitor.

This lets an agent start a check inline and escalate to a monitor without cancelling
and rerunning it, making the cancel-and-restart failure mode (46+ Muse occurrences Sep
20-23) impossible. Likely crosses the sase-core boundary for ToolRun state.


Epic sase-177 shipped the prompt-level and adapter-level fix; the plan explicitly lists this as a post-landing follow-up, not a phase.

## Notes

[2026-09-29T22:43:40Z · sase-1cp.land] SASE_PROVIDER_SYNC_CEILING_SECONDS is ready for this bead's ceiling-bounded wait. The agent runner sets it around each provider invocation and restores the previous value afterwards: Muse 600 when muse_synchronous_shell is on, Claude from the effective BASH_MAX_TIMEOUT_MS // 1000, and unset when the provider declares none. It is scrubbed at agent, monitor, and proc boundaries. A missing, non-integer, zero, or negative value is treated as absent. This lander's shell has the variable unset, which is the Grok adapter (no hard ceiling). Configurable soft ceilings for providers without a hard ceiling stay in this bead; sase-1cp did not add them.

[2026-09-30T19:54:55Z · sase-1cx.land] Implemented by epic sase-1cx (plan:202609/tool_run_escalation.md), landed 2026-09-30 by sase-1cx.land. Phases: sase-core cee9f49 (starter/join/release_join/sync_wait_budget, under sase pin c3042fd); sase 8804865f84 soft ceiling, 018061f6f2 detach, ba63b3d37c bounded wait, e032ec4d4a monitor -J, c68da8c475 inline escalation, f3899b4171 flag removal + guidance/docs/live harness. sase tool run --detach, ceiling-bounded sase tool wait/show -F, and sase monitor start -J/--join all ship unflagged, and an agent's plain sase tool run escalates at its budget instead of being killed. Landing smoke (temp project, slow=sleep 20, soft ceiling 5s, sacrificial starter): run exit 124 at ~5-6s with the full escalation block; show says 'detached by agent smoke-agent'; bounded re-waits end in wait exit 0 with exactly one run (succeeded 20.0s); killing the starter settles signaled/stop_requested 'starter agent smoke-agent ended without joining' in 6s. Lander shell: SASE_PROVIDER_SYNC_CEILING_SECONDS=14400, soft unset. Out of scope, filed as follow-ups: -f with -J (sase-1di), TUI detached/joined surfaces (sase-1dj), memory update (sase-1dk), default soft ceilings for Codex/Grok (sase-1dl).

## Lineage

```mermaid
flowchart TD
    n0["sase-17g: SASE-owned inline-then-escalate for ToolRuns: sase tool run --detach, ceiling-bounded sase tool wait, sase monitor start --join [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.final][1] | Lead E3/E4 research: check prerequisite/neighbor bead status and scope for landing criteria | 1 |
| read-by | [agent:research.2i.mus][2] | Research E3/E4: check escalate bead overlap with E4 | 1 |
| read-by | [agent:research.2t.cld][3] | Research: TUI integration of sase tool; need related open follow-up beads | 1 |
| read-by | [agent:research.9.cld][4] | Understand %proc/tool related open work for %proc->%tool research | 1 |
| read-by | [agent:research.q.cld][5] | Check whether sase-17g covers the ~9-minute caller kill that E6 routing targets | 1 |
| read-by | [agent:research.q.final][6] | Verify inline-then-escalate alternative to E6 predictive routing | 1 |
| read-by | [agent:research.q.mus][7] | E6-lite escalate scope check | 2 |
| read-by | [agent:sase-17p.land][8] | Land sase-17p: check status of bead related to the epic | 1 |
| read-by | [agent:sase-1cp.land][9] | Need whether the ceiling contract note is already on sase-17g | 1 |
| read-by | [agent:sase-1cx.land][10] | Landing sase-1cx: plan's landing step closes the originating feature bead sase-17g | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2t.cld/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.q.mus/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17p.land/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cp.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cx.land/README.md

<!-- sase:referenced-by:end -->

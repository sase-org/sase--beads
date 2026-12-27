# Bead: sase-25o.1 — Name research swarms after their bead, without the research. prefix

[Bead Pages](../README.md) / [sase-25o](README.md) / sase-25o.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.md) · **Assignee:** `sase-25o.1.land`
**Created:** 2026-12-27 09:01:01 EST · **Closed:** 2026-12-27 15:58:54 EST
**Plan:** [202612/strip\_research\_clan\_prefix.md](https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/strip_research_clan_prefix.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-263][2] | Found while landing this epic's task ownership checks, which touch the same selection code |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-263/README.md

<!-- sase:links:end -->

## Description

`#research_swarm` launches the clan `<bead-id>` (or a bare auto name when no bead is bound) instead of `research.<id>`, the swarm and the epic its planner creates are neighbors, and every consumer that relied on the prefix keeps working for both new and historical swarms.

## Notes

[2026-12-27T16:36:28Z · bob-dispatch] Bob task updated

\```text
+ Section: Goals
- Section: The Goal
\```

The Bob Task section of sase-25o is the current version.

[2026-12-27T19:25:28Z · sase-25o.1.land] DISCOVERED ISSUE: Landing probes at 314a642d83 with the isolated shape_cli fixture and captured spawns found unsafe transitions. A partial swarm retry with live alpha removed an unlisted X.1.2 via parent_timestamp pointing at X.final. An X.1.2 former assignee missing only its clan fields was deleted on both worker and swarm launches. An ungrouped X.final with launch_bead_id=other-9 was wiped. Worker replacement grouped missing generations and wiped unproven members. A live X.r0 with launch_bead_id=X and no assignee or a mixed historical clan with a live X owner did not stop a new swarm. Keep this epic open for exact ownership, liveness and wipe boundaries plus phone retries.

[2026-12-27T19:28:12Z · sase-25o.1.land] Landing audit and triage of every proposal. All three phases closed done with no NO COMMIT notes. The changed Goals heading on sase-25o leaves the same naming and neighbor goal. Confirmed five commits on origin defaults: SASE 99426f979a/314a642d83, sase-bob fe6c1e8, chezmoi 75d98983, plugin 53857e6. Checked post-start changes, including runner split cb7574264a and Bob #for parsing 7532733. These retain the metadata and naming path. Service and test splits, reboot and handoff recovery, Telegram config and snippets require no integration. Reruns passed 164 host, 197 plugin and 31 capture tests. No epic symbols. Outcomes: sase-25o.1.1 #1 stays in the landing repair because a mobile retry loses the tribe and Bob can bind an unprefixed non-owner. Same fix covers the pre-existing launch bead loss, so a separate task would duplicate it. For sase-25o.1.2 #1 I reproduced 13 baseline failures on clean Bob 7532733 and added +1 evidence to sase-22k (route visibility), sase-22t (six hold reasons) and sase-22u (six macro tests, pass with isolated HOME). For sase-25o.1.3 #1 I filed sase-25x for the first-load archive timeout. It predates any navigation and differs from sase-1ky and sase-1mj, so no +1 to them. No other proposals. Preserve skill deployment, capture rollout and the return to sase-25o for final closeout.

[2026-12-27T19:30:02Z · sase-25o.1.land] Additional landing follow-up: corroborated existing sase-1u2 for the deterministic project_dir fixture lookup error with interleaved test_bead paths. Collection creates two distinct test_bead package collectors, only the first sees the fixture. Grouped paths pass 164/164 and the real-plugin file passes alone. This pre-existing pytest issue is separate from the three phase proposals.

[2026-12-27T19:30:49Z · sase-25o.1.land] DISCOVERED ISSUE: Confirmed sase-25o.1.1 proposal 1 as a rename regression. Capturing retry_mobile_agent with %id(!cdx, clan=sase-9) and allocated sase-9.cdx.r0 passes only origin=typed and parses as sase-9.sase-9.cdx.r0. With the join-only metadata Bob decide binds it as single and the readout misses research. The old research.sase-9 prefix still suppresses a bind. Handle the existing loss of launch_bead_id together with the new loss of agent_clan_tribe and the doubled name in this epic, no separate task.

[2026-12-27T20:58:54Z · sase-25o.1.land--code] Landed and verified. All three phases closed done, with no NO COMMIT notes and no epic symbols.

Delivered on the default branches: SASE 99426f979a and 314a642d83, sase-bob fe6c1e8, chezmoi 75d98983, sase-research-artifacts 53857e6. The final repair below is in this turn's SASE changes, which the host commits after the turn (plan:202612/finish_research_swarm_relaunch.md).

Final repair, phone retries: a retried clan member now joins its generation once, under a clean name (sase-9.cdx.r0, not sase-9.sase-9.cdx.r0). It keeps its launch bead and the tribe its clan was launched in. Both are read from the source's own metadata before an optional kill. A planner named X.plan stays a clan member. An edit that changes the clan or the bead is followed, and other segments get nothing.

Final repair, task relaunches: every agent that a task launch replaces must be proven to be this task's. That covers members, former assignees, conflicting launch and assigned beads, and clans without a recorded generation. A cleanup that would reach an unlisted turn is refused as a whole. Finished retries of a replaced agent are listed. A running X.r0, or a running owner in another swarm, stops a second launch without needing an assignee. The facts are checked again right before the wipe.

Checks: sase tool run check passed (run f65783d3d54ecfb721897f2a93438903), including symvision and the scoped tests. Focused runs passed for task shapes, reservations, planner, epic relaunch, cleanup, wipe, mobile, clan tribe, research completion and neighbors. The real plugin was discovered (4 passed, none skipped). On the original source 44 of the first 51 ownership tests and 17 of the 31 phone tests fail, so they cover the reported faults. Two fixtures had members with only a name; they now record their clan, as real members do.

Drift since the lander's tips: SASE 9656c6a48e adds one test, which passes with this repair. chezmoi has two Telegram changes, a snippet and a password store fix. sase-bob has only the #for parser 7532733. None needs integration.

Proposals: sase-25o.1.1 (phone retry) is fixed here, including its older launch bead loss. sase-25o.1.2 found three groups of older Bob failures, corroborated on sase-22k, sase-22t and sase-22u. sase-25o.1.3 (first archive load timeout) is sase-25x, separate from banner repaint and pulse navigation. The pytest collection issue is corroborated on sase-1u2. No other proposals.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25o.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.1.land.md) | [sase-25o.1](sase-25o.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`c77b5e9`](https://github.com/sase-org/sase/commit/c77b5e9e253d77d0888c2f11b932a7cef791a9b3) | fix(bead): keep phone retries in their swarm and prove ownership before a relaunch | [sase-25o.1](sase-25o.1.md) | 2026-12-27 16:14:05 EST |
| sase--plans | [`sase--plans@176678e`](https://github.com/sase-org/sase--plans/commit/176678e63728e34e4c8402ca48e5e63d5be121d6) | docs(plans): mark the research swarm rename plan done | [sase-25o.1](sase-25o.1.md) | 2026-12-27 16:15:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25o.1.1][1] | Need epic decisions and notes | 1 |
| read-by | [agent:sase-25o.1.2][2] | Check epic decisions and notes | 1 |
| read-by | [agent:sase-25o.1.3][3] | Epic decisions and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.3/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-286.1 — Let coders, phases, and landers weigh more than planners

[Bead Pages](../README.md) / [sase-286](README.md) / sase-286.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-286--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.md) · **Assignee:** `sase-286.1.land`
**Created:** 2026-12-29 18:30:46 EST · **Closed:** 2026-12-30 13:32:31 EST
**Plan:** [202612/role\_queue\_weights.md](https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/role_queue_weights.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/role_queue_weights.md

<!-- sase:links:end -->

## Description

One setting makes every coder, epic phase, and lander claim 4 capacity units, the approval panel can override it per launch, and Bryan's machines run on 4x limits with today's heavy-agent concurrency under the new role weights and default budgets.

## Notes

[2026-12-29T23:34:11Z · bob-dispatch] Bob task updated

\```text
+ Note: I forgot to mention that I do not agree with the previous agent's suggestion that large phases in an epic use the same weight of 4 as other phases. They are planner agents, so they should have a weight of 1 (if they propose a tale, the coder agent will use a weight of 4). The epic lander should correct this before landing.
\```

The Bob Task section of sase-286 is the current version.

[2026-12-30T14:06:30Z · sase-293] DISCOVERED ISSUE: relaunching a phase or lander can lose its role weight, so it runs at 1 instead of 4.

1. TUI kill-and-edit (`,x`) never passes the role. `_handed_on_env` in src/sase/agent/relaunch_bead.py hands on the launch bead and clan tribe only, not `relaunch_queue_weight_role_env`. Four hand-relaunched agents (sase-286.1.4, sase-260.1.land, bob-cli-1ax.1.3, bob-cli-1ax.1.8) have no epic_bead_id, phase_bead_id or queue_weight_role in agent_meta.json. They weigh 4 only because `%q(w=4)` was typed into each prompt.
2. `sase agent restart` keeps the weight only when the old record has queue_weight_role, a candidate, or session role `code`. A phase or lander launched before ee7da25fdc has none of them. Calling the real helper on the live metadata of bob-cli-1aq.1.4, bob-cli-1aq.1.land, bob-cli-1ax.1.7 and bob-cli-1au.1.1 returned {} and resolved to 1.0. The same records resolve to 4.0 through `epic_weight_role` when left to wake.

Suggested fix: let relaunch_queue_weight_role_env fall back to epic_weight_role(meta) for a first turn, and call it from relaunch_bead.py too. sase-1yz tracks the same gap for the commit_expectation stamp. Found while answering sase-293.

[2026-12-30T14:35:56Z · sase-286.1.land] Landing triage. Remaining epic work goes into a tale: large/xlarge phases weigh 1 as planners (note 1), and every relaunch path keeps the role weight (note 2). Follow-ups: 286.1.1 note 1 and 286.1.3 note 1 (sase-bob Symvision pragmas) corroborated on sase-20b. 286.1.2 note 1 (flake) corroborated on sase-1ry. 286.1.4 note 2 (number-to-multiplier edit) predates the epic, reproduced, filed as sase-295. sase-1yz stays separate: it covers the commit_expectation stamp, not the weight role. The sase-11g note the plan asks for is recorded. Verified: 210 focused tests pass; the real engine admits 8 coders or 32 planners at limit 32 and queues the next one; core 5307ec6b, chezmoi bcda604e, and research-artifacts 65935e8 are in place.

[2026-12-30T18:32:31Z · sase-286.1.land--code] Landed. Large and xlarge phases launch without a weight role and weigh 1, also after a re-exec and at late admission; their coders take the coder role (4) on a claim of their own. Restart, automatic retry, kill-and-edit, phone retry, and hijack release all keep the role; a relaunched session starts over with the role of its first turn. The capacity lines and the Custom Approval preview count large phases at 1. Also fixed a sase test that phase .4 broke by dropping the research swarm's 0.25 weight. Verified: check 47bf9b877c0f2e2e2811455d0e81b143 passed every stage except one test, the known flake sase-1ry (74477 passed; that file then passed 3 of 3 alone); the 21 plan-gate images are unchanged. The landing triage of all follow-ups is in note 3.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-286.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.land.md) | [sase-286.1](sase-286.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`76796ea`](https://github.com/sase-org/sase/commit/76796ea71f2851cec235dde10c9a9b2551702f0b) | feat(queue): weigh large epic phases as planners and keep roles on relaunch | [sase-286.1](sase-286.1.md) | 2026-12-30 16:14:24 EST |
| sase--plans | [`sase--plans@2111fcc`](https://github.com/sase-org/sase--plans/commit/2111fccbc8fae707a8533ce463f254654faf6cbc) | chore(plans): mark role\_queue\_weights as done | [sase-286.1](sase-286.1.md) | 2026-12-30 16:20:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27r--code][1] | Attribute preexisting TUI footprint to the applicable ongoing work and check for existing repair evidence | 1 |
| read-by | [agent:sase-286.1.2][2] | Need epic notes | 1 |
| read-by | [agent:sase-286.1.4][3] | Epic notes | 1 |
| read-by | [agent:sase-28c][4] | Confirm phases still open before publishing | 2 |
| read-by | [agent:sase-293][5] | Read the lander's triage of the relaunch gap | 3 |
| read-by | [agent:sase-29b][6] | Status of remaining %auto work | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27r.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-286.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-286.1.4.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-28c/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-293/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29b/README.md

<!-- sase:referenced-by:end -->

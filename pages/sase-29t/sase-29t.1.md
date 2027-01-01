# Bead: sase-29t.1 — Per-project agent roles, and a way for light agents to ask to become a worker

[Bead Pages](../README.md) / [sase-29t](README.md) / sase-29t.1

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.land`
**Created:** 2026-12-30 23:09:54 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/worker_role_requests.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md

<!-- sase:links:end -->

## Description

Every project can set the weight and capacity of each agent role, Bryan's own config wins over it, and a planner or researcher that needs a heavy command can ask for the worker role and get it in the same turn, or in a next turn that starts by itself.

## Notes

[2026-12-31T14:47:02Z · sase-29y] DISCOVERED ISSUE: role lookup reads a stale primary checkout, so new +dev workers weigh 1 on all three machines. _role_config (src/sase/core/runner_slots/_queue_weight.py) reads the project's primary checkout, and nothing fast-forwards that clone. roles.worker.weight: 4 is on dev main (2d9e78c), but the clones at ~/projects/github/bbugyi200/dev are behind it: apollo at 7752adf (14 commits), athena at 26eb1b4 (5), hypnos at ecbde92 (6). Reproduced on apollo with sase dcfe340eaf: dev-4w--code resolved role=worker, weight=1, source=default; the same rule with 2d9e78c's config gives 4. Impact: phase switch (sase-29t.1.5) checks for weight 4 in dev on each machine but its script never updates the clones, so that check would fail on all three. Suggested: have the switch script run git pull --ff-only on the sase, bob-cli and dev primaries before the check. Also: installed sase already ignores queue.role_weights, so projects without their own roles.worker.weight give workers 1 until the switch lands. If Bryan adds a temporary roles.worker.weight: 4 to the user config, switch must remove it.

[2027-01-01T03:40:19Z · dev-4s.1.land] DISCOVERED ISSUE: tests/test_role_request.py can time out on a busy host. test_two_requests_at_once_never_share_the_same_units and test_four_light_agents_on_a_small_machine_all_get_their_turn raised queue.Empty with ten test processes running, and passed alone on the same tree. The file came with ca6fea19b4 (sase-29t.1.3). Reported by dev-4s.1.7 (#5), forwarded by the land agent of dev-4s.1.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) | [sase-29t.1](sase-29t.1.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.2][1] | Epic notes | 1 |
| read-by | [agent:sase-29y][2] | State of the Better Agent Roles epic phases | 1 |
| read-by | [agent:sase-2a0.cdx][3] | Verify selected request_limit option and current rollout state in linked worker-role epic | 1 |
| read-by | [agent:sase-2a0.cld][4] | Status of the roles epic that this feature depends on | 1 |
| read-by | [agent:sase-2a0.final][5] | Check which phases of the roles epic have landed | 1 |
| read-by | [agent:sase-2a0.gem][6] | Check implementation progress of Better Agent Roles epic | 1 |
| read-by | [agent:sase-2a0.grk][7] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.gem/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-29t.1 — Per-project agent roles, and a way for light agents to ask to become a worker

[Bead Pages](../README.md) / [sase-29t](README.md) / sase-29t.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.land`
**Created:** 2026-12-30 23:09:54 EST · **Closed:** 2027-01-01 07:34:43 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/worker_role_requests.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-2am][2] | The epic's agent_role and role_grant fields are where this was found |
| related | [bead:sase-2ap][3] | Planned follow-up of this epic |

_Plus 7 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-2am/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-2ap/README.md

<!-- sase:links:end -->

## Description

Every project can set the weight and capacity of each agent role, Bryan's own config wins over it, and a planner or researcher that needs a heavy command can ask for the worker role and get it in the same turn, or in a next turn that starts by itself.

## Notes

[2026-12-31T14:47:02Z · sase-29y] DISCOVERED ISSUE: role lookup reads a stale primary checkout, so new +dev workers weigh 1 on all three machines. _role_config (src/sase/core/runner_slots/_queue_weight.py) reads the project's primary checkout, and nothing fast-forwards that clone. roles.worker.weight: 4 is on dev main (2d9e78c), but the clones at ~/projects/github/bbugyi200/dev are behind it: apollo at 7752adf (14 commits), athena at 26eb1b4 (5), hypnos at ecbde92 (6). Reproduced on apollo with sase dcfe340eaf: dev-4w--code resolved role=worker, weight=1, source=default; the same rule with 2d9e78c's config gives 4. Impact: phase switch (sase-29t.1.5) checks for weight 4 in dev on each machine but its script never updates the clones, so that check would fail on all three. Suggested: have the switch script run git pull --ff-only on the sase, bob-cli and dev primaries before the check. Also: installed sase already ignores queue.role_weights, so projects without their own roles.worker.weight give workers 1 until the switch lands. If Bryan adds a temporary roles.worker.weight: 4 to the user config, switch must remove it.

[2027-01-01T03:40:19Z · dev-4s.1.land] DISCOVERED ISSUE: tests/test_role_request.py can time out on a busy host. test_two_requests_at_once_never_share_the_same_units and test_four_light_agents_on_a_small_machine_all_get_their_turn raised queue.Empty with ten test processes running, and passed alone on the same tree. The file came with ca6fea19b4 (sase-29t.1.3). Reported by dev-4s.1.7 (#5), forwarded by the land agent of dev-4s.1.

[2027-01-01T12:34:43Z · sase-29t.1.land] Verified: read the plan, both epic notes and every phase note, the four sase commits, and the sase-core, chezmoi and bugyi-chops changes. The reviewer decisions were followed: requests use the whole machine limit, workers stop at 0.75x, and only sase, bob-cli and dev set worker weight 4 (read from each project on athena). The plan's commands and reply table match the real output. No phase had a NO COMMIT note. sase tool run check passed (fa13a6d3adc59abcd501130b2a63e8e8).

Integrated: checked every sase commit since 4ccfd8195f. The worker default of 2, round-up shares, tale coders and daily capacity records all work with roles and needed no change. sase-research-artifacts docs still named queue.role_weights.coder and now name roles.worker.

Epic note 1 (stale checkouts): fixed by the switch; the three projects resolve to weight 4. Epic note 2 (test_role_request.py timeouts): fixed. The test gave each runner 60 s to start. A runner that started 65 s late reproduced queue.Empty; the new test passes that case and reports a dead runner at once.

Follow-ups:
- Null agent_role and role_grant in sase agent list -j: not a fault in this epic's code. Old processes write index rows without the new fields. Filed sase-2am.
- Wrong KNOWN label for a second cause in one test: filed sase-2an.
- Researcher role in the research plugin, after a release has %role: filed sase-2ap.
- bob query and sase blocks: filed sase-2aq.
- Found while checking: a red test in sase-research-artifacts, filed sase-2ao.
- Added +1 to sase-1im (probe test), sase-270 (git config lock), sase-25h (import gate) and sase-20b (symvision without sase-bob).
- Declined: wait.results menu test and import budget, both pass on 383e8c0eca (the budget is tracked by sase-29j); prettier test, already sase-1ui; a check tool for +dev, optional and nothing is broken; stale checkouts, done by the switch.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) | [sase-29t.1](sase-29t.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8c1a78c`](https://github.com/sase-org/sase/commit/8c1a78cfc3f6e08f68a7aa8f041cdf92e7d83faa) | test(roles): give role request runners time to start on a busy host | [sase-29t.1](sase-29t.1.md) | 2027-01-01 07:38:16 EST |
| sase-research-artifacts | [`sase-research-artifacts@ad656da`](https://github.com/sase-org/sase-research-artifacts/commit/ad656da1497d7eb0936e177fc1a5f18a82f5d284) | docs: name roles.worker as the setting for a planned coder | [sase-29t.1](sase-29t.1.md) | 2027-01-01 07:39:11 EST |
| sase--plans | [`sase--plans@7377c6a`](https://github.com/sase-org/sase--plans/commit/7377c6a125b904228b4a84774179ce4020d32179) | chore(plans): mark the agent roles epic plan done | [sase-29t.1](sase-29t.1.md) | 2027-01-01 07:39:50 EST |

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

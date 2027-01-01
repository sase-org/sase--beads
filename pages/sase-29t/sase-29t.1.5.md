# Bead: sase-29t.1.5 — Move Bryan's config and three machines over

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.5` · **Size:** medium
**Created:** 2026-12-30 23:09:56 EST · **Closed:** 2027-01-01 06:09:24 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

switch: replace `queue.role_weights` in the dotfiles with the worker capacity, then update athena, apollo and hypnos through one gate and check each one.

## Notes

[2027-01-01T04:22:48Z · sase-29t.1.5] Dotfiles: queue.role_weights replaced with roles.worker.capacity 0.75x, and the machine comments corrected (workers stop at 24 units on athena, 15 on apollo; one at a time on hypnos). Checked with the edited files in a scratch home: sase, bob-cli and dev resolve to weight 4 from the project and 0.75x from the user file. Remaining: the gate runs chezmoi update on all three machines, and its follow-up turn does steps 4 and 5 of the plan and closes this bead. No machine has 7cb1bc9c28 installed yet, and hypnos has no sase role.

[2027-01-01T04:22:59Z · sase-29t.1.5] PROPOSED FOLLOW-UP: bob query cannot search inside a task sase block — neither Dataview T.text nor Tasks description includes the nested fence, so finding open tasks with a fixed %q:N needs a script around the query JSON. A prompt or block field on tasks would fix it.

[2027-01-01T10:52:13Z · sase-29t.1.5--1] Gate approved: athena, apollo and hypnos all report switched (worker weight 4 from the project, 0.75x from the user file, for sase, bob-cli and dev; limits 24/15/4 units). Load check: athena has sase-29t.1.5--1 (worker, 4 units, no typed budget, started 10:50:58Z); apollo has dev-4y.1.3--3 queued 10:50:22Z with queue_capacity_from_role true, 0.75x = 15 units, not started yet; hypnos has no agents. Remaining: one real role request on athena by a light agent, asked for through a launch request, then close.

[2027-01-01T11:09:16Z · sase-29t.1.5--2] PROPOSED FOLLOW-UP: sase agent list -j reports agent_role and role_grant as null for live agents that have them — seen on athena 2027-01-01T11:06:35Z: role-request-check held a worker grant (agent_meta.json: granted 11:05:45Z, ended 11:06:39Z) and its row showed queue_weight 4 but role_grant null; sase-29t.1.5--2 has agent_role worker on disk and null in the list. scan_agent_artifacts with the same installed build returns both fields, so the loss is in the rows agent_list_entries uses. Cause not confirmed; one candidate is a process older than the install (sase service run from Dec 31, TUI from Dec 30) writing index rows without the fields.

[2027-01-01T11:09:24Z · sase-29t.1.5--2] Verified: athena, apollo and hypnos switched (sase, bob-cli, dev: worker weight 4 from the project, 0.75x from the user file; 24/15/4 units). Live role request on athena: role-request-check went from 1 to 4 units, granted at once 2027-01-01T11:05:45Z, after the switch, and returned to weight 1 when the turn ended. New workers: athena sase-29t.1.5--1 and --2 held 4 units with no typed budget; apollo dev-4y.1.3--3 is queued and held back by the role's 15-unit budget, not started; hypnos has had no agents. Typed limits: none above 24 on athena or 15 on apollo. No epic symbols left.

## Dependencies

- **Depends on:** [sase-29t.1.4](sase-29t.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md) | [sase-29t.1.5](sase-29t.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@75863ff`](https://github.com/bbugyi200/dotfiles/commit/75863ff3a3150c9117a518fa0d1146c75926a09a) | feat(sase): limit workers to 0.75x of each machine | [sase-29t.1.5](sase-29t.1.5.md) | 2026-12-31 23:30:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.5][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-29y][2] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.final][3] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.grk][4] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->

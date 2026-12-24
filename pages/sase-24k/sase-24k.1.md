# Bead: sase-24k.1 — Carry a Bob task's links onto its bead

[Bead Pages](../README.md) / [sase-24k](README.md) / sase-24k.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.land`
**Created:** 2026-12-24 10:22:02 EST · **Closed:** 2026-12-24 17:45:27 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_task_link_mirroring.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-24r][2] | Its phase sase-24k.1.1 added the owner lookup these three publishers should use |
| related | [bead:sase-24s][3] | The epic repairs the links sase-bob writes; this covers every other writer |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-24r/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-24s/README.md

<!-- sase:links:end -->

## Description

Every `bob` bead shows the tasks its Bob task is linked to, in Bob's own words. A linked task with a bead becomes a working bead link, one without a bead is copied when it has more than a title, and links added later still arrive.

## Notes

[2026-12-24T22:06:19Z · sase-24k.1.land] LANDING (sase-24k.1.land): not closed yet. One bug that this epic caused is left, and a tale is proposed that fixes it and then closes the epic.

THE BUG: when a new Bob bead loses its ID to another machine on its first push, a link "A — implemented by → B" stays on B with the old ID, so B claims to implement somebody else's bead. Other links keep the old ID in their reason. Reproduced with two clones on sase-bob 7fe7966, and a prototype repair fixed all four cases. sase-24k.1.3 note 3 had reported only the reason text.

VERIFIED on sase d7f11000ec, bob-cli 5284715ec, sase-bob 7fe7966:
- All six phases closed with commits: 37a0cc6092 (sase), 8ff120c22 (bob-cli), 5f81937, 0989755, 5c82fc9, 7fe7966 (sase-bob). No NO COMMIT notes. The code follows the four DECISIONS.
- Landing check 1: sase bob mirror on this task shows the linked title and bead:bob-cli-15m. Checks 2 to 5: covered by unit and e2e tests that pass. Check 6: each project links the other's bead to its own repository, and both pages exist.
- sase-bob unit suite: 2696 pass, 13 fail. The same 13 fail on f4851c6, before the epic. All 107 e2e cases pass, including the 6 gateway ones. sase-bob CI fails on the same tests as before the epic, minus one that it fixed.
- Late check on a copy of athena's ledger: 58 beads read, 7 links to add, one of them sase-24k to bob-cli-15m, and none on a second pass. Nothing was written.
- Later commits in the three repositories need no change for this feature.
- No epic-symbol entries.

PROPOSED FOLLOW-UPS:
- 1.1 note 1 (bead_url callers): reproduced, new task sase-24r.
- 1.2 note 1 (stale agent-note addresses): declined. sase-24k.1.6 retries the address in done/.
- 1.3 note 1, 1.4 note 1, 1.5 note 1, 1.6 note 1 (red tests): +1 on sase-22t, sase-22k and sase-22u. sase-24k.1.6 fixed the schema-version one.
- 1.3 note 2 (test setup): +1 on sase-20u (research plugin) and sase-219 (sase version floor).
- 1.3 note 3 (renamed bead): epic work, in the tale. SASE's own side of it is new task sase-24s.
- 1.6 note 2 (athena needs a newer bob): declined, already done. athena has bob 0.10.0+253.g5284715.

NOT DONE: athena still runs sase-bob f4851c6, so sase-24k has no live link to bob-cli-15m yet. Only Bryan can update it.

[2026-12-24T22:45:27Z · sase-24k.1.land--code] LANDED. The rename bug that this epic caused is fixed in sase-bob (plan:202612/bob_link_id_race.md), committed with this turn.

THE FIX: when the first push renames a new Bob bead because another machine published its ID first, draft_in_store removes the links it wrote with the old ID and writes them again with the new one, in a second machine write and push. It does the same for the redo repair, and follows a linked bead that the same push renamed. It never fails the draft: a link it cannot write again goes into DraftResult.unlinked for the late check. A draft that keeps its ID still makes one commit and one push.

VERIFIED for the fix:
- 12 new tests rename a bead for real, between two clones of one bare remote (one of them checks the draft that is not renamed). implemented by and tested by, each in both directions, end up right on the remote too. Links of the bead that won the ID survive. With the repair switched off, the 8 tests of a repaired link fail.
- sase tool run check in sase-bob: lint, format and mypy pass; 2708 tests pass and 13 fail, the same 13 as before (7 in test_reactions.py, sase-22t and sase-22k; 6 in test_macro_workflow.py, sase-22u).
- test_linked_tasks.py and test_real_sase_mirror.py pass with a debug bob built from bob-cli 5284715ec.

KNOWN LIMIT: when somebody already made a link with the same relation between the same two beads by hand, SASE's own merge replaces it before the repair runs. That is SASE's side, like sase-24s.

LANDING CHECKS (details in note 1): all six phases closed with commits on master in sase, bob-cli and sase-bob; the code follows the four DECISIONS; the plan's six landing checks pass; every proposed follow-up has an outcome; no epic-symbol entries.

NOT DONE: athena still runs sase-bob f4851c6, so sase-24k has no live link to bob-cli-15m yet. Only Bryan can update it.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-24k.1.land.md) | [sase-24k.1](sase-24k.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@20bbfc9`](https://github.com/bobs-org/sase-bob/commit/20bbfc98b7b2c1f0d01b5d2a101a68ea412be8e6) | fix(dispatch): repair Bob links when a new bead loses its ID | [sase-24k.1](sase-24k.1.md) | 2026-12-24 17:47:47 EST |
| sase--plans | [`sase--plans@e6c4850`](https://github.com/sase-org/sase--plans/commit/e6c4850fab8df9536a58095c7e9e86b57b4d6cc1) | docs(plan): mark the Bob task link epic done | [sase-24k.1](sase-24k.1.md) | 2026-12-24 17:48:38 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.1][1] | Parent epic context for phase sase-24k.1.1 | 1 |
| read-by | [agent:sase-24k.1.3][2] | Epic phase statuses and notes | 1 |
| read-by | [agent:sase-24k.1.4][3] | Epic notes | 1 |
| read-by | [agent:sase-24k.1.5][4] | Need epic notes and prior phase context | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md

<!-- sase:referenced-by:end -->

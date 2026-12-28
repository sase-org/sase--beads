# Bead: sase-25r.1 — Let a Bob task work on a bead that already exists

[Bead Pages](../README.md) / [sase-25r](README.md) / sase-25r.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-25r.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-25r.plan.md) · **Assignee:** `sase-25r.1.land`
**Created:** 2026-12-27 12:28:39 EST · **Closed:** 2026-12-27 22:37:35 EST
**Plan:** [202612/attach\_existing\_bead.md](https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/attach_existing_bead.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-26f][2] | The epic that lets a run work on an existing bead; its guard_close decision bears on this |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/attach_existing_bead.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-26f/README.md

<!-- sase:links:end -->

## Description

Naming a bead with #for in a Bob task's sase block sends the agent to that bead: nobody else starts it while the run is open, it closes with the run when the work is done, and SASE, the Task Card and the Agent Card all show which run is working on it. The same task can be created from the bead with `sase bob add`.

## Notes

[2026-12-28T02:25:09Z · sase-25r.1.land] LANDING CHECK (steps 1-2). I read the core, sase, sase-bob, bob-cli and bob-plugins changes of this epic and checked them against the plan's event table, the attach step and the five reviewer decisions. All nine phases are really done, except for the gap below. No child has a NO COMMIT note, and no epic symbols are left.

Tested at the current heads (sase 670db69a, sase-core d8e891bb, sase-bob 6106921, bob-cli f46f69ceb, bob-plugins b4bc37c6): all 22 works_on e2e cases pass, 163 sase tests around runs, closes, pages, doctor and the stale sweep pass, and the bob-plugins build, validate, docs and card tests pass. The sase-bob unit suite has 3678 passes and 13 failures. Those 13 are the known ones that also fail on clean fe6c1e8, before the epic.

Changes that landed meanwhile need no integration. sase bob add works with the new bob capture grammar 65 (covered by the e2e run above). bob task demote refuses a task that has a SASE recipe or an agent, so it cannot drop a #for or orphan its run (read in its code and docs, not run). The sase and sase-core commits since then do not touch this feature.

GAP LEFT, caused by this epic (from sase-25r.1.7 note 1): when a person or another run closed the named bead first, the Agent Card still says "Also closed sase-lk". The plan says the review must show that something else closed it. bead_note_facts in sase-bob writes closed no matter who closed the bead. A tale plan fixes this in bob-cli, sase-bob and bob-plugins, and then closes this epic.

FOLLOW-UP TRIAGE
- .1 note 1 (IDs in other streams after a move): duplicate, +1 on sase-24s with the works_on case.
- .2 note 1 (an old stale-cleanup gate can cancel a bead with a run): new task sase-26f. Not fixed here, because the reviewer chose guard_close = no, so whether to refuse is the reviewer's call.
- .3 note 1, .5 notes 1-2, .6 notes 1-2, .8 notes 1-4, .9 notes 1-3 (known sase-bob failures): +1 on sase-22t, sase-22k, sase-22u and sase-20u. The limit on HOME isolation from .8 note 4 is on sase-22u.
- .3 note 2 (four e2e failures): new tasks sase-26d (three capture cases) and sase-26e (privacy proof).
- .7 note 1 (who closed the bead): epic work, the gap above.
- .7 note 2 (keystroke timing test): duplicate, +1 on sase-20r.
- Found while checking CI, not caused by this epic: sase-26g (hijack canaries), and a DISCOVERED ISSUE note on bob-cli-18w.1 (package job).
No proposal was declined.

[2026-12-28T03:37:35Z · sase-25r.1.land--code] Note 1 holds the landing check and follow-up triage for all nine phases. The show_who_closed_the_bead tale closed the gap it identified. Review now credits this run only when SASE names it as the delivery, and distinguishes independent closes and cancellations. Verified all 22 real-store works_on cases, both older-Bob writers, bob-cli check and docs, plugin validation, unit and performance tests, and the deployed Obsidian smoke check. The sase-bob check had 3695 passes and only the 13 pre-existing failures, identical to run 150a13710b81e9f8ec53387a9441a0b8. No epic symbols remain.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25r.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25r.1.land.md) | [sase-25r.1](sase-25r.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@b5159cd`](https://github.com/bobs-org/sase-bob/commit/b5159cd016ba9447342ddfedbf11916e7c05b17a) | fix(dispatch): credit a bead close only to the run that delivered it | [sase-25r.1](sase-25r.1.md) | 2026-12-27 22:41:02 EST |
| sase--plans | [`sase--plans@8370ba6`](https://github.com/sase-org/sase--plans/commit/8370ba63d025db6305342bcdfffab6ea49e3b04f) | docs(plans): mark the existing bead attachment epic done | [sase-25r.1](sase-25r.1.md) | 2026-12-27 22:43:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25r.1.2][1] | Need epic state | 1 |
| read-by | [agent:sase-25r.1.3][2] | Need sibling phase state for the parent epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25r.1.3/README.md

<!-- sase:referenced-by:end -->

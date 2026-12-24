# Bead: sase-24k.1.5 — Copies of linked tasks that have no bead

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.5` · **Size:** medium
**Created:** 2026-12-24 10:22:05 EST · **Closed:** 2026-12-24 15:36:40 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

snapshots: in sase-bob, attach a Markdown copy of each linked task that has no bead and more than a title, without ever holding a dispatch.

## Notes

[2026-12-24T20:36:23Z · sase-24k.1.5] PROPOSED FOLLOW-UP: the 14 sase-bob tests already recorded in sase-24k.1.3 note #1 still fail on the clean base commit 0989755, so sase tool run check stays red without this phase — 7 in test_reactions.py, 6 in test_macro_workflow.py, and test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null.

[2026-12-24T20:36:40Z · sase-24k.1.5] sase-bob beads now carry a Markdown copy of each linked task that has no bead and has rows or media. The file is linked-<block-id>.md (numbered when IDs repeat), its row says "snapshot: <file>", and a task that could not be copied says "not copied". Dispatch, redo and sase bob claim all make them; sase bob mirror lists the planned files (linked_tasks.files in JSON) and uploads nothing. Limits: 8 files per bead, 32 KB per file, 30 seconds of uploading per pass. The files go up and are confirmed just before the bead is created, then attached by a second note in the same store mutation. Recovery ignores that note, so a linked task that changes before a retry never holds the request. No upload problem holds or fails a dispatch.

Also tightened: when bob agents list fails, a public bead no longer shows a linked task that has agent notes, because nothing says whether its bead is private.

Verified: sase tool run check (a44332d638937e84fb1f16caebfe301e): ruff, format, mypy and 91% coverage pass; 2610 tests pass and 14 fail, the same 14 as on the clean base 0989755 (see the follow-up note). The full e2e suite passes with a debug bob from bob-cli fbdcdc1f1: 98 cases plus the 6 gateway ones, run separately. The real-SASE case uploads a copy to a public attachment remote for a dispatch and for a claim, and leaves out a copy that holds a secret. A read-only preview of 81 real vault tasks gave 30 sections and 8 files (353 to 1,099 bytes), with no raw links and no holds.

For sase-24k.1.6: sase refuses to change a bob bead's task_type_fields after creation, so late links can only go in notes. Reuse linked_copies.plan_copies and store.with_linked_copies (its upload loop). Recovery skips only notes whose first line is sase_api.LINKED_COPIES_LEAD. A bead's file names are not remembered yet, so a late file must avoid names the bead already has.

## Dependencies

- **Depends on:** [sase-24k.1.4](sase-24k.1.4.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-24k.1.6](sase-24k.1.6.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md) | [sase-24k.1.5](sase-24k.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@5c82fc9`](https://github.com/bobs-org/sase-bob/commit/5c82fc9ad2ce5c0ea201efcc63d10568675d6887) | feat(dispatch): copy linked tasks that have no bead onto the bead | [sase-24k.1.5](sase-24k.1.5.md) | 2026-12-24 15:37:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.5][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-24k.1.6][2] | Prior phase outcome for late-links phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->

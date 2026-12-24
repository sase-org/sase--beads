# Bead: sase-24k.1.4 — The Linked Tasks section

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.4` · **Size:** medium
**Created:** 2026-12-24 10:22:05 EST · **Closed:** 2026-12-24 14:54:38 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

section: in sase-bob, replace the Related block with a Linked Tasks section, show task titles instead of note names, and preview both in sase bob mirror.

## Notes

[2026-12-24T19:54:32Z · sase-24k.1.4] PROPOSED FOLLOW-UP: the same 14 sase-bob tests already recorded in sase-24k.1.3 note #1 still fail on the clean base commit 5f81937, so sase tool run check stays red without this phase — 7 in test_reactions.py, 6 in test_macro_workflow.py, and test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null (it asserts schema 11; the schema is 12, and late-links will make it 13).

[2026-12-24T19:54:38Z · sase-24k.1.4] sase-bob beads now have a Linked Tasks section (field linked_tasks, quoted data, after Instructions, scanned by harvest). It has one row per linked task with the label's sentence, lane and bead, plain rows for whole notes, and counts of private, unreadable and over-limit tasks. The Related block is gone. A link Bob labels only with its note's name now shows the task's title; an alias still wins. The mirror digest uses the text with links as Bob displays them, so linked tasks never move it. The worker rules gain one paragraph only when the section exists, and an older sase gets the rows fenced in the description. sase bob mirror prints the section and has linked_tasks in its JSON. Docs, config text and schema are updated.

Verified: sase tool run check (a6f1437b642c72ad3d4aa17b00639050): ruff, format, mypy and 91% coverage pass; 2552 tests pass and 14 fail, the same 14 as on the clean base 5f81937 (see the follow-up note). The e2e suite passes with a debug bob built from bob-cli 88ffba244 (one commit behind master): 100 existing cases, including the 6 gateway ones, run by file group rather than one just e2e call, plus 3 new cases in tests/e2e/test_linked_tasks.py. A read-only sweep of 54 real vault tasks (16 with links, 19 rows) found no leaks, moved digests or new holds. sase bob mirror on sase_bob.md#^bob-task-link-mirroring shows the linked title and bead:bob-cli-15m.

For sase-24k.1.5: rows are built in src/bob_sase/linked_section.py; add the snapshot fact to the facts list in _task_row. A linked task without a safe title gets no row but keeps its bead link.

## Dependencies

- **Depends on:** [sase-24k.1.2](sase-24k.1.2.md) ✓ · ⧖ 2026-12-24
- **Depends on:** [sase-24k.1.3](sase-24k.1.3.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-24k.1.5](sase-24k.1.5.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.4/README.md) | [sase-24k.1.4](sase-24k.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@0989755`](https://github.com/bobs-org/sase-bob/commit/09897559308af855ff26552c4704d43669f9ed9b) | feat(dispatch): name a task's linked tasks in a section of its bead | [sase-24k.1.4](sase-24k.1.4.md) | 2026-12-24 14:55:35 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.4][1] | Confirm the phase closed | 2 |
| read-by | [agent:sase-24k.1.5][2] | Need prior phase outcome for snapshots phase | 1 |
| read-by | [agent:sase-24k.1.6][3] | Prior phase outcome for late-links phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-20v.1.3 — Prepare and upload attachments in the destination project

[Bead Pages](../README.md) / [sase-20v.1](sase-20v.1.md) / sase-20v.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.3` · **Size:** medium
**Created:** 2026-12-19 08:37:45 EST · **Closed:** 2026-12-19 11:28:45 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

## Description

host: Pin the landed core revision and expose tested SASE adapters for initial note manifests, image validation and destination-specific uploads.

## Notes

[2026-12-19T16:28:33Z · sase-20v.1.3] PROPOSED FOLLOW-UP: Pre-existing GIT_EDITOR=false git rebase --continue failures (tracked by sase-200) — all 16 failed tests in post-edit ToolRun f7892da81aa459661853026c23f674bc (triage: no_new_failures; 18707 passed, 6 skipped, 16 failed) failed with "there was a problem with the editor false"; previously verified 18/18 clean-base rebase-continue tests pass with env -u GIT_EDITOR.

[2026-12-19T16:28:45Z · sase-20v.1.3] Completed phase sase-20v.1.3: pinned sase-core-revision.txt to 2e0a4fa, added initial_attachments to BeadProjectMutationCrudMixin.create & bead_mutation_facade (with read-count guard), implemented noninteractive destination task-image import API & store isolation (task_import/_task_import_stores/discovery/fetch/config/CLI/show), updated docs/reference/work-units/bead-attachments.md, and verified targeted pytest suites + ToolRun f7892da81aa459661853026c23f674bc (21/21 pre-test stages passed; 18707 passed, 6 skipped, 16 failed in test (scoped), all 16 matching pre-existing GIT_EDITOR=false clean-base bug sase-200).

## Dependencies

- **Depends on:** [sase-20v.1.2](sase-20v.1.2.md) ✓ · ⧖ 2026-12-19
- **Blocks:** [sase-20v.1.5](sase-20v.1.5.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.3/README.md) | [sase-20v.1.3](sase-20v.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`08978cd`](https://github.com/sase-org/sase/commit/08978cd447e87a7aa5b05a59a93c70d4a4ec83aa) | feat(bead): support initial note attachments and destination task-image imports | [sase-20v.1.3](sase-20v.1.3.md) | 2026-12-19 11:30:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.3][1] | Double check acceptance criteria before final check | 6 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.3/README.md

<!-- sase:referenced-by:end -->

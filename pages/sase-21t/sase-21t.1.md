# Bead: sase-21t.1 — Repair the four deterministic Master Gate failures

[Bead Pages](../README.md) / [sase-21t](README.md) / sase-21t.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1pc--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pc.md) · **Assignee:** `sase-21t.1` · **Size:** small
**Created:** 2026-12-20 16:49:49 EST · **Closed:** 2026-12-20 17:50:35 EST
**Plan:** [202612/repair\_master\_ci\_and\_answer\_qualification\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202612/repair_master_ci_and_answer_qualification_gate.md)

## Description

gate-fixes: land one commit that clears the lint, shard 1, shard 4 (Python 3.12) and shard 7 failures of Master Gate run 50658521779 on master 76a9dce932: split tests/test_bead/test_work_sase_block.py under 1000 lines, use the canonical %macros_enabled directive in tests/test_directive_edit.py, make the pending-gate zero-I/O header test hermetic and version-independent, and defer the sase.workflows.commit.workflow_resume import so the TUI first-paint footprint is strictly under its unchanged cap.

## Notes

[2026-12-20T21:59:37Z · sase-21t.1] Verified gate-fixes on 76a9dce932. All 55 sase_block cases still collect across the split and the 24 test functions and decorators match the original syntax trees. File lengths are 573, 232 and 251 lines. Reproduced the macro terminology and startup budget failures. Adding os.lstat alone reproduced ForbiddenFileIO at state_write_guard.py:240 on 3.14.7. Supplying a warm display snapshot made the isolated test pass, and all 9 session presentation tests passed on 3.12.13 as well. Deferring workflow_resume reduced first paint from 11,907,433 to 11,890,126 bytes (2,763 sase modules), 6,250 below the unchanged strict cap. All 189 targeted tests passed on 3.14.7, including resume tracking. just toobig, just fix, and git diff --check passed. No epic symbols remain.

[2026-12-20T22:09:55Z · sase-21t.1] Updated to cbe2a4343f after master advanced. Measured 2,763 first-party modules and 11,890,165 normalized bytes, 6,211 below the same cap. All 189 targeted tests again passed on Python 3.14.7 and both TUI suites passed on 3.12.13 and 3.13.13 (20 tests each). just toobig, just fix and git diff --check passed. The initial check stopped at five external Symvision pragmas. Opening the linked sase-bob checkout at 490f3ba verified all five references and just _lint-symvision passed without source changes.

[2026-12-20T22:32:55Z · sase-21t.1] PROPOSED FOLLOW-UP: Corroborate existing sase-20b (Symvision cached external clones) — run 537345809a3b4cdd078a7e6897f33181 reported the same five missing sase-bob references in bead_binding.py and approved_launch.py. Opening sase-bob at 490f3ba exposed the imports in src/bob_sase/sase_api.py at lines 78–82 and 1875. Both just _lint-symvision and the lint stage of 27dba6d7eb65b970172ee4fcbe44416c passed with the linked checkout and unchanged pragmas.

[2026-12-20T22:38:34Z · sase-21t.1] Final gate-fixes scope on 196c672fa2. Run 27dba6d7eb65b970172ee4fcbe44416c passed all stages including the full non-visual suite on cbe2a4343f. Master advanced during that run. tools/tui_import_closure --diff cbe2a4343f attributed 7,329 bytes of new first-paint code to the clone admission changes, bringing the resume-only fix to 11,897,494 bytes (1,118 over). Deferred workflow_publication at its sole tracking call site too, updated the dispatch mock and guarded both imports. Re-measured on 196c672fa2 at 2,763 first-party modules (3,439 total), 11,884,273 bytes, 12,103 below the unchanged strict cap. All 220 targeted tests passed on Python 3.14.7 including dispatch and publication, all 20 presentation and startup tests passed separately on both 3.12.13 and 3.13.13, 55 split tests collected. just toobig, just fix and git diff --check passed.

[2026-12-20T22:50:35Z · sase-21t.1] Verified all four Master Gate repairs against master 196c672fa2. All 55 split cases collected. 220 targeted tests passed on Python 3.14.7 and the 20 TUI header/import tests passed on both 3.12.13 and 3.13.13. First paint is 11,884,273 bytes across 2,763 first-party modules, 12,103 below the unchanged cap after deferring commit resume and publication. just toobig, just fix, git diff --check and sase tool run check de681c04ccedcd816dfa4cb20010284a passed (all lint and validation stages, 125 test files). No epic symbols remain.

## Dependencies

- **Blocks:** [sase-21t.2](sase-21t.2.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21t.3](sase-21t.3.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21t.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.1/README.md) | [sase-21t.1](sase-21t.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ad4fc94`](https://github.com/sase-org/sase/commit/ad4fc94acb6461d06fe43150424a3aede3adf8c3) | fix(ci): repair Master Gate tests and defer commit work on TUI startup | [sase-21t.1](sase-21t.1.md) | 2026-12-20 17:52:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pb--code][1] | Check if the ongoing Master Gate repair includes the xprompts_enabled literal in test_directive_edit.py | 1 |
| read-by | [agent:sase-21t.1][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1pb.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21t.1/README.md

<!-- sase:referenced-by:end -->

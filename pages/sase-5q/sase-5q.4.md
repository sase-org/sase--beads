# Bead: sase-5q.4 — Phase 4: sase init creates the companion repos; split-migration command

[Bead Pages](../README.md) / [sase-5q](README.md) / sase-5q.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5q.4`
**Created:** 2026-07-11 19:10:02 EDT
**Plan:** [202607/sdd\_split\_into\_plans\_and\_research\_repos.md](https://github.com/sase-org/sase--plans/blob/main/202607/sdd_split_into_plans_and_research_repos.md)

## Notes

[2026-07-12T00:38:26Z · bryanbugyi34@gmail.com] COMMIT: 647cff410

[2026-07-30T21:45:44Z · bryanbugyi34@gmail.com] [2026-07-12T00:33:50Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented Phase 4 across sase and sase-github: suffix-aware public --plans/--research provider creation/adoption; typed dual confirmation and record-last init transaction; deterministic companion READMEs plus valid packaged placeholder PNGs and prompt sidecars; sase sdd migrate with --check/--diff, monthly/bead copying, beads.db exclusion, frontmatter rewriting, conflict detection, pushes, record write, legacy clone retirement, and rerun safety; docs and tests updated. Verification: sase-github just check passed (154 tests); main formatting/Ruff/mypy/pyscripts/pyvision/pylimit passed; 59 task-focused tests passed. Main full suite reached 16529 passed with 7 pre-existing Phase-2/environment failures plus one audit failure introduced here, which was fixed and reverified. Project validation remains blocked by intentional pre-Phase-6 companion/init drift, concurrent generated-skill drift, and two pre-existing prompt_stash_pin_fixes SDD link errors.

[2026-07-30T21:45:47Z · bryanbugyi34@gmail.com] [2026-07-12T00:36:45Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: eb68a32

## Dependencies

- **Depends on:** [sase-5q.2](sase-5q.2.md) ✓ · ⧖ 2026-07-11
- **Blocks:** [sase-5q.5](sase-5q.5.md) ✓ · ⧖ 2026-07-11
- **Blocks:** [sase-5q.6](sase-5q.6.md) ✓ · ⧖ 2026-07-11

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5q.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5q.4/README.md) | [sase-5q.4](sase-5q.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`4976cdb`](https://github.com/sase-org/sase/commit/4976cdbd8972db717e65e01448d035a1de9d5db0) | feat(sdd): add split companion initialization and migration (sase-5q.4) | [sase-5q.4](sase-5q.4.md) | 2026-07-11 20:38:55 EDT |

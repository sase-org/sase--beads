# Bead: sase-5w.1 — Phase 1 — Core domain: true-project predicate + enabled/disabled lifecycle

[Bead Pages](../README.md) / [sase-5w](README.md) / sase-5w.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-5w.1`
**Created:** 2026-07-13 09:58:15 EDT
**Plan:** [202607/projects\_repos\_workspaces\_redesign.md](https://github.com/sase-org/sase--plans/blob/main/202607/projects_repos_workspaces_redesign.md)

## Notes

[2026-07-13T14:58:39Z · bryanbugyi34@gmail.com] COMMIT: 9e53dd4e5

[2026-07-30T21:49:19Z · bryanbugyi34@gmail.com] [2026-07-13T14:52:16Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented canonical enabled/disabled lifecycle normalization and writes, Rust/Python schema v3 wires with is_project/vcs_kind and projects-only enumeration, CLI enable/disable compatibility aliases, lifecycle consumer/TUI relabel sweep, and #git/#gh creation regressions. Verification: main suite 16879 passed/7 skipped; exact Projects PNG goldens passed; Rust fmt + Clippy + full workspace tests passed; sase-github just check passed (158 tests). Main format and all lint stages passed; SASE validation remains blocked only by unrelated pre-existing generated plans README drift.

[2026-07-30T21:49:26Z · bryanbugyi34@gmail.com] [2026-07-13T14:57:15Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 5adad45

[2026-07-30T21:49:31Z · bryanbugyi34@gmail.com] [2026-07-13T14:57:46Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: ff08b5d

## Dependencies

- **Blocks:** [sase-5w.2](sase-5w.2.md) ✓ · ⧖ 2026-07-13

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-5w.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-5w.1/README.md) | [sase-5w.1](sase-5w.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@5adad45`](https://github.com/sase-org/sase-core/commit/5adad45853619465c56a2c2dfce061f266e5444f) | feat(projects): classify projects and canonicalize lifecycle (sase-5w.1) | [sase-5w.1](sase-5w.1.md) | 2026-07-13 10:57:15 EDT |
| sase | [`f47815d`](https://github.com/sase-org/sase/commit/f47815df3109bb7708303c230d63e09c33fb4239) | feat(projects): adopt enabled and disabled lifecycle states (sase-5w.1) | [sase-5w.1](sase-5w.1.md) | 2026-07-13 10:58:47 EDT |

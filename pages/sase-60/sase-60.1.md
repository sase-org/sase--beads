# Bead: sase-60.1 — Phase 1 — Config generalization: repos.linked + repos.sidecar

[Bead Pages](../README.md) / [sase-60](README.md) / sase-60.1

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-60.1`
**Created:** 2026-07-14 09:31:48 EDT
**Plan:** [202607/sdd\_cli\_retirement\_and\_sidecar\_repos.md](https://github.com/sase-org/sase--plans/blob/main/202607/sdd_cli_retirement_and_sidecar_repos.md)

## Notes

[2026-07-14T14:51:43Z · bryanbugyi34@gmail.com] COMMIT: 36237635f

[2026-07-30T21:52:21Z · bryanbugyi34@gmail.com] [2026-07-14T14:49:35Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Implemented canonical repos.linked precedence and repos.sidecar config/schema support; generalized sidecar role/slug/remote resolution, disabled suppression, inventory/open matching, origin validation, doctor/config-center drift, docs, and tests. Verification: just lint passed; just test passed (17084 passed, 7 skipped); targeted visual suite passed. just check reached SASE validation after all fmt/lint gates and stopped on a pre-existing plans-sidecar README refresh request outside this phase's this-repo-only scope.

## Dependencies

- **Blocks:** [sase-60.2](sase-60.2.md) ✓ · ⧖ 2026-07-14
- **Blocks:** [sase-60.3](sase-60.3.md) ✓ · ⧖ 2026-07-14
- **Blocks:** [sase-60.5](sase-60.5.md) ✓ · ⧖ 2026-07-14

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-60.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-60.1/README.md) | [sase-60.1](sase-60.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e7411b8`](https://github.com/sase-org/sase/commit/e7411b8a89e895931c1606f7c84fada9724623c4) | feat(config): generalize linked and sidecar repositories (sase-60.1) | [sase-60.1](sase-60.1.md) | 2026-07-14 10:51:46 EDT |

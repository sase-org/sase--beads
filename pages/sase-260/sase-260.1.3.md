# Bead: sase-260.1.3 — Make first-launch onboarding safe to retry

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.3` · **Size:** medium
**Created:** 2026-12-27 15:46:18 EST · **Closed:** 2026-12-28 08:43:51 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

setup: reuse the add engine under its locks, enforce launch-only restrictions, and verify the resulting checkout and registration.

## Notes

[2026-12-28T13:43:51Z · sase-260.1.3] Verified setup_configured_project(project, requested_tag=..., emit=...) returns the checked key or raises ProjectTagError. Two processes shared one bare Git clone without writes, retries preserved aliases, disabled state and manual work, and stale bindings, mismatched origins and missing markers failed closed. All 214 targeted tests and sase tool run check 71f9c33942994a2e3b08c0c7a2b9b1ad passed, including full pytest selection. No phase symbols remain. Launch phase sase-260.1.4 should remove its setup_configured_project Justfile exemption when adding its caller.

## Dependencies

- **Depends on:** [sase-260.1.2](sase-260.1.2.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.4](sase-260.1.4.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.3/README.md) | [sase-260.1.3](sase-260.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`e0099c3`](https://github.com/sase-org/sase/commit/e0099c3779c0a1e268e26a2afd79533e9c434ef0) | feat(project): make first-launch onboarding safe to retry | [sase-260.1.3](sase-260.1.3.md) | 2026-12-28 08:45:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.3][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-260.1.5][2] | See what earlier phases landed and noted | 1 |
| read-by | [agent:sase-260.1.6][3] | Check earlier phase notes for the API I build on | 1 |
| read-by | [agent:sase-26s.1.land][4] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->

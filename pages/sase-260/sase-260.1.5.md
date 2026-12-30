# Bead: sase-260.1.5 — Configured projects in the + menu and completions

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.5` · **Size:** medium
**Created:** 2026-12-27 15:46:19 EST · **Closed:** 2026-12-29 06:59:45 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

menu: offer configured projects in the + menu, shell and editor completion, and tell TUI users when a launch is setting one up.

## Notes

[2026-12-29T11:59:36Z · sase-260.1.5] PROPOSED FOLLOW-UP: release_cut tests leave temp directories outside tmp_path — the full check on this phase reported /var/tmp/sase-9b6bffc7/release-cut-* (2 new) from the system temp leakage guard; nothing in this phase touches release_cut (added in c07ab403f0).

[2026-12-29T11:59:45Z · sase-260.1.5] Verified: + menu, #gh: menu, editor catalog (still schema v5) and shell completion list configured projects not set up here, after registered projects and before Patches; #gh:<name> from the menu plans into the same project. Config edits and external registration refresh in a worker, with no duplicate row; keystroke paths read memory only. A tag the warm snapshot rejects is rechecked against the files before an error. One toast on local setup, none for previews or %dispatch. PNG golden updated and inspected; 123 prompt/completion goldens clean. sase tool run -k check: every lint, docs and validation stage passed, 68491 tests passed, 2 failed in test_project_tag_catalog_warm.py because its stand-in widget lacked new state; fixed that test file and reran it with the related suites (75 passed), not the whole check again. Shell completion matches by name and directory key only, since it may not load providers. No epic symbols remain.

## Dependencies

- **Depends on:** [sase-260.1.4](sase-260.1.4.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.7](sase-260.1.7.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md) | [sase-260.1.5](sase-260.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6196901`](https://github.com/sase-org/sase/commit/6196901933631f6afe125c1df64a412a1a9d5f5d) | feat(project): offer configured projects in the + menu and completions | [sase-260.1.5](sase-260.1.5.md) | 2026-12-29 07:01:20 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.4][1] | Check whether sibling phases note anything about this phase's work | 1 |
| read-by | [agent:sase-260.1.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-260.1.6][3] | Check earlier phase notes for the API I build on | 1 |
| read-by | [agent:sase-26s.1.land][4] | Landing sase-26s.1: is the red TUI import budget already recorded | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->

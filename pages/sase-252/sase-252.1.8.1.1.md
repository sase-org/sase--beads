# Bead: sase-252.1.8.1.1 — Keep failed saves attached to their reboot and decide when to proceed

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.1` · **Size:** medium
**Created:** 2026-12-28 07:58:07 EST · **Closed:** 2026-12-28 09:54:11 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

rules: complete the planned restart rules in sase-core and its bindings, then integrate the unsaved hold checkpoint and thin facade in sase.

## Notes

[2026-12-28T13:17:01Z · sase-252.1.8.1.1] PROPOSED FOLLOW-UP: Optional typing cleanup in reboot tests — supplemental mypy on the six edited Python files reports 13 errors identical with all six shadowed by clean 3a56633733 sources (2 pre-existing dict unpack errors in tests/test_core_machine_restart_facade.py:368,386 and 11 in tests/workspace_provider/test_rescue). The configured mypy gate checks src only. Prior land note on sase-252.1.7.1 declined the 11 for that reason. No matching task found.

[2026-12-28T14:54:11Z · sase-252.1.8.1.1] Verified failed snapshot retry, exact agent_pause_unsaved custody and revision checks, cancellation repair, two boots and explicit resume. The engine can call next_restart_action with fresh hold observations and pause_turn(..., accept_unsaved=hold) with the exact displayed hold. Remove the temporary next_restart_action symbol in sase-252.1.8.1.5. Passed 74 focused Rust/PyO3 tests, 474 reboot/CLI/job/fakey tests, 79 tests again on the final extension, the 1083-binding audit, just fix, and both sase tool run check gates (core 17931576a10db3250434283090b779fb, sase b489b7c6540c3da0145d6bcf776f416b with automatic full-suite selection). No phase epic symbols. The coordinated host commit advances sase-core-revision.txt after this turn. Verify the resulting SHA at epic landing.

## Dependencies

- **Blocks:** [sase-252.1.8.1.4](sase-252.1.8.1.4.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-252.1.8.1.5](sase-252.1.8.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.1/README.md) | [sase-252.1.8.1.1](sase-252.1.8.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b93cd57`](https://github.com/sase-org/sase-core/commit/b93cd578925d03faa613156431e31d8f96328513) | feat(reboot): verify unsaved holds and decide when a planned restart can proceed | [sase-252.1.8.1.1](sase-252.1.8.1.1.md) | 2026-12-28 09:55:29 EST |
| sase | [`3bf7d21`](https://github.com/sase-org/sase/commit/3bf7d2135be99fee8db8ed33f0c2ad34ce8f9462) | feat(reboot): checkpoint failed saves and expose planned restart decisions | [sase-252.1.8.1.1](sase-252.1.8.1.1.md) | 2026-12-28 11:18:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-252.1.8.1.4][2] | Dependency phase notes: what landed | 1 |
| read-by | [agent:sase-252.1.8.1.5][3] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.7][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->

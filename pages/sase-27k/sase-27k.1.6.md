# Bead: sase-27k.1.6 — File each read once, under the reader

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.6` · **Size:** small
**Created:** 2026-12-29 13:13:46 EST · **Closed:** 2026-12-30 00:33:32 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

record: switch the write path so every row lands in the reading agent's log and names its target, with home notes credited to home.

## Notes

[2026-12-30T05:10:45Z · sase-27k.1.6] PROPOSED FOLLOW-UP: sase memory init --check flags newly created managed memory files as UNTRACKED inside host-owned-completion agent turns — `sase memory init` leaves new strands untracked so agents that never run `git commit` fail `just validate` unless they manually `git add` the new file; either `sase memory init` should intent-to-add (`git add -N`) newly created managed files or `--check` should allow non-ignored new managed files during agent turns.

[2026-12-30T05:33:20Z · sase-27k.1.6] PROPOSED FOLLOW-UP: test_three_clone_epic_launch_collision_chain fails on clean HEAD — both [published-recreation-relocates] and [publication-conflict-replays] in tests/test_bead/test_epic_launch_collision_chain.py fail deterministically with AssertionError: assert p-2 == p-3 at line 199 on clean base commit 3b7726b091 (reproduced identically via git archive HEAD; no existing task bead tracks it).

[2026-12-30T05:33:32Z · sase-27k.1.6] Completed Phase record: audited memory reads now file once under the reader launch project (keeping record-before-print ordering, omitting target_* for own/home reads, setting scope_origin for flat notes and rosters, removing the temporary unregistered-target refusal, keeping Memory panel previews working without an agent env, updating docs/reference/memory/memory.md, and recording decisions:audit-rows-belong-to-the-reader via sase memory init). Verified: targeted memory/TUI suite (174 passed), just fix, just validate, just docs-check, sase bead epic-symbols sase-27k.1.6 (none), and sase tool run check (8056404c310f5cacbd4080b399a1e62a: all fmt/lint/symvision/validation/docs stages passed; 7484 passed, only failure is 2 variants of tests/test_bead/test_epic_launch_collision_chain.py::test_three_clone_epic_launch_collision_chain which reproduce identically on clean HEAD 3b7726b091 and are recorded as a PROPOSED FOLLOW-UP).

## Dependencies

- **Depends on:** [sase-27k.1.2](sase-27k.1.2.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [sase-27k.1.3](sase-27k.1.3.md) ✓ · ⧖ 2026-12-29
- **Depends on:** [sase-27k.1.5](sase-27k.1.5.md) ✓ · ⧖ 2026-12-29
- **Blocks:** [sase-27k.1.7](sase-27k.1.7.md) ✓ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.6/README.md) | [sase-27k.1.6](sase-27k.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`fc8b4aa`](https://github.com/sase-org/sase/commit/fc8b4aaf62f3fc8bab62c1615f4a75c0767641be) | feat(memory): file each audited memory read once under the reader | [sase-27k.1.6](sase-27k.1.6.md) | 2026-12-30 00:35:55 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.6][1] | Verify no concurrent bead changes before closing | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.6/README.md

<!-- sase:referenced-by:end -->

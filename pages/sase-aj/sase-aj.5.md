# Bead: sase-aj.5 — Close-with-note in one mutation and one commit

[Bead Pages](../README.md) / [sase-aj](README.md) / sase-aj.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-aj.5` · **Size:** medium
**Created:** 2026-07-28 16:21:48 EDT · **Closed:** 2026-07-28 17:06:51 EDT
**Plan:** [202607/beads\_commit\_consolidation.md](https://github.com/sase-org/sase--plans/blob/main/202607/beads_commit_consolidation.md)

## Description

closenote: add a `--note` option to `sase bead close` that appends an attributed note entry and closes the bead in one mutation and one commit, then update the runtime working-loop guidance so agents stop issuing separate note and close commands.

## Notes

[2026-07-28T21:06:51Z · sase-aj.5] Implemented atomic close-with-note across Rust core, PyO3, fast/slow CLI paths, and runtime guidance. Verified with cargo test --workspace and just test (23,237 passed, 7 skipped); just check passed formatting and all lint stages, with SASE validation stopping only on undeployed generated skill/guide state and the design's existing missing prompt-link pair.

## Dependencies

- **Depends on:** [sase-aj.1](sase-aj.1.md) ✓ · ⧖ 2026-07-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-aj.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-aj.5/README.md) | [sase-aj.5](sase-aj.5.md) | 4 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@e098a1a`](https://github.com/sase-org/sase-core/commit/e098a1aa647da33870ca0706d3670da06e33e421) | feat(beads): support atomic close notes | [sase-aj.5](sase-aj.5.md) | 2026-07-28 17:08:47 EDT |
| sase | [`c1272d1`](https://github.com/sase-org/sase/commit/c1272d19d702892d26240b50e8b518a3c142a300) | feat(beads): close with verification notes | [sase-aj.5](sase-aj.5.md) | 2026-07-28 17:09:40 EDT |
| sase--beads | [`sase--beads@8b92645`](https://github.com/sase-org/sase--beads/commit/8b92645f339831a55d6ed30c34ced475201851df) | chore(beads): refresh compatibility projection | [sase-aj.5](sase-aj.5.md) | 2026-07-28 17:11:39 EDT |
| sase--beads | [`sase--beads@b7c52a4`](https://github.com/sase-org/sase--beads/commit/b7c52a4cc2e840edbfdc19edab343e5c791d98db) | chore(beads): refresh compatibility projection | [sase-aj.5](sase-aj.5.md) | 2026-07-28 17:13:45 EDT |

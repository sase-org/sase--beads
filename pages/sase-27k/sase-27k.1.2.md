# Bead: sase-27k.1.2 — Stop the idle git rechecks in the MEMORY lane (sase-277)

[Bead Pages](../README.md) / [sase-27k.1](sase-27k.1.md) / sase-27k.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-27k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-27k.plan.md) · **Assignee:** `sase-27k.1.2` · **Size:** medium
**Created:** 2026-12-29 13:13:45 EST · **Closed:** 2026-12-29 14:32:40 EST
**Plan:** [202612/cross\_project\_memory\_reads.md](https://github.com/sase-org/sase--plans/blob/main/202612/cross_project_memory_reads.md)

## Description

quiet: recheck a note's history only when HEAD or the note file changed, so rows from a second repo do not add idle git processes; closes sase-277.

## Notes

[2026-12-29T19:32:12Z · sase-27k.1.2] PROPOSED FOLLOW-UP: symvision fails in a workspace that has not opened sase-bob — tracked by sase-20b (stale cached external clones). `sase tool run check` 609c6aa6a797 stopped there on 6 sase-bob pragmas in files this phase did not touch; it passes once `sase repo open sase-bob` has run.

[2026-12-29T19:32:22Z · sase-27k.1.2] PROPOSED FOLLOW-UP: test temp-leak guard blames other agents — `just test-scoped` passed 73493 tests but exited 1 because edit5.py, not created by this phase, appeared in the shared ~/.cache/sase/tmp during the run. The guard cannot tell a concurrent process from the suite.

[2026-12-29T19:32:40Z · sase-27k.1.2] MEMORY lane starts git only after HEAD or a note file changes; closed sase-277. tests/ace/tui/test_memory_history_idle_git.py counts real git starts for loose refs, packed refs, linked worktrees and reftable: 0 when unchanged, and a commit or edit updates the chip on the next refresh. Verified: the lint stages passed (symvision after opening sase-bob, see sase-20b); 73493 scoped tests passed, though that run exited 1 on the temp-leak guard (edit5.py, not ours); 15 targeted PNG snapshots unchanged. No single green `check` run exists: the stages after symvision were run separately.

## Dependencies

- **Blocks:** [sase-27k.1.6](sase-27k.1.6.md) ◐ · ⧖ 2026-12-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-27k.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.2/README.md) | [sase-27k.1.2](sase-27k.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`98d53ce`](https://github.com/sase-org/sase/commit/98d53ceaa69c11bb1e46bc5914ba917550424feb) | fix(tui): stop idle git rechecks in the MEMORY lane | [sase-27k.1.2](sase-27k.1.2.md) | 2026-12-29 14:35:46 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-27k.1.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-27k.1.2/README.md

<!-- sase:referenced-by:end -->

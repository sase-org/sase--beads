# Bead: sase-21s.8 — Matched fan-out on Apollo

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.8` · **Size:** medium
**Created:** 2026-12-20 16:16:51 EST · **Closed:** 2026-12-21 14:20:49 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

measure: run the matched cache-off vs cache-on research fan-out on Apollo, record it in tailnet, and keep or roll back Apollo's mirror overlay from the result.

## Notes

[2026-12-21T19:06:14Z · sase-21s.8] Pre-measure snapshot 2026-12-21T19:05:24Z on Apollo: sase already at def619b3eb (0.19.0+778.gdef619b3e, research SHA ancestor, clean master=origin/master) so the wrapper skips sase update unless origin moves. sase-core-rs 0.46.14 8281196d7. Live overlay still floor-only (git_mirror_cache true, max_bytes default 21474836480); chezmoi source adds git_mirror_cache_max_bytes 10737418240 for this phase. df 26005331968 free (~4.2 GiB above the 20 GiB floor). git 2.43.0. No live ~/.cache/sase/git-mirrors. Isolated harness at ~/.local/share/sase-21s8-measure (home-off then home-on, workers 10/11, host project sase-spotify, repeated gh:sase-org/sase-core, one-off gh:sase-org/sase-github, research --ensure). Wrapper PATH includes ~/.cargo/bin so just is found.

[2026-12-21T19:17:02Z · sase-21s.8--1] PROPOSED FOLLOW-UP: snapshot or research sparse-checkout — worktree_dominates_residual true on Apollo 2026-12-21: cache-on peak 101,273,600 bytes is 79,486,976 worktree vs 21,786,624 git+mirror; git sharing already passed so remaining savings are working-tree duplication (research:202612/cached_repo_open/cached_repo_open__final.md).

[2026-12-21T19:20:49Z · sase-21s.8--1] Matched Apollo fan-out 2026-12-21 passed at sase def619b3eba042286f23700e2fa4f50012857224 (0.19.0+778.gdef619b3e) and sase-core-rs 8281196d768b0c223cb788e009bfb3e5c7a6d5d7 (0.46.14). Overlay keep: git_mirror_cache default true, cap 10737418240 applied at chezmoi 597a9a41; floor 21474836480. Peak 101273600 cache-on vs 116137984 cache-off; warm research 0.759s/0.739s; fsck --full and historical blobs after cache delete; origins sase-core/sase-github/sase-spotify--research; no alternates; shared pack inode 319939 nlink=3. Athena floor stays 0. Record apollo/git-clone-sharing-2026-12-21.md.

[2026-12-21T19:37:21Z · sase-21s.8--2] Exact-SHA GitHub checks red on 3763e00d3fcd4df6521081c1dab22912169ccfbb (docs(apollo): record 2026-12-21 git mirror cache fan-out). Workflow checks run 50879834272 failed; job checks, step Repository checks (root README Checks list). Failing test: hosts/athena/root-cron/tests/test_boundary.py::BackupVerifierAndExerciseTests.test_verifier_requires_flock_and_executable_start_epoch_lines (AssertionError: verify.check_content() is False). Same failure already red on previous origin/main 48bc0354ffb2348b00b803941611eea5c9002d05 (run 50674968993). Docs-only SHA; no reopen of sase-21s.8. https://github.com/bbugyi200/tailnet/actions/runs/50879834272

## Dependencies

- **Depends on:** [sase-21s.5](sase-21s.5.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.6](sase-21s.6.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.7](sase-21s.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.8.md) | [sase-21s.8](sase-21s.8.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@597a9a4`](https://github.com/bbugyi200/dotfiles/commit/597a9a41491df60882ab6b20c3dd5db6a44313c1) | feat(sase): cap Apollo git mirror cache at 10 GiB | [sase-21s.8](sase-21s.8.md) | 2026-12-21 14:08:05 EST |
| chezmoi | [`chezmoi@db93ce7`](https://github.com/bbugyi200/dotfiles/commit/db93ce71031d77583bd15145a30e620f6760a5d5) | docs(sase): record Apollo git-mirror-cache keep after matched fan-out | [sase-21s.8](sase-21s.8.md) | 2026-12-21 14:22:47 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |
| read-by | [agent:sase-21s.8--1][2] | Need the phase scope, design file, DECISIONS, and notes after the Apollo fan-out | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.8.md

<!-- sase:referenced-by:end -->

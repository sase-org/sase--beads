# Bead: sase-21s.8 — Matched fan-out on Apollo

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.8

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.8` · **Size:** medium
**Created:** 2026-12-20 16:16:51 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

measure: run the matched cache-off vs cache-on research fan-out on Apollo, record it in tailnet, and keep or roll back Apollo's mirror overlay from the result.

## Notes

[2026-12-21T19:06:14Z · sase-21s.8] Pre-measure snapshot 2026-12-21T19:05:24Z on Apollo: sase already at def619b3eb (0.19.0+778.gdef619b3e, research SHA ancestor, clean master=origin/master) so the wrapper skips sase update unless origin moves. sase-core-rs 0.46.14 8281196d7. Live overlay still floor-only (git_mirror_cache true, max_bytes default 21474836480); chezmoi source adds git_mirror_cache_max_bytes 10737418240 for this phase. df 26005331968 free (~4.2 GiB above the 20 GiB floor). git 2.43.0. No live ~/.cache/sase/git-mirrors. Isolated harness at ~/.local/share/sase-21s8-measure (home-off then home-on, workers 10/11, host project sase-spotify, repeated gh:sase-org/sase-core, one-off gh:sase-org/sase-github, research --ensure). Wrapper PATH includes ~/.cargo/bin so just is found.

## Dependencies

- **Depends on:** [sase-21s.5](sase-21s.5.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.6](sase-21s.6.md) ✓ · ⧖ 2026-12-20
- **Depends on:** [sase-21s.7](sase-21s.7.md) ✓ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.8.md) | [sase-21s.8](sase-21s.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@597a9a4`](https://github.com/bbugyi200/dotfiles/commit/597a9a41491df60882ab6b20c3dd5db6a44313c1) | feat(sase): cap Apollo git mirror cache at 10 GiB | [sase-21s.8](sase-21s.8.md) | 2026-12-21 14:08:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->

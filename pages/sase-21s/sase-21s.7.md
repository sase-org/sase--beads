# Bead: sase-21s.7 — Machine floor on Apollo

[Bead Pages](../README.md) / [sase-21s](README.md) / sase-21s.7

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.7` · **Size:** small
**Created:** 2026-12-20 16:16:50 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

## Description

apollo: update Apollo to a floor-bearing SASE and set its floor in the chezmoi Apollo overlay.

## Notes

[2026-12-21T14:26:43Z · sase-21s.7] Pre-change Apollo snapshot (2026-12-21 14:22 UTC): hostname=apollo; sase 0.19.0+758.g7291e039c at 7291e039ceabc6dee902f3114c9f90b86df7a40c (editable, dirty=false, behind origin/master 5aeb092e6a by 1 ACE mixin commit); contains floor SHA 5f802599ca30496b20628dd9b22aada0cab572d5; sase-core-rs 0.46.13+12.gb002857b8 at b002857b86cafb81f75d74fb768ce1f10915d0c0 (already current, contains de84c0a6); decide_clone_admission binding present; sase core health status=ok; workspace.repo_clone_min_free_bytes=0 (default); overlay /home/bryan/.config/sase/sase_apollo.yml has id/memory/service only; df /dev/vda1 28148248576 bytes free (~26.2 GiB, 87% used); git 1:2.43.0-1ubuntu7.5 with CVE-2024-32020 patched in 1ubuntu7.1 (changelog: refuse clones of unsafe repositories); sase update -n shows sase behind 1 and sase-bob behind 1, reconcile includes uv tool install --editable; ~63 agents listed (bob-cli research swarm, load 3.95/4.42/4.26); chezmoi source on Apollo clean vs origin/master. Athena workspace.repo_clone_min_free_bytes=0. Floor-bearing SASE is already the live install channel; overlay still needs gib20=21474836480.

[2026-12-21T14:30:33Z · sase-21s.7] Isolated high-floor exercise on Apollo (temp HOME, never filled a real filesystem): user-layer workspace.repo_clone_min_free_bytes=999999999999999. CloneAdmission refused with destination, available 28053127168 bytes, required 999999999999999, and retry; reuse skip left an existing checkout untouched. CLI sase repo open -p floorprobe -w 0 gh:sase-org/sase-21s7-floor-refusal-probe exited 2, empty stdout, same refusal text, no leftover .git. CLI dirty reopen of that dest under the same floor exited 0, printed the path, preserved local dirty README. Athena and kellys_mbp still report repo_clone_min_free_bytes=0. Chezmoi overlay in this workspace now sets Apollo to 21474836480 (20 GiB). Live Apollo overlay not yet applied. sase update still pending (1 ACE mixin commit behind; floor SHA already in the live editable install).

## Dependencies

- **Depends on:** [sase-21s.3](sase-21s.3.md) ✓ · ⧖ 2026-12-20
- **Blocks:** [sase-21s.8](sase-21s.8.md) ◐ · ⧖ 2026-12-20

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.7.md) | [sase-21s.7](sase-21s.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| chezmoi | [`chezmoi@f139387`](https://github.com/bbugyi200/dotfiles/commit/f139387092250f925489619229873636c7c59030) | feat(sase): set Apollo 20 GiB on-demand clone floor | [sase-21s.7](sase-21s.7.md) | 2026-12-21 09:32:00 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->

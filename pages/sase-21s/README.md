# Bead: sase-21s — Hardlinked Git mirror cache for on-demand repo opens

[Bead Pages](../README.md) / sase-21s

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.land`
**Created:** 2026-12-20 16:16:48 EST · **Closed:** 2026-12-21 15:06:20 EST
**Plan:** [202612/git\_mirror\_cache.md](https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/git_mirror_cache.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/git_mirror_cache.md

<!-- sase:links:end -->

## Description

New on-demand opens never write below a host free-space floor. gh: and research opens materialize as standalone clones that hardlink one per-host bare mirror's packs, and the mirror can be evicted at any time. A matched Apollo measurement decides whether the cache stays on there.

## Notes

[2026-12-21T20:06:20Z · sase-21s.land] Land verification (sase-21s.land, 2026-12-21).

VERIFIED. All 8 phases are closed done. Their commits are on SASE master: 5f802599ca (floor), 8fc013270b (mirror), cec47d6a90 and bb853e8498 (evict), def619b3eb (research). sase-core b002857b is the core phase: lender.rs and retirement.rs are deleted, eviction.rs was added, admission.rs and identity.rs are kept, and the change is in v0.46.14. SASE's pin 8281196d descends from it, and its exact-SHA CI run 50683587853 was green. I read the source against the decisions.
- Floor: workspace.repo_clone_min_free_bytes defaults to 0 and is read from the host/user layers only. A floor of 0 never calls the binding, so published 0.44.2 installs stay safe.
- off_switch=new_key: workspace.git_mirror_cache is now true by default, and share_git_objects=false vetoes it.
- cache_root=xdg_cache: the cache lives at $XDG_CACHE_HOME/sase/git-mirrors/v1 with mode 0700 and a same-device fallback.
- mirror_limits=cap_ttl: the cap is 20 GiB and the idle TTL is 7 days. sase disk reap passes pressure, while opportunistic eviction after a serve applies only the cap and TTL.
- The ws_external_git_source hook is implemented by sase-github 0.2.26 (006c810).
- Research mirror use is scoped to the numbered research role only.
- Apollo overlay in chezmoi: floor 21474836480 (f1393870) and cap 10737418240 (597a9a41). The tailnet record apollo/git-clone-sharing-2026-12-21.md is indexed in its README; the measurement passed and the cache stays on.
After refreshing the stale venv with just install-venv (core 0.46.14), 251 targeted tests passed on e5749d15ae: mirror, research mirror, maintenance, clone admission, tmp-reaper and dir-op audits, store, hookspec, disk reap, linked repos, repo path/open.

MASTER GATE. It is red on the epic SHAs, but none of the remaining causes come from this epic. The epic's own failures from cec47d6a90 (the fetch-pool horizon and the dir-op audit) were fixed in bb853e8498 and def619b3eb. What remains comes from other work: the ACE symvision leftovers (sase-21y, and _row_needs_live_watch owned by active epic sase-21z) and axe batch completion/help tests (f533b0bd82). just symvision, with sase-bob opened, shows no git-mirror findings. epic-symbols is empty.

INTEGRATION. Since 5f802599ca, 24 non-epic commits landed. They overlap the epic only in shared files (Justfile, sase-core-revision.txt, the footprint catalog), and none adds a clone, disk or floor path that should use the cache. f8f0a08537 (sase-21w) fixed the readopted-monitor session-wait stall that blocked .4 and .7 (sase-21s.3 notes #9 and #11).

PHASE 1 COMPLETION. The supersede phase had left most of its bead work undone. No tailnet-3a.4.1.* agent is live, so I closed tailnet-3a.4.1 .3-.11 -R superseded with mapping notes. The tailnet-3a.4.1 epic stays open for Bryan, with a note. Per recovery_phases=close_unstarted, tailnet-3a.5.3 had already started, so it stays open with a stale-premise note; tailnet-3a.5.2 was already closed. tailnet-2 got a stays-open note, tailnet-3c a retarget note and tailnet-3e a priority note.

FOLLOW-UPS.
- Created:
  - sase-225 (bug, small): Apollo non-login SSH sase update is missing `just` on PATH (from .7 #4).
  - sase-226 (flake, large): test_proc_reap_preserves_pruned_effects_when_orphan_sweep_fails (from .5 #4; not reproduced in 3 parallel reruns).
  - sase-227 (feature, large): snapshot/sparse-checkout trial for research worktrees (from .8 #2; worktree bytes dominate, which is the plan's trigger).
- Corroborated: sase-1ry +1 (from .3 #7).
- Declined:
  - .1 #1: resolved in this landing.
  - .3 #4 and #5: fixed by sase-21t.1 (ad4fc94acb); the links-panel flake is sase-1zf.
  - .4 #3, .5 #3 and the first half of .6 #1: duplicates of sase-20b and sase-21y, already at +5 and +6, and the sase-21y symbols no longer reproduce on master.
  - Second half of .6 #1: the published 0.44.2 core floor is advisory; the release reconciler ratchets it.
  - .6 #2: resolved in cec47d6a90.
  - .6 #3: the ACE symbols belong to sase-21y and sase-21z and are no longer reported.
  - .5 #5: GHE research remotes keyed as a generic provider; speculative, since no configured remote uses GHE and correctness is unaffected.
  - .8 #4: the tailnet test_boundary CI failure was red before this epic's doc commit (since ec4a5d9b7) and belongs to the tailnet owner.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-21s.1](sase-21s.1.md) | Settle the superseded and stale beads | ✓ closed | xsmall | 2026-12-20 | 1 | 0 |
| [sase-21s.2](sase-21s.2.md) | Mirror key and eviction policy in sase-core | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21s.3](sase-21s.3.md) | Free-space floor and safe reuse in SASE | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21s.4](sase-21s.4.md) | Bare mirror cache for gh opens | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21s.5](sase-21s.5.md) | Research sidecar from the mirror | ✓ closed | medium | 2026-12-20 | 1 | 1 |
| [sase-21s.6](sase-21s.6.md) | Mirror accounting, eviction and default-on | ✓ closed | medium | 2026-12-20 | 1 | 2 |
| [sase-21s.7](sase-21s.7.md) | Machine floor on Apollo | ✓ closed | small | 2026-12-20 | 1 | 1 |
| [sase-21s.8](sase-21s.8.md) | Matched fan-out on Apollo | ✓ closed | medium | 2026-12-20 | 1 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-21s: Hardlinked Git mirror cache for on-demand repo opens [closed]"]
    n1["sase-21s.1: Settle the superseded and stale beads [closed]"]
    n2["sase-21s.2: Mirror key and eviction policy in sase-core [closed]"]
    n3["sase-21s.3: Free-space floor and safe reuse in SASE [closed]"]
    n4["sase-21s.4: Bare mirror cache for gh opens [closed]"]
    n5["sase-21s.5: Research sidecar from the mirror [closed]"]
    n6["sase-21s.6: Mirror accounting, eviction and default-on [closed]"]
    n7["sase-21s.7: Machine floor on Apollo [closed]"]
    n8["sase-21s.8: Matched fan-out on Apollo [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n0 --> n8
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n3 -.-> n7
    n4 -.-> n5
    n4 -.-> n6
    n5 -.-> n8
    n6 -.-> n8
    n7 -.-> n8
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-21s.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.1/README.md) | [sase-21s.1](sase-21s.1.md) | 0 |
| [bbugyi200.athena.sase-21s.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.2.md) | [sase-21s.2](sase-21s.2.md) | 1 |
| [bbugyi200.athena.sase-21s.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.3.md) | [sase-21s.3](sase-21s.3.md) | 1 |
| [bbugyi200.athena.sase-21s.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.4.md) | [sase-21s.4](sase-21s.4.md) | 1 |
| [bbugyi200.athena.sase-21s.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.5/README.md) | [sase-21s.5](sase-21s.5.md) | 1 |
| [bbugyi200.athena.sase-21s.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.6.md) | [sase-21s.6](sase-21s.6.md) | 2 |
| [bbugyi200.athena.sase-21s.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.7.md) | [sase-21s.7](sase-21s.7.md) | 1 |
| [bbugyi200.athena.sase-21s.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-21s.8.md) | [sase-21s.8](sase-21s.8.md) | 2 |
| [bbugyi200.athena.sase-21s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.land/README.md) | [sase-21s](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@b002857`](https://github.com/sase-org/sase-core/commit/b002857b86cafb81f75d74fb768ce1f10915d0c0) | feat(git-object-sharing): key disposable mirrors and decide LRU eviction | [sase-21s.2](sase-21s.2.md) | 2026-12-20 16:40:28 EST |
| sase | [`5f80259`](https://github.com/sase-org/sase/commit/5f802599ca30496b20628dd9b22aada0cab572d5) | fix(repo): preflight on-demand clones without a host lock | [sase-21s.3](sase-21s.3.md) | 2026-12-20 18:32:59 EST |
| chezmoi | [`chezmoi@f139387`](https://github.com/bbugyi200/dotfiles/commit/f139387092250f925489619229873636c7c59030) | feat(sase): set Apollo 20 GiB on-demand clone floor | [sase-21s.7](sase-21s.7.md) | 2026-12-21 09:32:00 EST |
| sase | [`8fc0132`](https://github.com/sase-org/sase/commit/8fc013270b91cbae1f10961285ee42284281365a) | feat(workspace): add per-host bare Git mirror cache for gh: opens | [sase-21s.4](sase-21s.4.md) | 2026-12-21 10:27:49 EST |
| sase | [`cec47d6`](https://github.com/sase-org/sase/commit/cec47d6a90f4ab4f5cca1d3ccc969571ebbb2085) | feat(git-mirror): add capped mirror cache reaping | [sase-21s.6](sase-21s.6.md) | 2026-12-21 11:44:53 EST |
| sase | [`bb853e8`](https://github.com/sase-org/sase/commit/bb853e8498dcea2647132ad93e1b8a7e0a280239) | fix(git-mirror): report reclaimed bytes per eviction and cover cleanup audits | [sase-21s.6](sase-21s.6.md) | 2026-12-21 12:05:28 EST |
| sase | [`def619b`](https://github.com/sase-org/sase/commit/def619b3eba042286f23700e2fa4f50012857224) | feat(sdd): serve research sidecars from the per-host Git mirror | [sase-21s.5](sase-21s.5.md) | 2026-12-21 13:41:41 EST |
| chezmoi | [`chezmoi@597a9a4`](https://github.com/bbugyi200/dotfiles/commit/597a9a41491df60882ab6b20c3dd5db6a44313c1) | feat(sase): cap Apollo git mirror cache at 10 GiB | [sase-21s.8](sase-21s.8.md) | 2026-12-21 14:08:05 EST |
| chezmoi | [`chezmoi@db93ce7`](https://github.com/bbugyi200/dotfiles/commit/db93ce71031d77583bd15145a30e620f6760a5d5) | docs(sase): record Apollo git-mirror-cache keep after matched fan-out | [sase-21s.8](sase-21s.8.md) | 2026-12-21 14:22:47 EST |
| sase--plans | [`sase--plans@727af3d`](https://github.com/sase-org/sase--plans/commit/727af3d00904bbd5fa03b644de4751621816d7b3) | chore(plans): mark git\_mirror\_cache plan done after sase-21s landing | [sase-21s](README.md) | 2026-12-21 15:08:31 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->

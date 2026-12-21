# Bead: sase-21s — Hardlinked Git mirror cache for on-demand repo opens

[Bead Pages](../README.md) / sase-21s

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.7e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.7e.plan.md) · **Assignee:** `sase-21s.land`
**Created:** 2026-12-20 16:16:48 EST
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
    n0["sase-21s: Hardlinked Git mirror cache for on-demand repo opens [in_progress]"]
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
| [bbugyi200.athena.sase-21s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.land/README.md) | [sase-21s](README.md) | 0 |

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

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1pg][1] | Assess whether the sase-21s epic swarm is stalled | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.1pg/README.md

<!-- sase:referenced-by:end -->

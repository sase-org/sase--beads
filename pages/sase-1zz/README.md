# Bead: sase-1zz — Fix release train, steward, and CI blockers and publish the next sase release to PyPI

[Bead Pages](../README.md) / sase-1zz

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.land`
**Created:** 2026-12-17 16:41:34 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/publish_next_sase_release.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md

<!-- sase:links:end -->

## Description

Every blocking Master Gate and Full CI / qualification failure is fixed, the five release-train and steward defects across sase and sase-core are repaired, the burned v0.19.0 draft is abandoned by the live steward, sase-core publishes a complete release covering sase's pinned revision, release PR #327 (0.19.1) passes a full release.yml rehearsal and merges, the live steward train publishes and confirms the release on PyPI, and the published artifacts are independently verified and archived.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zz.1](sase-1zz.1.md) | Abandon unrecoverable sealed candidates in sase-core's release steward policy | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.2](sase-1zz.2.md) | Fix deterministic Master Gate and recurring Full CI / qualification failures | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.3](sase-1zz.3.md) | Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zz.4](sase-1zz.4.md) | Publish sase-core, abandon burned v0.19.0, refresh PR | ◐ in_progress | medium | 2026-12-17 | 1 | 4 |
| [sase-1zz.5](sase-1zz.5.md) | Merge release PR, publish through the steward train, and verify sase on PyPI | ◐ in_progress | medium | 2026-12-17 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zz: Fix release train, steward, and CI blockers and publish the next sase release to PyPI [in_progress]"]
    n1["sase-1zz.1: Abandon unrecoverable sealed candidates in sase-core's release steward policy [closed]"]
    n2["sase-1zz.2: Fix deterministic Master Gate and recurring Full CI / qualification failures [closed]"]
    n3["sase-1zz.3: Repair release.yml, steward draft/merge-commit handling, and bump sase-core pin [closed]"]
    n4["sase-1zz.4: Publish sase-core, abandon burned v0.19.0, refresh PR [in_progress]"]
    n5["sase-1zz.5: Merge release PR, publish through the steward train, and verify sase on PyPI [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md) | [sase-1zz.1](sase-1zz.1.md) | 1 |
| [bbugyi200.athena.sase-1zz.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md) | [sase-1zz.2](sase-1zz.2.md) | 1 |
| [bbugyi200.athena.sase-1zz.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.3/README.md) | [sase-1zz.3](sase-1zz.3.md) | 1 |
| [bbugyi200.athena.sase-1zz.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md) | [sase-1zz.4](sase-1zz.4.md) | 4 |
| [bbugyi200.athena.sase-1zz.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.5/README.md) | [sase-1zz.5](sase-1zz.5.md) | 0 |
| [bbugyi200.athena.sase-1zz.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.land/README.md) | [sase-1zz](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@fbd166f`](https://github.com/sase-org/sase-core/commit/fbd166f6f026cc2d5e2ccbe6294ec00949457ec6) | fix(release-steward): abandon unrecoverable sealed candidates instead of wedging in Waiting | [sase-1zz.1](sase-1zz.1.md) | 2026-12-17 17:12:41 EST |
| sase | [`a5e4b81`](https://github.com/sase-org/sase/commit/a5e4b812ca32dfc1d65b22c5d850603850d22fd2) | fix(release): repair release workflow and steward train facts | [sase-1zz.3](sase-1zz.3.md) | 2026-12-17 18:22:57 EST |
| sase | [`d611a69`](https://github.com/sase-org/sase/commit/d611a69e163ab68b5d9cd416e215740e325870f9) | fix(ci): resolve master-gate, GC, timing, native swap, and visual CI failures | [sase-1zz.2](sase-1zz.2.md) | 2026-12-17 18:45:42 EST |
| sase | [`1b0e21d`](https://github.com/sase-org/sase/commit/1b0e21d8c842dde9b377d33490559a32451fcc69) | fix(tests): mock launch\_selection target availability in agy effort tests | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 19:36:07 EST |
| sase | [`473691b`](https://github.com/sase-org/sase/commit/473691b10aba4234f62a323d787efb8f86cfcb00) | fix(release): accept refs/tags/ prefix in sealed manifest abandonment check | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 20:02:51 EST |
| sase | [`27fb454`](https://github.com/sase-org/sase/commit/27fb4546e337836fad4257441ae5f3c32baf915f) | fix(release): skip release-run attempt check for abandoned and veto observations | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 21:14:27 EST |
| sase | [`5854e7d`](https://github.com/sase-org/sase/commit/5854e7dcd15db87c1a32792be1e80658375fcefc) | fix(release): wait for prompt artifacts before agent wait and list in exercise\_release | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 23:52:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.1][1] | Need epic scope | 1 |
| read-by | [agent:sase-1zz.2][2] | Check parent epic sase-1zz and sibling phase status | 1 |
| read-by | [agent:sase-1zz.4--3][3] | Check epic state and sibling phases | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md

<!-- sase:referenced-by:end -->

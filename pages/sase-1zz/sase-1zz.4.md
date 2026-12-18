# Bead: sase-1zz.4 — Publish sase-core, abandon burned v0.19.0, refresh PR

[Bead Pages](../README.md) / [sase-1zz](README.md) / sase-1zz.4

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1o2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1o2.md) · **Assignee:** `sase-1zz.4` · **Size:** medium
**Created:** 2026-12-17 16:41:36 EST
**Plan:** [202612/publish\_next\_sase\_release.md](https://github.com/sase-org/sase--plans/blob/main/202612/publish_next_sase_release.md)

## Description

core-release-and-rehearse: orchestration and verification only (no repo commits expected); verify Master Gate and sase-core CI are green, cut or wait for the sase-core-rs PyPI release covering sase-core-revision.txt, confirm the live steward abandons burned v0.19.0, verify install-smoke, refresh PR #327 via publish.yml, and pass a full rehearse-mode release.yml run on the release branch.

## Dependencies

- **Depends on:** [sase-1zz.2](sase-1zz.2.md) ✓ · ⧖ 2026-12-17
- **Depends on:** [sase-1zz.3](sase-1zz.3.md) ✓ · ⧖ 2026-12-17
- **Blocks:** [sase-1zz.5](sase-1zz.5.md) ◐ · ⧖ 2026-12-17

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zz.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md) | [sase-1zz.4](sase-1zz.4.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`1b0e21d`](https://github.com/sase-org/sase/commit/1b0e21d8c842dde9b377d33490559a32451fcc69) | fix(tests): mock launch\_selection target availability in agy effort tests | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 19:36:07 EST |
| sase | [`473691b`](https://github.com/sase-org/sase/commit/473691b10aba4234f62a323d787efb8f86cfcb00) | fix(release): accept refs/tags/ prefix in sealed manifest abandonment check | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 20:02:51 EST |
| sase | [`27fb454`](https://github.com/sase-org/sase/commit/27fb4546e337836fad4257441ae5f3c32baf915f) | fix(release): skip release-run attempt check for abandoned and veto observations | [sase-1zz.4](sase-1zz.4.md) | 2026-12-17 21:14:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zz.2][1] | Verify sase-1zz.4 depends on sase-1zz.2 without modification | 1 |
| read-by | [agent:sase-1zz.4--1][2] | Need phase scope, design file, and decisions for continuation | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zz.4.md

<!-- sase:referenced-by:end -->

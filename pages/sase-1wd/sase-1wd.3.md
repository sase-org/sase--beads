# Bead: sase-1wd.3 — Unified Model/Role column in the TUI capacity inspector

[Bead Pages](../README.md) / [sase-1wd](README.md) / sase-1wd.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1iy](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1iy.md) · **Assignee:** `sase-1wd.3` · **Size:** medium
**Created:** 2026-12-02 07:08:45 EST · **Closed:** 2026-12-02 10:24:27 EST
**Plan:** [202612/capacity\_row\_models.md](https://github.com/sase-org/sase--plans/blob/main/202612/capacity_row_models.md)

## Description

inspector: replace the fixed-width kind column with a data-driven column plan and a unified Model/Role cell (fixes sase-1w9), extend the detail strip, keep provider hues readable under selection, recapture goldens, and update TUI docs.

## Notes

[2026-12-02T15:24:27Z · sase-1wd.3--1] Inspected the visual report and all five updated capacity-inspector goldens; changes match the Model/Role and detail-strip rendering, and no Agents-tab capacity goldens changed. Targeted snapshot checks passed in local TZ and TZ=UTC with unstable_count=0; the post-fix targeted check also passed. sase tool run check 7fac97c272afbd525677e8b615e75a0c passed all gates, including scoped tests. epic-symbol scan reported no entries for this phase.

## Dependencies

- **Depends on:** [sase-1wd.2](sase-1wd.2.md) ✓ · ⧖ 2026-12-02

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wd.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.3.md) | [sase-1wd.3](sase-1wd.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2ce260f`](https://github.com/sase-org/sase/commit/2ce260f14da5b3d6c3f434394b54deb6359d8d45) | feat(capacity): add model role column to inspector | [sase-1wd.3](sase-1wd.3.md) | 2026-12-02 10:02:45 EST |
| sase | [`9c3ca52`](https://github.com/sase-org/sase/commit/9c3ca52d9bcc0da3b8f6e101b8a7f782ab3ead78) | feat(ace): complete capacity inspector Model/Role layout | [sase-1wd.3](sase-1wd.3.md) | 2026-12-02 10:26:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wd.3--1][1] | Confirm phase status and closure evidence after final verification | 2 |
| read-by | [agent:sase-1wd.land--1][2] | Audit every closed phase and note before landing the capacity model epic | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.3.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md

<!-- sase:referenced-by:end -->

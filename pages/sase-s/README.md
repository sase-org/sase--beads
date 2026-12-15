# Bead: sase-s — Dynamic Tag Panels on the Agents Tab

[Bead Pages](../README.md) / sase-s

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-25 18:55:37 EDT · **Closed:** 2026-04-25 20:33:07 EDT
**Plan:** [202604/dynamic\_tag\_panels.md](https://github.com/sase-org/sase--plans/blob/main/202604/dynamic_tag_panels.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/dynamic_tag_panels.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/dynamic_tag_panels.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-s.1](sase-s.1.md) | Phase 1 — Single-tag data model and %tag directive | ✓ closed | small | 2026-04-25 | 0 | 1 |
| [sase-s.2](sase-s.2.md) | Phase 2 — Remove pinned-agent concept and remove agent reordering | ✓ closed | small | 2026-04-25 | 0 | 1 |
| [sase-s.3](sase-s.3.md) | Phase 3 — Dynamic tag panels and J/K panel navigation | ✓ closed | small | 2026-04-25 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-s: Dynamic Tag Panels on the Agents Tab [closed]"]
    n1["sase-s.1: Phase 1 — Single-tag data model and %tag directive [closed]"]
    n2["sase-s.2: Phase 2 — Remove pinned-agent concept and remove agent reordering [closed]"]
    n3["sase-s.3: Phase 3 — Dynamic tag panels and J/K panel navigation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f3ee769`](https://github.com/sase-org/sase/commit/f3ee769b93eefca3fd4c229cea3f700b136db167) | feat: phase 1 single-tag data model and %tag directive (sase-s.1) | [sase-s.1](sase-s.1.md) | 2026-04-25 19:19:29 EDT |
| sase | [`d68ef67`](https://github.com/sase-org/sase/commit/d68ef67a0d3a8530a655d8e8df6d863442af4018) | feat: phase 2 remove pinned-agent concept and agent reordering (sase-s.2) | [sase-s.2](sase-s.2.md) | 2026-04-25 19:56:50 EDT |
| sase | [`5bf25bb`](https://github.com/sase-org/sase/commit/5bf25bbed600c263b01227da772e2ef4525c7591) | feat: phase 3 dynamic tag panels and J/K panel navigation (sase-s.3) | [sase-s.3](sase-s.3.md) | 2026-04-25 20:29:34 EDT |

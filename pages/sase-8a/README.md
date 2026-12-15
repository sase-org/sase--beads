# Bead: sase-8a — Intuitive Statistics tab redesign for the SASE Admin Center

[Bead Pages](../README.md) / sase-8a

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-20 13:46:09 EDT · **Closed:** 2026-07-20 16:10:57 EDT
**Plan:** [202607/statistics\_tab\_intuitive\_redesign.md](https://github.com/sase-org/sase--plans/blob/main/202607/statistics_tab_intuitive_redesign.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202607/statistics_tab_intuitive_redesign.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202607/statistics_tab_intuitive_redesign.md

<!-- sase:links:end -->

## Description

The Admin Center Statistics tab explains itself: every view, control, and metric is labeled, described, and discoverable through visible scope chips, per-view descriptions, truthful metric legends, a contextual help overlay, and actionable empty/error states — all with a polished visual language consistent with the rest of the Admin Center.

## Notes

[2026-07-20T20:13:42Z · bryanbugyi34@gmail.com] COMMIT: 66df848b

[2026-07-30T22:11:56Z · bryanbugyi34@gmail.com] [2026-07-20T20:13:25Z · bryanbugyi34@gmail.com] (restored 2026-07-30) COMMIT: 662314c48

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-8a.1](sase-8a.1.md) | Scope bar and view descriptions | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-8a.2](sase-8a.2.md) | Metric legends and actionable states | ✓ closed | medium | 2026-07-20 | 1 | 1 |
| [sase-8a.3](sase-8a.3.md) | Statistics help overlay and keymap plumbing | ✓ closed | medium | 2026-07-20 | 0 | 0 |
| [sase-8a.4](sase-8a.4.md) | Visual snapshot refresh and polish pass | ✓ closed | small | 2026-07-20 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-8a: Intuitive Statistics tab redesign for the SASE Admin Center [closed]"]
    n1["sase-8a.1: Scope bar and view descriptions [closed]"]
    n2["sase-8a.2: Metric legends and actionable states [closed]"]
    n3["sase-8a.3: Statistics help overlay and keymap plumbing [closed]"]
    n4["sase-8a.4: Visual snapshot refresh and polish pass [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-8a.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8a.1.md) | [sase-8a.1](sase-8a.1.md) | 1 |
| [bbugyi200.athena.sase-8a.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8a.2.md) | [sase-8a.2](sase-8a.2.md) | 1 |
| [bbugyi200.athena.sase-8a.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-8a.4/README.md) | [sase-8a.4](sase-8a.4.md) | 1 |
| [bbugyi200.athena.sase-8a.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-8a.land.md) | [sase-8a](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`26ebac8`](https://github.com/sase-org/sase/commit/26ebac8584d0e0778ffa271deb4fd3b36a4b022d) | feat(ace): clarify statistics scope controls (sase-8a.1) | [sase-8a.1](sase-8a.1.md) | 2026-07-20 14:17:06 EDT |
| sase | [`75e2c64`](https://github.com/sase-org/sase/commit/75e2c647dfc2bbc58dc1ae54893f6a73ad3ff054) | feat(statistics): add metric legends and recovery states (sase-8a.2) | [sase-8a.2](sase-8a.2.md) | 2026-07-20 14:48:09 EDT |
| sase | [`5b56b56`](https://github.com/sase-org/sase/commit/5b56b56e3cde0224f22101e4d345f5a5f3959289) | feat(ace): polish statistics help and visual coverage (sase-8a.4) | [sase-8a.4](sase-8a.4.md) | 2026-07-20 15:50:28 EDT |
| sase | [`c7a4ef4`](https://github.com/sase-org/sase/commit/c7a4ef42d8b624d79c8392c3a43f58af6a691106) | fix: clear empty Statistics project filters (sase-8a) | [sase-8a](README.md) | 2026-07-20 16:13:30 EDT |
| sase--plans | [`sase--plans@eddb0b4`](https://github.com/sase-org/sase--plans/commit/eddb0b48ccf6858d743146c98d13c4c93e2198a8) | docs: mark Statistics redesign plan done (sase-8a) | [sase-8a](README.md) | 2026-07-20 16:13:42 EDT |

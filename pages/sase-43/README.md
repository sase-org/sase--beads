# Bead: sase-43 — Notification Tags + TUI Tag Tabs

[Bead Pages](../README.md) / sase-43

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-05-23 20:11:15 EDT · **Closed:** 2026-05-23 21:19:57 EDT
**Plan:** [202605/notification\_tags.md](https://github.com/sase-org/sase--plans/blob/main/202605/notification_tags.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202605/notification_tags.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202605/notification_tags.md

<!-- sase:links:end -->

## Notes

[2026-05-24T01:24:26Z · bryanbugyi34@gmail.com] COMMIT: f0f8d3fb9

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-43.1](sase-43.1.md) | Phase 1: Core Schema and Round Trip | ✓ closed | small | 2026-05-23 | 0 | 2 |
| [sase-43.2](sase-43.2.md) | Phase 2: Sender API, CLI, Catalog, and \`done\` | ✓ closed | small | 2026-05-23 | 0 | 1 |
| [sase-43.3](sase-43.3.md) | Phase 3: TUI Notification Tag Tabs | ✓ closed | small | 2026-05-23 | 0 | 1 |
| [sase-43.4](sase-43.4.md) | Phase 4: End-to-End Polish and Regression Pass | ✓ closed | small | 2026-05-23 | 0 | 2 |

## Lineage

```mermaid
flowchart TD
    n0["sase-43: Notification Tags + TUI Tag Tabs [closed]"]
    n1["sase-43.1: Phase 1: Core Schema and Round Trip [closed]"]
    n2["sase-43.2: Phase 2: Sender API, CLI, Catalog, and `done` [closed]"]
    n3["sase-43.3: Phase 3: TUI Notification Tag Tabs [closed]"]
    n4["sase-43.4: Phase 4: End-to-End Polish and Regression Pass [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n4
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`3eeb913`](https://github.com/sase-org/sase/commit/3eeb913542d583b3bc77e6bc45a99dcc02f55e51) | feat: add notification tag schema support (sase-43.1) | [sase-43.1](sase-43.1.md) | 2026-05-23 20:33:50 EDT |
| sase-core | [`sase-core@3ca3d25`](https://github.com/sase-org/sase-core/commit/3ca3d25b9a90cd16263ac56e7bd828e2a5e76937) | feat: add notification tags to core wire contracts (sase-43.1) | [sase-43.1](sase-43.1.md) | 2026-05-23 20:34:34 EDT |
| sase | [`59aea97`](https://github.com/sase-org/sase/commit/59aea97573129b94f251e332d83d5a7b294d2e2b) | feat: add notification tag CLI support (sase-43.2) | [sase-43.2](sase-43.2.md) | 2026-05-23 20:47:37 EDT |
| sase | [`5604bca`](https://github.com/sase-org/sase/commit/5604bcaa86a9f0d6f14d31a590774a7b3e1ca74e) | feat: add notification modal tag tabs (sase-43.3) | [sase-43.3](sase-43.3.md) | 2026-05-23 20:59:44 EDT |
| sase | [`4222fda`](https://github.com/sase-org/sase/commit/4222fda2c7346b778836c44605ee5d3b4036a959) | fix: keep done acknowledgements completion-scoped (sase-43.4) | [sase-43.4](sase-43.4.md) | 2026-05-23 21:12:36 EDT |
| sase-core | [`sase-core@5b4a670`](https://github.com/sase-org/sase-core/commit/5b4a670267c5bea15780948f3fd91b8b3ffa32c2) | fix: include tags in gateway notification fixture (sase-43.4) | [sase-43.4](sase-43.4.md) | 2026-05-23 21:12:57 EDT |

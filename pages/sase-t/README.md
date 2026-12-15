# Bead: sase-t — Agents Tab — Cyclable Grouping/Sorting Modes

[Bead Pages](../README.md) / sase-t

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-04-26 01:12:54 EDT · **Closed:** 2026-04-26 02:43:15 EDT
**Plan:** [202604/agents\_tab\_grouping\_modes.md](https://github.com/sase-org/sase--plans/blob/main/202604/agents_tab_grouping_modes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202604/agents_tab_grouping_modes.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202604/agents_tab_grouping_modes.md

<!-- sase:links:end -->

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-t.1](sase-t.1.md) | Phase 1 — Foundation: grouping mode model & key functions | ✓ closed | small | 2026-04-26 | 0 | 1 |
| [sase-t.2](sase-t.2.md) | Phase 2 — Rendering & banner integration | ✓ closed | small | 2026-04-26 | 0 | 1 |
| [sase-t.3](sase-t.3.md) | Phase 3 — Keymap, cycle action, per-mode fold state | ✓ closed | small | 2026-04-26 | 0 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-t: Agents Tab — Cyclable Grouping/Sorting Modes [closed]"]
    n1["sase-t.1: Phase 1 — Foundation: grouping mode model & key functions [closed]"]
    n2["sase-t.2: Phase 2 — Rendering & banner integration [closed]"]
    n3["sase-t.3: Phase 3 — Keymap, cycle action, per-mode fold state [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n1 -.-> n2
    n2 -.-> n3
```

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ec7f078`](https://github.com/sase-org/sase/commit/ec7f078d2261355c0b800e5acba9f13e97107493) | feat: add GroupingMode model + date/status bucket helpers (Phase 1) (sase-t.1) | [sase-t.1](sase-t.1.md) | 2026-04-26 01:28:41 EDT |
| sase | [`f68eebb`](https://github.com/sase-org/sase/commit/f68eebbfdde1775624002fdfd0a8563657458e9d) | feat: render Agents-tab BY\_DATE / BY\_STATUS bucket banners (Phase 2) (sase-t.2) | [sase-t.2](sase-t.2.md) | 2026-04-26 01:38:35 EDT |
| sase | [`2fb1d77`](https://github.com/sase-org/sase/commit/2fb1d7701699eaea531bee2552c7d5a893bf0120) | feat: cycle Agents-tab grouping mode with \`g\` (Phase 3, sase-t.3) (sase-t.3) | [sase-t.3](sase-t.3.md) | 2026-04-26 02:00:35 EDT |

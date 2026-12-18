# Bead: sase-1zv — Switch Statistics views by name, metric, or shortcut

[Bead Pages](../README.md) / sase-1zv

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.72.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.72.plan.md) · **Assignee:** `sase-1zv.land`
**Created:** 2026-12-17 11:36:44 EST
**Plan:** [202612/statistics\_view\_picker.md](https://github.com/sase-org/sase--plans/blob/main/202612/statistics_view_picker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/statistics_view_picker.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/statistics_view_picker.md

<!-- sase:links:end -->

## Description

Replace the crowded Statistics strip with a searchable picker that keeps familiar jumps fast and always shows data for the selected scope.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1zv.1](sase-1zv.1.md) | Prevent stale results when switching Statistics views | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zv.2](sase-1zv.2.md) | Build and test the searchable Statistics picker | ✓ closed | medium | 2026-12-17 | 1 | 1 |
| [sase-1zv.3](sase-1zv.3.md) | Connect the picker, header, history, shortcuts and help | ✓ closed | medium | 2026-12-17 | 1 | 3 |
| [sase-1zv.4](sase-1zv.4.md) | Verify fast input and responsive layouts and document the controls | ✓ closed | medium | 2026-12-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1zv: Switch Statistics views by name, metric, or shortcut [in_progress]"]
    n1["sase-1zv.1: Prevent stale results when switching Statistics views [closed]"]
    n2["sase-1zv.2: Build and test the searchable Statistics picker [closed]"]
    n3["sase-1zv.3: Connect the picker, header, history, shortcuts and help [closed]"]
    n4["sase-1zv.4: Verify fast input and responsive layouts and document the controls [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n3
    n2 -.-> n3
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zv.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zv.1.md) | [sase-1zv.1](sase-1zv.1.md) | 1 |
| [bbugyi200.athena.sase-1zv.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zv.2/README.md) | [sase-1zv.2](sase-1zv.2.md) | 1 |
| [bbugyi200.athena.sase-1zv.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zv.3.md) | [sase-1zv.3](sase-1zv.3.md) | 3 |
| [bbugyi200.athena.sase-1zv.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zv.4.md) | [sase-1zv.4](sase-1zv.4.md) | 1 |
| [bbugyi200.athena.sase-1zv.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zv.land/README.md) | [sase-1zv](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f874800`](https://github.com/sase-org/sase/commit/f874800ce8413bf11a2b81fcb562c6c5378d7709) | fix(tui): prevent stale Statistics results when switching views | [sase-1zv.1](sase-1zv.1.md) | 2026-12-17 12:33:44 EST |
| sase | [`e98a9fe`](https://github.com/sase-org/sase/commit/e98a9feb1e14850500009ff12675ea3ff67b8d55) | feat(stats): add searchable statistics picker | [sase-1zv.2](sase-1zv.2.md) | 2026-12-17 14:05:54 EST |
| sase | [`6628e7a`](https://github.com/sase-org/sase/commit/6628e7a1d750d8fe857b04973b0c3d46fa44d4f0) | feat(stats): connect picker, header, history, shortcuts and help | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 14:42:37 EST |
| sase | [`1999765`](https://github.com/sase-org/sase/commit/19997650f11bf218150e9bc6fa3940b40b962c9f) | fix(statistics): use ancestors membership for focus guard | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 15:20:51 EST |
| sase | [`e684bf2`](https://github.com/sase-org/sase/commit/e684bf2608003ba30a29e9f48839126ae023ea98) | fix(stats): finish picker navigation, responsive header, and session wiring | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 20:15:49 EST |
| sase | [`bfccc24`](https://github.com/sase-org/sase/commit/bfccc249e8e85cc27993796d54a266087e9f9b9d) | feat(statistics): add picker coverage and docs | [sase-1zv.4](sase-1zv.4.md) | 2026-12-17 21:54:05 EST |

# Bead: sase-1zv — Switch Statistics views by name, metric, or shortcut

[Bead Pages](../README.md) / sase-1zv

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.72.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.72.plan.md) · **Assignee:** `sase-1zv.land`
**Created:** 2026-12-17 11:36:44 EST · **Closed:** 2026-12-18 00:49:03 EST
**Plan:** [202612/statistics\_view\_picker.md](https://github.com/sase-org/sase--plans/blob/main/202612/statistics_view_picker.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/statistics_view_picker.md][1] | derived from the plan's `bead_id:` frontmatter field |
| related | [bead:sase-202][2] | Found by the lander reviewing sase-1zv.4. Both touch the Footprint reference, with the new picker cold example reserved for the landing. |

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/statistics_view_picker.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-202/README.md

<!-- sase:links:end -->

## Description

Replace the crowded Statistics strip with a searchable picker that keeps familiar jumps fast and always shows data for the selected scope.

## Notes

[2026-12-18T03:03:04Z · sase-1zv.land] Landing audit and triage at bfccc249e8. Read the approved Statistics picker plan, all four done phases and all their notes. No prior epic notes, PROPOSED FOLLOW-UP or NO COMMIT entries, declined proposals, or independent issues to file. Verified .1 f874800ce8, .2 e98a9feb1e, .3 6628e7a1d7/19997650f1/e684bf2608, .4 bfccc249e8 against both_jump, last_session, pager, palette later and strip_labels remove. Reviewed 15 other commits from the first epic commit through master plus the three between creation and that commit. d611a69e16 refreshed 29 Statistics goldens, 28 subsequently refreshed in e684bf2608 and help retained. d8901c9dba edits the landing prompt only in default_config.yml. No missed integration or competing picker. No parent link or epic symbols. All 278 focused tests passed. Further checks found epic acceptance gaps to finish by tale before normal close. Mixed-token searches like pj code raise ValueError, hiding before debounce loses the Perf load, queued Backspace then 4 can leave p in the filter, light-theme selection and clipped legends need repair, and the Footprint guide incorrectly promises cold selects a lens. These belong to the original scope.

[2026-12-18T03:09:28Z · sase-1zv.land] Follow-up triage addendum after loading the documentation examples. No phase proposals or declines. The lander independently found pre-existing handwritten Statistics controls drift while reviewing sase-1zv.4. Both YAML examples assign Macro focus to Footprint Cut (x) and revert to m. Telemetry also rejects literal bracket key names. The same errors predate this epic at 108bd4a106. Filed small bug sase-202, ready with file:explicit:8261553c7d9e4394a33b2352 and related links. Closed sase-od fixed different Admin Center tab numbers. No duplicate or causal active epic. Keep the newly introduced cold picker instruction in the landing tale.

[2026-12-18T05:49:03Z · sase-1zv.land] Verified all four phases, reviewer choices (both_jump, last_session, pager, palette later, strip_labels remove), mixed-token searches, ordered burst input, resumed interrupted/stale loads, visible selection marker/14% surface tint across light and dark themes, responsive layout/legend fitting, corrected Footprint example, targeted visual PNG updates (local TZ and TZ=UTC --check clean across 32 Statistics snapshots), live TUI captures, and full lint + sase tool run check pass. Reviewed master at bfccc249e8 (no new commits, no parent link, no epic symbols, no child proposals or missing commits). Independent pre-existing control docs drift tracked in sase-202.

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
    n0["sase-1zv: Switch Statistics views by name, metric, or shortcut [closed]"]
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
| [bbugyi200.athena.sase-1zv.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zv.land.md) | [sase-1zv](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f874800`](https://github.com/sase-org/sase/commit/f874800ce8413bf11a2b81fcb562c6c5378d7709) | fix(tui): prevent stale Statistics results when switching views | [sase-1zv.1](sase-1zv.1.md) | 2026-12-17 12:33:44 EST |
| sase | [`e98a9fe`](https://github.com/sase-org/sase/commit/e98a9feb1e14850500009ff12675ea3ff67b8d55) | feat(stats): add searchable statistics picker | [sase-1zv.2](sase-1zv.2.md) | 2026-12-17 14:05:54 EST |
| sase | [`6628e7a`](https://github.com/sase-org/sase/commit/6628e7a1d750d8fe857b04973b0c3d46fa44d4f0) | feat(stats): connect picker, header, history, shortcuts and help | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 14:42:37 EST |
| sase | [`1999765`](https://github.com/sase-org/sase/commit/19997650f11bf218150e9bc6fa3940b40b962c9f) | fix(statistics): use ancestors membership for focus guard | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 15:20:51 EST |
| sase | [`e684bf2`](https://github.com/sase-org/sase/commit/e684bf2608003ba30a29e9f48839126ae023ea98) | fix(stats): finish picker navigation, responsive header, and session wiring | [sase-1zv.3](sase-1zv.3.md) | 2026-12-17 20:15:49 EST |
| sase | [`bfccc24`](https://github.com/sase-org/sase/commit/bfccc249e8e85cc27993796d54a266087e9f9b9d) | feat(statistics): add picker coverage and docs | [sase-1zv.4](sase-1zv.4.md) | 2026-12-17 21:54:05 EST |
| sase | [`aa98cad`](https://github.com/sase-org/sase/commit/aa98cadc0ab5e6e724a4d1a9e2a8775493bb16ad) | fix(statistics): finish view picker search, input, loading, contrast, and docs | [sase-1zv](README.md) | 2026-12-18 00:53:02 EST |
| sase--plans | [`sase--plans@5cdac6b`](https://github.com/sase-org/sase--plans/commit/5cdac6bf5eef69877d9245d6e09bf8bfb3a86805) | chore(plans): mark statistics\_view\_picker plan done | [sase-1zv](README.md) | 2026-12-18 00:54:13 EST |

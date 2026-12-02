# Bead: sase-1we — Average daily commits (commit pace) in the Projects report

[Bead Pages](../README.md) / sase-1we

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1j2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1j2.md) · **Assignee:** `sase-1we.land`
**Created:** 2026-12-02 10:00:23 EST · **Closed:** 2026-12-02 13:34:26 EST
**Plan:** [202612/stats\_project\_commit\_pace.md](https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/stats_project_commit_pace.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/stats_project_commit_pace.md

<!-- sase:links:end -->

## Description

`sase stats project` and the Admin Center Statistics → Projects tab show the average number of commits per day over the selected range, backed by a daily sparkline. The number can be checked by hand, means the same thing in the CLI, TUI, Markdown, and JSON, and stays honest for all-time ranges, young projects, and sub-day ranges.

## Notes

[2026-12-02T17:08:02Z · sase-1we.land] FOLLOW-UP TRIAGE (both PROPOSED FOLLOW-UP entries, before completion-tale proposal): sase-1we.1 note #1 accepted as new large flake task sase-1wg, now ready, for telemetry::timeout_tests::tool_run_show_releases_gil_while_waiting (reported 101.19ms vs 100ms loaded failure; isolated 0.08s unchanged-tree pass). No independent lander flake reproduction claimed. Exact-node/all-status and broader searches plus the last-week task sweep found no duplicate. Declined routing to closed sase-1p6: its fixed SQLite budget/contention nodes are a different assertion and remedy. Test history points to 6d11122e / closed sase-1ou, not a causal active epic; active-epic scope review found no causal owner. Related links record sase-1p6 and proposing phase sase-1we.1. sase-1we.2 note #1 declined as a new task: exact-node refresh warmup GC flake already belongs to ready sase-1v2; appended the phase and ToolRun 65c337cf0a2d1d1f691f3c1137c1667e there. No +1 because its triage already named that owner and no independent lander reproduction occurred. Both are unrelated to pace and neither is remaining epic work.

[2026-12-02T17:08:08Z · sase-1we.land] LANDING AUDIT at sase 69671d7b23 and core 72a147959317 (both freshly fetched origin/master tips): read epic (no prior notes), both closed phases and every note, approved plan, final demote_age decision, rust-core-required/project-labels-never-keys/check-full-is-explicit decisions, epic commits, actual Rust wire/aggregation/query/binding and Python decode/render/TUI-merge/docs code. 50 focused binding/loader/pace/render tests passed in 5.27s; inspected default/single/narrow Projects PNGs. Verified first-commit clamp, zero/unavailable behavior, shared SHA de-duplication, portfolio window, JSON/decode compatibility, current core pin, narrow /DAY replacing AGE, short-range suppression, and primary pace preservation through Code merging. Integration: reviewed all four non-epic primary commits since epic creation (2ce260f14d, 7e1664dd68, 9c3ca52d9b, ff65ce0fbc); their capacity/model changes and memory-only provider-palette lookup neither conflict with nor duplicate pace. Core has no outside post-start commit, and neither origin tip has drift. No integration edits required. epic-symbols reports none; no parent link. NOT READY TO CLOSE: (1) Rust start_of_local_day samples whole hours after a midnight gap. Real-binding isolated Git repro in Asia/Kathmandu, first commit 1986-01-01 00:20+05:45, start=0 and end=1986-01-03 00:00+05:45 returns window start 01:00 (504904500) instead of first valid 00:15 (504901800), so every subject rate is 0.5106382979 instead of 0.5026178010. (2) Python _pace_bins assumes year bins always fit: first_day=2000-01-01 with 9862 one-commit days returns 27 cells at caps 12, 16 and 24. Both are epic-caused contract gaps. A medium tale will repair them, add targeted regression coverage, run appropriate checks, then close this epic and mark its original plan done in the same coding turn; it must not wait for its own commit SHA/push/CI.

[2026-12-02T17:12:21Z · sase-1we.land] FOLLOW-UP SETTLEMENT: sase-1wg is READY and the typed related link to sase-1p6 completed successfully. The proposing phase sase-1we.1 is recorded in the task description; no separate phase-link mutation was completed (the earlier plural link wording was premature). The first combined link/update command exited 143; the standalone retry and ready update both exited 0. This does not change either follow-up disposition.

[2026-12-02T18:34:26Z · sase-1we.land] Both phases were already closed; this turn repaired the two landing-audit contract gaps and verified them. Rust: start_of_local_day now resolves the exact first valid local instant with one-second precision over one day (no whole-hour rounding). The Kathmandu repro (Asia/Kathmandu, commit 1986-01-01T00:20+05:45, start 0 end 505073700) now returns window start 504901800, 171900/86400 days, rate 0.5026178010, daily [1,0] on repo, project, and portfolio via real Git query plus binding; Monrovia 1972-01-07 (first valid 00:44:30, non-minute boundary) and Havana 2023-11-05 ambiguous-midnight (earlier instant) regressions added at helper, query, and binding levels. Python: _pace_bins keeps day/week/month/quarter/year while they fit; past the cap it groups adjacent calendar years into the smallest uniform span anchored to the first year, day-weighted over represented days (quiet days and partial edge years included, never averaged yearly averages, never truncated), labelled N-year averages. Plan fixture (27 years) bins 3-year/2-year/2-year/yearly at caps 12/16/24/32; a 41-year history exceeds every cap including Markdown 32; leap days and unequal partial years covered; peak stays raw-daily with recent-date wins. Verified: core sase tool run check pass; sase sase tool run check pass (scoped escalated to full suite on core-identity change, pass); focused pace/binding/loader/render suite 52 passed; Projects PNG targeted update clean (7 unchanged) and TZ=UTC check clean; CLI exercised (30d/all/today/JSON/markdown) with hand-checks (sase all: 19817 commits / 291.54d = 67.97/day, daily sums match; today hides pace). Integration drift since audit tips (sase 69671d7b23, core 72a147959317): sase added 2e04d8775a (provider-palette fail-open) and 9a3d662492 (llm-provider registry split), neither touches pace; core has no new commits. epic-symbols empty. Follow-ups unchanged: sase-1wg READY (100ms GIL timing flake) and sase-1v2 (warmup GC flake with ToolRun evidence), both unrelated to pace.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1we.1](sase-1we.1.md) | Rust core computes a pace block on every Output | ✓ closed | medium | 2026-12-02 | 1 | 1 |
| [sase-1we.2](sase-1we.2.md) | Render pace in the CLI, TUI, Markdown, docs, and goldens | ✓ closed | medium | 2026-12-02 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1we: Average daily commits (commit pace) in the Projects report [closed]"]
    n1["sase-1we.1: Rust core computes a pace block on every Output [closed]"]
    n2["sase-1we.2: Render pace in the CLI, TUI, Markdown, docs, and goldens [closed]"]
    n0 --> n1
    n0 --> n2
    n1 -.-> n2
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1we.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md) | [sase-1we.1](sase-1we.1.md) | 1 |
| [bbugyi200.athena.sase-1we.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.2.md) | [sase-1we.2](sase-1we.2.md) | 1 |
| [bbugyi200.athena.sase-1we.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1we.land.md) | [sase-1we](README.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@72a1479`](https://github.com/sase-org/sase-core/commit/72a1479593172d01951085990bee03c85ef92fb6) | feat(project-stats): report commit pace per output | [sase-1we.1](sase-1we.1.md) | 2026-12-02 10:50:10 EST |
| sase | [`69671d7`](https://github.com/sase-org/sase/commit/69671d7b2316bb9fa566e543bcf8232423e59251) | feat(stats): render project commit pace | [sase-1we.2](sase-1we.2.md) | 2026-12-02 11:59:15 EST |
| sase-core | [`sase-core@616c5d5`](https://github.com/sase-org/sase-core/commit/616c5d5644fcc7bfd0c3070f2f15866bb0a8dc9a) | fix(project-stats): resolve exact local-day start at DST gaps | [sase-1we](README.md) | 2026-12-02 13:37:17 EST |
| sase | [`f655e80`](https://github.com/sase-org/sase/commit/f655e80d16f55d70196e9ad518f6daae5f56268c) | feat(stats): bound pace sparkline years into N-year averages | [sase-1we](README.md) | 2026-12-02 13:38:25 EST |
| sase--plans | [`sase--plans@667e6f8`](https://github.com/sase-org/sase--plans/commit/667e6f8ceb4a8868db2a0556398761a800b24066) | docs(plans): mark sase-1we commit pace plans done | [sase-1we](README.md) | 2026-12-02 13:39:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1we.1][1] | Need parent epic decisions, notes, and design context for core_pace | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1we.1/README.md

<!-- sase:referenced-by:end -->

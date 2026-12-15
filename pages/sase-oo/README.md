# Bead: sase-oo — Fix the second round of inaccurate Statistics tab data

[Bead Pages](../README.md) / sase-oo

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.04y](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.04y.md) · **Assignee:** `sase-oo.land`
**Created:** 2026-08-17 12:01:57 EDT · **Closed:** 2026-08-17 14:18:41 EDT
**Plan:** [202608/statistics\_tab\_accuracy\_round\_two.md](https://github.com/sase-org/sase--plans/blob/main/202608/statistics_tab_accuracy_round_two.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/statistics_tab_accuracy_round_two.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/statistics_tab_accuracy_round_two.md

<!-- sase:links:end -->

## Description

Every number, label, and metric definition rendered by the Admin Center Statistics tab matches what its producer actually computes, including the All time range, the Perf subsystem latency counts, the Overview commits tile, and the silently truncated XPrompts breakdowns.

## Notes

[2026-08-17T18:18:41Z · sase-oo.land--1] LANDED. Verification: all four phases (sase-oo.1/.2/.3/.4) are closed with resolution done; every child note was read and confirmed addressed against the source and the epic's commits — 56dbeb2f6 (All time window and empty-window honesty), 05325ceb7 (stop inventing Perf latency counts and shares), 24936ffee (require agent-stats schema 6 and truncation fields), 7391a745b (render schema-6 commits, patches, and xprompt truncation) in this repo, plus 02a37e9 in the sase-core sidecar, released as v0.27.18.

All eleven findings F1-F11 are implemented and were re-read in the source: F1/F2/F10 in src/sase/stats/_perf_view_latency.py (count is None when a row declares no counter), statistics_pane_perf.py (_perf_count renders an em dash; show_share is False for group_by == subsystem) and statistics_pane_legends.py (Launch = p95 total launch time); F4/F5/F11 in src/sase/stats/ranges.py (_all_time_label reads 'through {end} · start bounded by retained data', never an epoch date), _view_builders.py (_clamp_overview_buckets trims zero edges and groups above _MAX_OVERVIEW_BUCKETS), statistics_pane_views.py (bucket span disclosed in the panel title) and statistics_pane_rendering.py (per-view _current_view_is_empty / _empty_state_message); F3/F6/F7/F8 in statistics_pane_rendering.py ('{agents} agents · {runs} runs'), statistics_pane_projects.py (unreadable-spec disclosure plus the Patches column) and statistics_pane_xprompts.py ('+N more not shown'), with the Commits legend and the Share / Child share split in statistics_pane_legends.py. Core side: AGENT_STATS_WIRE_SCHEMA_VERSION = 6, committing_agents as a distinct-name set with committing_runs alongside, ErrorKind::NotFound skipped instead of counted malformed, record_user_hidden gated on runner_candidate && is_runner_eligible_record, and models/projects/partners_truncated published per xprompt row.

Integration: git log since the epic's first commit shows no non-epic commit touched src/sase/stats/, the statistics pane modules, tools/validate_sase_core_rs, pyproject.toml or uv.lock, so nothing landed that conflicted with or duplicated this work. One integration change was required and is committed as 88a840063: the epic made tools/validate_sase_core_rs hard-require agent-stats schema 6, which first ships in sase-core-rs 0.27.18, while pyproject.toml still admitted 0.27.15 — under which the corrected Commits tile would render 'N agents · 0 runs' and the xprompt truncation disclosure would never appear. The floor is now >=0.27.18 with uv.lock refreshed; both tools/validate_sase_core_rs_version probes (--sase-core-dir and --published-minimum) pass.

Follow-ups: the only PROPOSED FOLLOW-UP entries were the same report on sase-oo.1/.2/.3 — the feature-flag lint gate was red because live flag bead sase-om had no definition for key completion_refresh_on_update. That is already resolved: the concurrent sase-oc completion epic landed the definition in src/sase/feature_flags/registry.py and 'just _lint-flags' now passes, so no task bead was filed. sase bead epic-symbols sase-oo reports no --epic-symbol entries.

Verification runs: monitor s7j4kkmyjsqw ran 'just check-full' — every lint gate, SASE validation and committed-plan validation passed and the full suite passed (32453 passed / 13 skipped in 1095.92s) — then failed only in 'just test-cost' at tools/check_test_cost_budgets. That gate is the standing master-red suite-cost budget drift tracked by in-progress task sase-j0, not epic work: all eight retained host-local recordings miss the same budgets, including 20260817T114051Z recorded before this epic's first commit, and this epic added nothing to any top-cost list. Recorded as +1 number 20 on sase-j0 with the recording attached as file:explicit:342a77a05e34eeb27e418041; no limit was raised. 'just test-visual' passed clean afterwards (700 passed, 1 skipped in 187.45s).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-oo.1](sase-oo.1.md) | Correct the Rust statistics counters and expose breakdown truncation | ✓ closed | medium | 2026-08-17 | 1 | 2 |
| [sase-oo.2](sase-oo.2.md) | Stop asserting zero samples and meaningless shares in Perf latency rows | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-oo.3](sase-oo.3.md) | Make the All time window and empty-window states honest | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-oo.4](sase-oo.4.md) | Render the corrected core counters and disclose XPrompt truncation | ✓ closed | medium | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-oo: Fix the second round of inaccurate Statistics tab data [closed]"]
    n1["sase-oo.1: Correct the Rust statistics counters and expose breakdown truncation [closed]"]
    n2["sase-oo.2: Stop asserting zero samples and meaningless shares in Perf latency rows [closed]"]
    n3["sase-oo.3: Make the All time window and empty-window states honest [closed]"]
    n4["sase-oo.4: Render the corrected core counters and disclose XPrompt truncation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-oo.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oo.1/README.md) | [sase-oo.1](sase-oo.1.md) | 2 |
| [bbugyi200.athena.sase-oo.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oo.2/README.md) | [sase-oo.2](sase-oo.2.md) | 1 |
| [bbugyi200.athena.sase-oo.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oo.3/README.md) | [sase-oo.3](sase-oo.3.md) | 1 |
| [bbugyi200.athena.sase-oo.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-oo.4/README.md) | [sase-oo.4](sase-oo.4.md) | 1 |
| [bbugyi200.athena.sase-oo.land](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-oo.land.md) | [sase-oo](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`56dbeb2`](https://github.com/sase-org/sase/commit/56dbeb2f6d9715dc6710eb4ba0e78c9dc408fd0b) | fix(stats): make All time window and empty-window states honest | [sase-oo.3](sase-oo.3.md) | 2026-08-17 12:31:12 EDT |
| sase-core | [`sase-core@02a37e9`](https://github.com/sase-org/sase-core/commit/02a37e9d283a02cbf6bcbc95bea0df959f6b72c6) | fix(agent\_stats): correct commit, spec, runner, and xprompt counters | [sase-oo.1](sase-oo.1.md) | 2026-08-17 12:35:36 EDT |
| sase | [`05325ce`](https://github.com/sase-org/sase/commit/05325ceb727d7fa233af4ec7e6ca041fd829a8a5) | fix(stats): stop inventing Perf latency counts and shares | [sase-oo.2](sase-oo.2.md) | 2026-08-17 12:46:10 EDT |
| sase | [`24936ff`](https://github.com/sase-org/sase/commit/24936ffee3fc5136ed10bc9226bd63f8d9c4a869) | fix(core): require agent-stats schema 6 and truncation fields | [sase-oo.1](sase-oo.1.md) | 2026-08-17 12:48:23 EDT |
| sase | [`7391a74`](https://github.com/sase-org/sase/commit/7391a745bc42971a1f7460a4f27721756959858a) | fix(stats): render schema-6 commits, patches, and xprompt truncation | [sase-oo.4](sase-oo.4.md) | 2026-08-17 13:18:36 EDT |
| sase | [`88a8400`](https://github.com/sase-org/sase/commit/88a84006362c7c040ebf770b1a7dc31d2dec24a6) | build(deps): require sase-core-rs 0.27.18 | [sase-oo](README.md) | 2026-08-17 14:17:31 EDT |

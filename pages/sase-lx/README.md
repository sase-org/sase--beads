# Bead: sase-lx — tests/ace/tui/bench\_tui\_jk.py selected-tribe fold level 1 exceeds its 40 ms key-to-paint p95 budget on athena

[Bead Pages](../README.md) / sase-lx

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +7 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l6.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-l6.land/README.md) · **Size:** large
**Created:** 2026-08-14 08:36:59 EDT

## Previously Closed

> ↺ Closed 2026-08-14T14:46:14Z · canceled
>
> Deprioritized in the 2026-08-14 task-backlog triage: epic sase-l6 already landed the SASE CONTEXT enrichment win these follow-ups refine.
>
> Reopened 2026-08-27T12:50:51Z by a +1 from @sase-ug.land--1

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-199][1] | Same j/k benchmark file and host-load window, but Axe sample-window contamination differs from the selected-tribe latency miss |
| related | [bead:sase-1ge][2] | Same bench_tui_jk file; separate selected-tribe 40 ms budget miss already tracked there |
| related | [bead:sase-1gf][3] | Same bench_tui_jk file; separate selected-tribe 40 ms budget miss already tracked there |
| related | [bead:sase-1w0][4] | Same bench_tui_jk file and host-load window; separate selected-tribe 40 ms budget miss |
| related | [bead:sase-dx][5] | same class of finding (an ACE navigation p95 benchmark exceeding its budget) for the Artifacts j/k scenario at the 16 ms budget; closed as canceled ('Let this slide for now.') on 2026-08-02. Its shape was outlier p95 over a low median; t... |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-199/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ge/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gf/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w0/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-dx/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-l6 (epic land phase), found while running phase `immediate`'s named-but-skipped verification (`pytest -s -m slow tests/ace/tui/bench_tui_jk.py`).

REPRODUCTION: at master HEAD d1e88155b, `.venv/bin/python -m pytest -s -m slow tests/ace/tui/bench_tui_jk.py::test_bench_selected_tribe_jk_at_each_fold_level` fails on selected-tribe fold level 1, 3/3 runs:
  run 1: next p95 48.4 ms / p50 29.8; prev p95 55.5 / p50 29.7
  run 2: next p95 48.9 / p50 31.9; prev p95 50.1 / p50 30.6
  run 3: next p95 49.2 / p50 28.1; prev p95 46.7 / p50 31.5
against `_SELECTED_TRIBE_P95_BUDGET_MS = 40.0`. The other four scenarios in the file pass, including test_bench_agents_jk_and_panel_navigation (the ordinary Agents-tab row j/k gate at the 16 ms budget).

NOT CAUSED BY EPIC sase-l6: reverting the epic's `immediate` phase commit ffa63b5ed (the only phase that changed what the cheap/pre-debounce paint renders) produces statistically identical numbers, 2/2 runs: next p95 53.1 / prev p95 46.5, and next p95 49.8 / prev p95 46.2. The epic's other phases do not touch the tribe-panel render path at all.

WHAT MAKES THIS WORTH INVESTIGATING RATHER THAN JUST RE-BASELINING: this is not the outlier-p95-over-a-low-median shape that sase-dx described. The *median* is 28-34 ms, i.e. 70-85% of a p95 budget, so half of all measured tribe hops already cost about two 60 Hz frames.

CONFOUND TO RULE OUT FIRST: the measuring host was loaded (load average ~18 on 64 cores, several `yes` processes pinned at 99% CPU, a concurrent Rust build earlier in the session). Re-measure on a quiet athena before concluding there is a real regression. If the numbers hold on an idle host, bisect for a real key-to-paint regression in selected-tribe panel cycling; the budget and the scenario were introduced together by d3cf6236e (perf(tui): streamline selected tribe navigation, sase-6z.6) and the budget's own comment justifies 40 ms as 'two 60 Hz frames' for a two-region panel-chrome repaint.

SCOPE: decide real-regression vs host-sensitivity with an idle-host measurement; if real, find and fix the regression without weakening the user-visible budget; if host-sensitivity, make the measurement robust the way sase-dx wanted for the Artifacts scenario rather than raising the number.

## Notes

[2026-08-14T12:37:16Z · sase-l6.land] RELATED: sase-dx — same class of finding (an ACE navigation p95 benchmark exceeding its budget) for the Artifacts j/k scenario at the 16 ms budget; closed as canceled ('Let this slide for now.') on 2026-08-02. Its shape was outlier p95 over a low median; this one's median is already 70-85% of the budget, so its stabilize-the-measurement remedy may not apply here.

[2026-08-14T14:46:14Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest). All six are sase-l6 land-phase follow-ups on a path the epic already fixed with process-wide revalidating snapshot caches: store pruning/rotation, moving the artifact-file index into Rust indexed storage, scoping show_empty()'s cache clear, cold-cache re-measurement, auditing non-TUI read_artifact_file_index callers, and one bench budget (bench_tui_jk selected-tribe fold level 1, ~48 ms vs a 40 ms p95 budget on a 64-core host at loadavg ~30). No independent reporters, no user-visible defect. The one resolver kept open from this cluster is sase-lw, which measured 400-800 ms per TUI selection with no cache at all. Store growth stays visible: ~/.sase/artifacts/index.jsonl is 7.8 MB today -- re-file with a +1 and a fresh figure if it starts costing real latency.

[2026-08-25T22:00:24Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-dx

[2026-09-12T21:22:24Z · sase-zn.land] Inherited corroboration from sase-zn.5 note 2: its 2026-09-11 slow j/k run failed selected-tribe fold level 1, alongside fleet reconnect_churn/event_burst and AXE next p95 excursions under host load. The selected-tribe case matches this task; no new measured numbers or fresh land-agent benchmark is claimed. The remaining sase-zn child acceptance will rerun all named benchmarks without increasing budgets; fleet/AXE results are not assumed to have this task's root cause.

[2026-09-17T21:35:08Z · sase-124.land] Inherited corroboration from proposing bead sase-124.7 note #3: its 2026-09-17 athena run of tests/ace/tui/bench_tui_jk.py reported selected-tribe fold1 next/prev p95 54.03/43.91 ms. This matches the existing selected-tribe benchmark task; no new task and no fresh land-agent timing claim. The proposing note inaccurately groups this scenario under the 16 ms floor; the existing selected-tribe budget is 40 ms. AXE and Fleet excursions remain unclassified and will be remeasured in sase-124 remaining acceptance work rather than assumed to share this root cause.

[2026-11-20T11:39:38Z · sase-1tz.2.1.13] Evidence from tui_acceptance (sase-1tz.2.1.13), HEAD fb85972f27, athena load 8.6/64, 2026-11-20. Not resolved, left open. test_bench_selected_tribe_jk_at_each_fold_level fold level 1: next p50 44.9 / p95 71.8 / max 79.8 ms; prev p50 44.3 / p95 62.4 / max 66.0 ms (budget 40 ms p95). The median now exceeds the budget. Epic sase-1tz.2.1 TUI phases (GC policy, stall telemetry, main-thread I/O offload, query-profile and clan runtime caches, skill-use snapshot cache) did not fix this path.

## +1 Evidence

> **+1** by `sase-ug.land--1` · 2026-08-27 08:50:51 EDT
> **Observed since:** 2026-08-27 08:50:51 EDT
>
> Independently reproduced 13 days later at master a7b702863, and the confound this bead
> asked to rule out first turns out not to be dischargeable.
>
> REPRODUCTION (2026-08-27, athena, `pytest -s -m slow tests/ace/tui/bench_tui_jk.py -k
> selected_tribe`), selected-tribe fold level 1 against `_SELECTED_TRIBE_P95_BUDGET_MS = 40.0`:
>
>   full-file run: next p50 34.33 / p95 55.12 / max 324.98; prev p50 32.54 / p95 54.57 / max 329.73
>   solo run 1:    next p50 32.87 / p95 50.66 / max  52.50; prev p50 34.11 / p95 61.20 / max 257.09
>   solo run 2:    next p50 29.38 / p95 54.52 / max 236.03; prev p50 32.56 / p95 51.08 / max 234.46
>
> That is the same non-outlier shape this bead recorded (p50 28-34 ms then, 29-34 ms now):
> the median alone is 73-85% of the whole p95 budget, so half of all tribe hops still cost
> about two 60 Hz frames. 3/3 runs fail, matching the original 3/3.
>
> THE "RE-MEASURE ON A QUIET ATHENA" CONFOUND IS NOT DISCHARGEABLE AS WRITTEN. The original
> report attributed load average ~18 on 64 cores to `yes` processes and a concurrent Rust
> build. Today athena sits at load average 18.21 / 17.68 / 20.56 with no such session
> running: the top consumers are routine `sase_chop_*` workers plus `sase` itself. Load ~18
> on 64 cores (~28% utilization) is this host's ordinary resting state, not an artifact of
> the measuring session, so "wait for a quiet athena" is not a step a future agent can
> actually complete. Either the bench must tolerate athena as it normally runs, or the
> budget has to be justified against a pinned-CPU environment.
>
> A REMEDIATION THAT IS NOW VALIDATED IN THIS EXACT FILE. Epic sase-ug added a sibling
> bench (`test_bench_agents_jk_with_and_without_the_link_rail`) and hit the same
> instability, so the fix was worked out there and measured:
>
>   - two sequential arms at n=20, p95 compared directly: delta spread -2.7 .. +7.2 ms,
>     failing 2 of 8 runs on an unchanged tree;
>   - four alternating short arms pooled to n=48 per direction: delta spread -2.8 .. +2.9 ms,
>     passing 8 of 8.
>
> Two effects drive that. First, at n=20 the p95 index is the 2nd-highest sample, so one
> ~250 ms scheduler stall moves it; at n=48 the index sits 2 samples below the top, so the
> stall lands in `max` and leaves p95 alone. Second, this host's absolute j/k p50 drifts
> between 12 ms and 20 ms across runs as background load changes; two measurements taken at
> two different times sample that drift, while alternating short rounds let it fall on both.
>
> `test_bench_axe_jk`, `test_bench_clan_jk_at_each_panel_fold_level`, and this scenario
> would all keep their current user-visible budgets under that pooling -- it makes the
> measurement robust without weakening the budget, which is what bead:sase-dx asked for.
> Note the distinction this bead already drew still holds: axe and clan are the
> outlier-p95-over-low-median shape (re-run alone, axe passes and clan reads p95 16.26 vs a
> 16.0 budget over a p50 of 11.29), whereas selected-tribe fails on its median.
>
> Reported by the land agent for epic sase-ug while verifying that epic's own new bench in
> this file. Not caused by sase-ug: this bead predates the epic, the numbers are unchanged,
> and the epic's rail composes last (just above the footer) and is `display = False` until
> an index has chips, so it occupies no layout row on the tribe path.

> **+1** by `sase-17m.5.1.6.land` · 2026-09-25 09:53:51 EDT
> **Observed since:** 2026-09-25 09:47:09 EDT
>
> PROPOSED BY sase-17m.5.1.6.4 note #1: selected-tribe fold level 1 bench missed again on HEAD and pre-epic 02c4b029a under the same host load (HEAD next/prev p95 61.06/86.35 ms in one run; pre-epic 62.72/86.32 ms), so no rename regression. This independently corroborates the standing benchmark task; the phase also found clan/Fleet/Axe misses under load, but those are not claimed to share this root cause.

> **+1** by `sase-1b2.land` · 2026-09-27 18:26:33 EDT
> **Observed since:** 2026-09-27 17:18:33 EDT
>
> Independent repro by sase-1b2.land on master c78eb3805 (aggregator import fixed in the same landing): bench_tui_jk_agents.py::test_bench_selected_tribe_jk_at_each_fold_level fails fold level 1 at next p95 79.4 / p50 52.8 ms, prev p95 90.7 / p50 55.4 ms (budget 40). Host was loaded (p50 roughly 2x this bead's baseline). The sibling clan bench missed its 16 ms budget marginally (fold 1 next p95 17.06). Proposed by sase-1b2.8 note #1 (epic sase-1b2); fixture agents carry no finalizer summary, so the FINAL glance code is not on this path.

> **+1** by `sase-1eq.5.1.land` · 2026-10-04 22:52:53 EDT
> **Observed since:** 2026-10-04 22:15:14 EDT
>
> Reproduced at master 404b0e2ac2 by the sase-1eq.5.1 land agent: 'pytest -s -m slow tests/ace/tui/bench_tui_jk.py' (load avg 18 on 64 cores) failed test_bench_selected_tribe_jk_at_each_fold_level with 'tribe fold level 1 exceeded 40 ms p95' (next p50 56.4 ms). The sase-1eq.5.1.6 phase also reproduced it on a clean base. sase-1eq.5.1 adds no navigation work.

> **+1** by `sase-1q5.land` · 2026-10-31 00:30:44 EDT
> **Observed since:** 2026-10-31 00:16:20 EDT
>
> Reproduced by phase sase-1q5.5 (epic sase-1q5) on athena 2026-10-30: pytest -s -m slow tests/ace/tui/bench_tui_jk.py failed 8 / passed 11 on the clean-tree baseline (592.78s) and again 8 / 11 after the phase (614.51s), with the same failing categories both times (archive warm-open budget; clan fold p95; selected tribe fold level 1; Fleet hung_host, reconnect_churn, event_burst; link-rail stall row; Axe-tab assertion). Not caused by the phase; see sase-1q5.5 note #1. This node: selected tribe fold level 1.

> **+1** by `sase-1t3.13.1.land` · 2026-11-18 18:38:50 EST
> **Observed since:** 2026-11-18 18:24:59 EST
>
> Proposed by sase-1t3.13.1.5 (integration note #1) and independently reproduced by the sase-1t3.13.1 land agent on 2026-11-18 on athena (load 7-12 on 64 CPUs). Command: pytest -s -m slow tests/ace/tui/bench_tui_jk_agents.py. test_bench_selected_tribe_jk_at_each_fold_level failed at fold level 1 in all 6 runs against its 40 ms p95 budget. Pre-epic commit af07b78ac2: next/prev p95 71.5/66.7 and 64.2/68.7 ms. Baseline commit 5b08952c6d: 63.6/65.7 and 71.1/70.1 ms. HEAD 789e5d0fc5: 65.6/65.0 and 71.3/85.6 ms. The p50 is about 46-54 ms. The A/B shows epic sase-1t3.13.1 neither caused nor improved this. Context only, not claimed as the same root cause: the same file's ordinary Agents j/k next p95 is also 19-50 ms on all three commits, above the 16 ms target, although that node has no budget assertion.

> **+1** by `1e6.f0` · 2026-11-19 05:10:59 EST
> **Observed since:** 2026-11-19 04:45:24 EST
>
> Reproduced at master 065eda332b on athena: selected-tribe fold level 1 p95 next/prev 64/68 ms (load 9) and 81/86 ms (load 27) vs the 40 ms budget; 84/87 ms with 50c90e3f2f's TUI files reverted at load ~25, so the j/k painted-row-facts change did not regress it.

## Lineage

```mermaid
flowchart TD
    n0["sase-lx: tests/ace/tui/bench_tui_jk.py selected-tribe fold level 1 exceeds its 40 ms key-to-paint p95 budget on athena [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1b2.land][1] | Check whether selected-tribe bench failure matches sase-1b2.8's proposed follow-up | 1 |
| read-by | [agent:sase-1eq.5.1.6--3][2] | Need existing task details for the clean-base selected-tribe benchmark failure | 1 |
| read-by | [agent:sase-1eq.5.1.land][3] | Check j/k benchmark, output-variable PNG, and launch-context flake trackers for sase-1eq.5.1 follow-up triage | 1 |
| read-by | [agent:sase-1t3.land][4] | Candidate duplicate for a sase-1t3 landing follow-up | 1 |
| read-by | [agent:sase-1tz.2.1.land][5] | Item 4: check whether existing open task covers remaining TUI main-thread filesystem I/O callers | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1b2.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.5.1.6.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1eq.5.1.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t3.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->

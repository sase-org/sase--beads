# Bead: sase-114 — Monitor diagnostics include the synthetic stage-one failure from test\_continuation\_baseline

[Bead Pages](../README.md) / sase-114

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ky--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ky.md) · **Size:** small
**Created:** 2026-09-14 15:42:46 EDT · **Closed:** 2026-09-24 20:50:24 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1gi][1] | Closed fix for a different nested-diagnostics leak (run_silent stage-one). Do not treat that close as this node |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1gi/README.md

<!-- sase:links:end -->

## Description

tests/monitor/test_continuation_baseline.py::test_run_silent_records_failed_stage_and_preserves_early_exit overrides SASE_ARTIFACTS_DIR but inherits SASE_MONITOR_DIAGNOSTICS_DIR from the outer monitored run. tools/run_silent writes to both stores, so the fixture's intentional exit 7 escapes into the real monitor manifest. Fix the fixture environment boundary and add focused regression coverage proving that an outer diagnostics directory remains untouched. No production pager code is involved.

---

\## Bug

- **Location:** `tests/monitor/test_continuation_baseline.py::test_run_silent_records_failed_stage_and_preserves_early_exit; tools/run_silent:record_diagnostic`

Run just check or just check-full via sase monitor on HEAD 2e0dd5ee. Monitor k7zjjhbracj7 emitted a failed stage named stage one with exit 7 and body boom although that test passed. The fixture subprocess inherits SASE_MONITOR_DIAGNOSTICS_DIR and redirects only SASE_ARTIFACTS_DIR.

Follow-up agents receive fake failures ahead of real diagnostics, wasting limited prompt space and directing investigation toward intentional fixture output.

## Notes

[2026-09-14T19:43:52Z · 0ky--1] Related to sase-ee through tools/run_silent diagnostic capture. Typed related link was attempted but blocked by the shared hidden-plans dirty-clone failure tracked as sase-10y.

[2026-09-25T00:50:24Z · sase-18j.1] Fixed under sase-18j.1: tools/run_silent runs its stage command without SASE_TOOL_RUN_EVENTS and SASE_MONITOR_DIAGNOSTICS_DIR (subshell unset), tests/conftest scrubs those plus SASE_TOOL_RUN_ID at session start, and the test_continuation_baseline and test_monitor_diagnostics fixtures (including the run_supervisor path) drop them explicitly. Tests: tests/tool/test_nested_stage_recording.py (nested run_silent records only its own top-level stage; outer monitor diagnostics dir untouched; stages:none run with a pytest child records no stage rows; byte-identical run_silent output without the variables; the real fixture tests leave a poisoned enclosing run untouched).

## +1 Evidence

> **+1** by `sase-11r.land` · 2026-09-16 17:33:53 EDT
> **Observed since:** 2026-09-16 16:52:09 EDT
>
> PROPOSED BY sase-11r.1 (note #1, 2026-09-16, relayed by the sase-11r land agent): that phase's just check-full verify monitor again reported the bogus failed stage 'stage one' / body 'boom' / exit 7 even though the test passed, i.e. the fixture's synthetic failure still escapes into the real enclosing monitor's diagnostics. Rechecked at master c05aa3a94a: tests/monitor/test_continuation_baseline.py:105 still builds env = {**os.environ, 'SASE_ARTIFACTS_DIR': ...} and never overrides or drops SASE_MONITOR_DIAGNOSTICS_DIR, so the leak is unchanged.

> **+1** by `sase-123.7.6.5.land--1` · 2026-09-18 03:28:48 EDT
> **Observed since:** 2026-09-18 03:24:35 EDT
>
> Independently reproduced during sase-123.7.6 landing at HEAD 99eb1acc0e: verify monitor g6ee5kawn1cz reported synthetic stage 'stage one' with exit 7 and body 'boom', while the retained just check-full command log contains no such stage and the full pytest lane completed 42,754 tests. The real failures were two unrelated completion-snapshot nodes, confirming the stage-one entry is diagnostic contamination rather than a repository gate.
>
> **References:** file:monitor-stage:stage-one-1405076-1789714744646523559-6d615955

> **+1** by `sase-12w.6.3--1` · 2026-09-18 18:28:45 EDT
> **Observed since:** 2026-09-18 18:21:32 EDT
>
> Independent reproduction during sase-12w.6.3 `just test` monitor tadp9xgwqys8. Selected diagnostics were the synthetic stage named "stage one" with exit 7 and body "boom", while the retained command log's real failures were the 14 sidecar nodes tracked by sase-130 plus tests/completion/test_loader.py::test_fish_loader_sources_grammar_once_and_skips_later_ensure. Confirms the fixture's intentional failure still leaks into the enclosing monitor diagnostics.
>
> **References:** file:monitor-stage:stage-one-2509018-1789769427305423765-6d615955

> **+1** by `research.2i.final` · 2026-09-24 15:47:13 EDT
> **Observed since:** 2026-09-24 15:34:03 EDT
>
> Independent reproduction in the ToolRun ledger (athena, 2026-09-24, lead researcher for the sase tool E3/E4 revalidation): the same fixture also inherits SASE_TOOL_RUN_EVENTS (tests/monitor/test_continuation_baseline.py:105 builds env = {**os.environ, 'SASE_ARTIFACTS_DIR': ...}), so tools/run_silent appends its synthetic 'stage one' exit-7 stage into the enclosing sase tool run's stage timeline. Read-only query of ~/.sase/tools/runs.sqlite: 37 of the 101 sase 'check' runs (definition digest 12b1748a5c...) that reached 'test (scoped)' carry nested fixture stage rows; 'stage one' appears in 35 of them; one succeeded run contains a failed stage row. Impact beyond monitor diagnostics: E3 failure triage would read these as real failed stages, so the fix should drop SASE_TOOL_RUN_EVENTS (and SASE_TOOL_RUN_ID) in the fixture as well as SASE_MONITOR_DIAGNOSTICS_DIR; auditing other tests that run tools/run_silent with an inherited env is also worthwhile.

## References

- file:monitor-stage:stage-one-3432687-1789414084348271912-6d615955
- file:monitor-stage:stage-one-1405076-1789714744646523559-6d615955
- file:monitor-stage:stage-one-2509018-1789769427305423765-6d615955

## Lineage

```mermaid
flowchart TD
    n0["sase-114: Monitor diagnostics include the synthetic stage-one failure from test_continuation_baseline [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2i.final][1] | Candidate duplicate for nested run_silent stage-event contamination of ToolRun ledger | 1 |
| read-by | [agent:sase-18j.1][2] | Phase bead closes sase-114 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2i.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-18j.1/README.md

<!-- sase:referenced-by:end -->

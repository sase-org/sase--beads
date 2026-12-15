# Bead: sase-xh — test\_todo\_background\_yields\_to\_selection\_search\_yank\_and\_cursor intermittently retains the TODO background

[Bead Pages](../README.md) / sase-xh

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-x7.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-x7.3.1.land.md) · **Size:** large
**Created:** 2026-09-06 14:40:50 EDT · **Closed:** 2026-11-17 11:02:56 EST

## Previously Closed

> ↺ Closed 2026-09-18T18:52:08Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-10-12T18:49:53Z by a +1 from @sase-1jx.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-x7.3.1.5][1] | Proposed by fleet-deploy note 4, with full-suite failure and isolated passing reruns |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-x7/sase-x7.3.1.5.md

<!-- sase:links:end -->

## Description

Proposed by sase-x7.3.1.5 note #4. The full test-cost lane failed once on clean 58f16fe68 after 38810 passes; final cursor overlay assertion saw TODO gold #ffd700 rather than cursor #e0e0e0. That phase immediately passed the isolated rerun plus 20 additional isolated reruns; the later clean ece5db3cc full suite passed. Land agent independently read both durable full-run records and source: the test clears yank/search then assigns cursor_location=(0,0) and synchronously checks render_line without another pause. Cache invalidation/cursor settling is only a hypothesis: establish the actual cause before fixing and add coverage that distinguishes a runtime rendering bug from test timing. Last test-source change da207ba76 is July 23; producer epic does not change this widget. No matching task or established causal global-state leak found; large size because root cause and full-lane reproduction remain unproven. Do not grow the flake baseline merely to make producer landing green.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_todo_highlight.py::test_todo_background_yields_to_selection_search_yank_and_cursor`
- **Repro:** `just check-full`

One full parallel failure recorded in 20260906T152844Z-58f16fe6878c-1416787-full-run.json (clean tree, recorded 2026-09-06T15:47:02Z). Phase reported 21/21 isolated reruns passing unchanged. 20260906T175732Z-ece5db3cc874-2670581-full-run.json has exit_status=0 and no failures. Failure rate not characterized; no serial reproduction.

## Notes

[2026-11-03T16:23:29Z · sase-1r2.3] TAKEN OVER by sase-1r2.3: no live owner found; Full CI run 414796 reproduced the TODO/cursor style failure on 2026-11-02. I will diagnose the render timing and fix or leave a proposed follow-up with evidence.

[2026-11-17T16:02:56Z · 1dg] Backlog triage: fixed by 26b50ca525 (2026-11-03) "fix(flakes): de-flake blocking Master Gate and Full CI test lanes" (sase-1r2.3) — cursor_blink disabled so the final cursor check no longer races the caret blink. Last +1 predates the fix.

## +1 Evidence

> **+1** by `sase-1jx.land` · 2026-10-12 14:49:53 EDT
> **Observed since:** 2026-10-12 14:21:29 EDT
>
> Proposed by sase-1jx.11 note #1 (2026-10-12): the todo-highlight test failed under the parallel just check lane on the tui-entry tree and passed a clean-base targeted rerun, i.e. the intermittent TODO-background failure still recurs after the stale-sweep close.

> **+1** by `sase-1nn.8.4.land` · 2026-10-24 08:53:02 EDT
> **Observed since:** 2026-10-24 08:37:52 EDT
>
> Independent release-CI recurrence found by sase-1nn.8.4.land: Full CI 40077730487 Python 3.14 job 120827467485 at dc2cc11324 failed only test_todo_background_yields_to_selection_search_yank_and_cursor at line 508 (#ffd700 instead of #e0e0e0), 57117 passed. Full CI 40085700689 on the unchanged SHA passes this node (its only failure is archive pulse Enter). Same overlay/cursor symptom as this task. One failure in these two runs; no new serial reproduction. Logs retained in attached audit.
>
> **References:** file:explicit:c12008cebe29a875c6afb8fe

## References

- file:explicit:c12008cebe29a875c6afb8fe

## Lineage

```mermaid
flowchart TD
    n0["sase-xh: test_todo_background_yields_to_selection_search_yank_and_cursor intermittently retains the TODO background [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ka.4][1] | Determine whether an existing task bead tracks the known symvision violation before documenting the failed check | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ka.4/README.md

<!-- sase:referenced-by:end -->

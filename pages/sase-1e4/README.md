# Bead: sase-1e4 — test\_shift\_tab\_round\_trip\_preserves\_trigger fails under the parallel check lane, passes in isolation

[Bead Pages](../README.md) / sase-1e4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1dr.land` · **Size:** large
**Created:** 2026-10-01 15:24:35 EDT · **Closed:** 2026-11-27 10:10:01 EST

## Description

\## Flake report

- **Test:** `tests/ace/tui/actions/test_prompt_snippet_location_flow.py::test_shift_tab_round_trip_preserves_trigger`
- **Repro:** `sase tool run check`

One observation. On 2026-10-01, phase sase-1dr.12 (note #13, agent sase-1dr.12--2) ran a rebased-tree `sase tool run check`
(ToolRun 5365ee94e85f547588de3684a4d779d1). This node failed in the parallel scoped lane and passed on an isolated
rerun of the same unchanged tree. That diff (memory-history launch: unflag, docs, goldens) does not touch the prompt
snippet-location flow or the ACE prompt bar's shift+tab handling. The fail rate is unknown; serial reruns pass.

## Notes

[2026-10-09T14:50:58Z · sase-1io.7.5] ship triage (sase-1io.7.5): tip Master Gate run 37944119413 job test (1) failed test_shift_tab_round_trip_preserves_trigger with the known signature (options still 'Finding destinations…' after loaded=True, highlighted_id correct). Isolation run passes (6.05s); full file passes under -n4. Unrelated tip diff (autonomy/bench/goldens). Treating as this bead's flake; rerunning failed MG job, no code change.

[2026-11-27T15:10:01Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: The recorded signature ('Finding destinations…' still shown after loaded=True, highlighted_id correct; MG run 2026-10-09) is exactly the bug fixed by e74b09e100 (2026-10-11, sase-1jz.1): SaveLocationPickerModal._finish_mount now rebuilds so choices delivered before mount no longer leave the loading row 'forever'. No failure records of the node since; +1 (10-08) predates the fix.

## +1 Evidence

> **+1** by `sase-1h7.land` · 2026-10-08 01:18:45 EDT
> **Observed since:** 2026-10-07 22:10:59 EDT
>
> Relayed from sase-1h7.9 note #3 (2026-10-07): the snippet shift_tab test failed in a loaded test-scoped run and passed on re-run, with the surfaces phase diff not touching snippet/completion paths.

## Lineage

```mermaid
flowchart TD
    n0["sase-1e4: test_shift_tab_round_trip_preserves_trigger fails under the parallel check lane, passes in isolation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ev.12][1] | Check if this known flake tracks the visual convergence stall | 1 |
| read-by | [agent:sase-1fs.2][2] | Need whether this tracks the shift_tab flake seen in test-scoped | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ev.12/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1fs.2/README.md

<!-- sase:referenced-by:end -->

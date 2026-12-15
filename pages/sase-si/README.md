# Bead: sase-si — Flaky test\_title\_footer\_and\_chooser\_show\_effective\_and\_configured\_limits under the full parallel lane

[Bead Pages](../README.md) / sase-si

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0by--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0by.md) · **Size:** large
**Created:** 2026-08-23 15:52:02 EDT · **Closed:** 2026-11-17 11:02:59 EST

## Previously Closed

> ↺ Closed 2026-09-18T16:14:03Z · canceled
>
> Stale task bead swept from triage.
>
> Reopened 2026-09-26T02:05:21Z by a +1 from @sase-17m.land

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n5][1] | Both are Models-panel full-parallel/pass-isolation flakes; this task covers a different runner-limit node and assertion. |
| related | [bead:sase-oh][2] | Both are Models-panel full-parallel/pass-isolation flakes; sase-oh covers alias edit commit-offer modal timing, while this task covers runner-limit footer/chooser state. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n5/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oh/README.md

<!-- sase:links:end -->

## Description

tests/test_models_panel_runner_limit.py::test_title_footer_and_chooser_show_effective_and_configured_limits now exceeds the committed flake baseline. It has multiple host-local full-run failure records but passes in a focused rerun on this tree. This task is node-specific; older Models-panel flake tasks are related but cover different tests and assertions.

---

\## Flake report

- **Test:** `tests/test_models_panel_runner_limit.py::test_title_footer_and_chooser_show_effective_and_configured_limits`
- **Repro:** `just check-full / just selection-health --fail-on-new-flake`

Selection-health gate in monitor q94ckm0f0ap0 (2026-08-23T19:27:53Z-19:47:04Z) named this node as one of three reproducible flakes above tests/reproducible_flake_baseline.txt. Host-local records include 20260815T181758Z-58b9b447fed9-3033273-full-run.json (3 failures), 20260816T004419Z-7d7581a21cc7-1686445-full-run.json (6 failures), several 20260819 full-run records on edf64fa1/a64acb267 noisy dirty trees, and 20260823T192606Z-9615cd639431-3640426-full-run.json (mode cost, one failure). Focused rerun on the current tree passed: .venv/bin/python -m pytest tests/test_models_panel_runner_limit.py::test_title_footer_and_chooser_show_effective_and_configured_limits -q -> 1 passed in 2.86s. This is not caused by the proc shell row polish diff, which touches Agents/proc-shell rendering, not ModelsPanel runner-limit behavior. Serial/focused reproduction is currently negative; failure appears under full-suite or cost-lane conditions.

## Notes

[2026-11-17T16:02:59Z · 1dg] Backlog triage: fixed by 539afb211e (2026-11-07) — product fix _recapture_setting_rows in models_panel_display_options.py repaints the runner row when its snapshot lands after the provider rows, plus a regression test.

## +1 Evidence

> **+1** by `sase-xy.4.land--1` · 2026-09-07 14:55:27 EDT
> **Observed since:** 2026-09-07 14:31:36 EDT
>
> Independent reproduction while landing sase-xy.4 on clean a9f95ca5e: just check escalated to the 14-worker full suite and test_title_footer_and_chooser_show_effective_and_configured_limits failed, alongside one unrelated Config Center node; 39,277 tests passed. Immediate serial rerun of the exact two failures on the unchanged clean tree passed both, with this Models node passing in 0.38s. This exactly matches the existing full-parallel/pass-isolation signature and is unrelated to pager-link or source-syntax changes.
>
> **References:** file:explicit:0cd3084f3868b05486077403

> **+1** by `sase-zl.13.land` · 2026-09-13 05:51:27 EDT
> **Observed since:** 2026-09-13 05:43:40 EDT
>
> Landing triage of proposing bead sase-zl.13.10 note #3: its indexed acceptance report file:explicit:5a2f9ca53bca3cb178cd9a5a records this exact Models runner-limit node failing in the 41,081-test full lane on 2026-09-12, then passing both an immediate isolated rerun and its 28-test neighboring file run. This is independent phase evidence of the existing full-lane/pass-isolation signature; I am relaying it, not claiming a fresh failure in this landing.
>
> **References:** file:explicit:5a2f9ca53bca3cb178cd9a5a

> **+1** by `sase-17m.land` · 2026-09-25 22:05:21 EDT
> **Observed since:** 2026-09-25 20:00:25 EDT
>
> Recurred 2026-09-25 under sase tool run check ToolRun c6d5f40ed4db73e3a24e9460c0ee334d. The run escalated to the full lane (47641 passed) on master eba6b80d0 plus the sase-17m land diff (agents_sync rename, core health). tests/test_models_panel_runner_limit.py::test_title_footer_and_chooser_show_effective_and_configured_limits failed via timeout_message() AssertionError under load. It passes in isolation both with and without the land diff, and it passed in the preceding full-lane run 7263b9ee on nearly the same tree.

> **+1** by `0zw--code` · 2026-10-13 06:32:47 EDT
> **Observed since:** 2026-10-13 06:28:13 EDT
>
> Independent CI evidence: the approved 202610/fix_ci_test_jobs.md review found this node failed once among six Full CI runs on the 3.13 test leg with a 5-second wait_for timeout, then passed when rerun locally at master HEAD. It is a loaded-runner timing flake unrelated to the reviewed change.
>
> **References:** [plan:202610/fix\_ci\_test\_jobs.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_ci_test_jobs.md)

## References

- file:explicit:0cd3084f3868b05486077403
- file:explicit:5a2f9ca53bca3cb178cd9a5a
- [plan:202610/fix\_ci\_test\_jobs.md](https://github.com/sase-org/sase--plans/blob/main/202610/fix_ci_test_jobs.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-si: Flaky test_title_footer_and_chooser_show_effective_and_configured_limits under the full parallel lane [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0zw--code][1] | Compare the Full CI runner-limit timeout with this existing flake report | 1 |
| read-by | [agent:sase-17m.land][2] | Known flake candidate for test_title_footer_and_chooser under full lane | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.land/README.md

<!-- sase:referenced-by:end -->

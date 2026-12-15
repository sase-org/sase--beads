# Bead: sase-136 — Selection-health flake: TUI app import stays under startup budget

[Bead Pages](../README.md) / sase-136

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:44:15 EDT · **Closed:** 2026-09-19 10:19:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13p][1] | sase-136 fixed the wall-clock flake in this same test and kept the 3290-module cap; this is that cap now being exceeded by 2 modules, a different root cause |
| related | [bead:sase-1ai][2] | Same startup import test; earlier wall-clock flake was fixed, while this report measures process CPU under parallel load |
| related | file:explicit:cee779b29d4a14c6b1d164b6 | attached via sase artifact create --bead |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13p/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ai/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 4 full-run failure records across 4 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260918T233532Z-bb332b5aad32-241621-full-run.json, last
20260919T054645Z-2ec00fe68360-3521821-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-09-19T14:19:56Z · sase-11l.11.5.land.f0--code] Fixed: `tests/ace/tui/test_app_import_budget.py` now measures TUI app import with `time.process_time()` (process CPU, not wall-clock `perf_counter`) under the same 5.0s budget and 3290 module cap. One retry. Verified:

- `.venv/bin/python -m pytest tests/ace/tui/test_app_import_budget.py -q --tb=short` (isolated ~2.7s CPU)
- same node under `pytest -n 4`
- `just check` (scoped, passed)

Do not raise the CPU budget or module cap. Host stitch for this tale lands the change.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:47:19 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

> **+1** by `sase-11l.11.5.land--1` · 2026-09-19 08:25:14 EDT
> **Observed since:** 2026-09-19 08:06:27 EDT
>
> Independent reproduction on 423316a051 during sase-11l.11 landing gate (monitor pz319b38sapt, just check-full test-cost, 6 workers, 43383 items).
>
> tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget failed at 32.71686787693761s vs 5.0s budget (also listed at 59.56s in that run's slowest-20). Immediate isolated rerun on the same tree passed in 2.75s. Hold/pin work did not touch this test; 9cfa200675 last touched the file before this SHA. origin/master 8989d0a724 later retries the assertion 3 times, acknowledging the same load flake.
>
> Evidence: file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63
>
> **References:** file:explicit:cee779b29d4a14c6b1d164b6, file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63

## References

- file:explicit:cee779b29d4a14c6b1d164b6
- file:monitor-stage:test-cost-924070-1789818373189266687-84ef1c63

## Lineage

```mermaid
flowchart TD
    n0["sase-136: Selection-health flake: TUI app import stays under startup budget [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Deduplicate full-suite panel, import-budget and sudo failures before recording evidence | 1 |
| read-by | [agent:sase-14n.15.land][2] | Parent epic readiness recheck | 1 |
| read-by | [agent:sase-16y.land][3] | Import budget flake candidate | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16y.land/README.md

<!-- sase:referenced-by:end -->

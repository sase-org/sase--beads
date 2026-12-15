# Bead: sase-1a2 — test\_reverse\_range\_cycles\_backward\_wraps\_and\_reenters\_from\_custom fails once under a loaded full lane, passes on rerun

[Bead Pages](../README.md) / sase-1a2

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17x.13.10.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17x.13.10.land/README.md) · **Size:** large
**Created:** 2026-09-25 20:54:14 EDT · **Closed:** 2026-10-19 08:39:19 EDT

## Description

Proposed by phase sase-17x.13.10.4 (PROPOSED FOLLOW-UP note #2, 2026-09-25 ~18:59Z) and routed by the sase-17x.13.10 land agent. The Statistics-pane filter test failed once in that phase's full scoped-escalated lane at host load ~20 and passed on rerun on the same tree; the phase touched only Command Line completion code. Likely load-sensitive timing; root cause not investigated. It passed in the land agent's own full lane (47647 passed) later the same day.

---

\## Flake report

- **Test:** `tests/ace/tui/test_statistics_pane_filters.py::test_reverse_range_cycles_backward_wraps_and_reenters_from_custom`
- **Repro:** `sase tool run check (escalated full lane at host load ~20)`

1 fail then 1 pass on an unchanged tree (phase sase-17x.13.10.4), then passed again in a later full lane; failed only under parallel load, no serial failure observed.

## Notes

[2026-10-17T21:03:00Z · sase-1lh.7.5.4.3.3.land] Landing triage of proposing bead sase-1lh.7.5.4.3.3.2 note #3: Full CI 39046170656 Python 3.12 timed out after 5s in test_reverse_range_cycles_backward_wraps_and_reenters_from_custom; 3.13/3.14 passed on that run. Exact existing owner; no duplicate task.

[2026-10-19T12:39:19Z · sase-1mk.9.7.land] Fixed by phase sase-1mk.4 with 20-run stress evidence and 74 targeted tests; release Full CI 39229885153 and Master Gate 39237716543 passed. Evidence: file:explicit:588c932adae1aadce88ef449.

## Attachments

- 🔒 sase-1kx-previous-ci.log · text/plain · 290.72 KiB (private attachment)

## +1 Evidence

> **+1** by `sase-1kx.5.3.land` · 2026-10-14 22:28:34 EDT
> **Observed since:** 2026-10-14 22:15:54 EDT
>
> Independent remote evidence found while triaging sase-1kx.5.3.2 note #2: Full CI 38650800228 at 2465bc7a1814aff6dcc5232e5218b9a424f843d3 failed tests/ace/tui/test_statistics_pane_filters.py::test_reverse_range_cycles_backward_wraps_and_reenters_from_custom with wait_for() timed out after 5.0s, predicate never True, on Python 3.14. Later Full CI 38653006628 on exactly the same SHA passed the entire Python 3.14 job. The epic repair commit touches neither Statistics code nor this test; this matches the existing exact-node load-sensitive flake. CI source https://github.com/sase-org/sase/actions/runs/38650800228 and passing witness https://github.com/sase-org/sase/actions/runs/38653006628 . Failure log 🔒 sase-1kx-previous-ci.log
>
> **Attachments:**
> - 🔒 sase-1kx-previous-ci.log · text/plain · 290.72 KiB (private attachment)

## Lineage

```mermaid
flowchart TD
    n0["sase-1a2: test_reverse_range_cycles_backward_wraps_and_reenters_from_custom fails once under a loaded full lane, passes on rerun [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.1][1] | Check whether existing task beads cover the clean-base Rich/Python 3.14 rendering failures | 1 |
| read-by | [agent:sase-1mk.4][2] | Need the flake beads and parent epic scope for tui-pilots phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lh.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1mk.4/README.md

<!-- sase:referenced-by:end -->

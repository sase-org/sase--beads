# Bead: sase-1q9 — Serve the machine-capacity display report from the artifact index instead of a 17 s filesystem walk

[Bead Pages](../README.md) / sase-1q9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1q5.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1q5.land.md) · **Size:** large
**Created:** 2026-10-31 00:32:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nc][1] | Capacity walk heaps feed the TUI GC pauses sase-1nc tracks; measure via its post-sase-1q5 soak first |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Serve the machine-capacity display report from the persistent artifact index instead of a filesystem artifact walk. Today `machine_capacity_report()` (src/sase/core/runner_slots/_machine_capacity.py) rebuilds `runner_slots.scan.json` through `collect_runner_slot_records` whenever the admission token changes. The research for epic sase-1q5 measured that walk at about 17 s and 0.45 GB of transient heap. Phase sase-1q5.7 rate-limited display rescans from 30 s to 120 s and memoized the parsed scan cache, so the walk now runs at most once per 120 s in a TUI worker thread. Its transient heap still feeds young-generation GC pauses in the long-lived TUI. An index-backed capacity query (active, non-terminal records only, through sase-core per the Rust core boundary) would make the display feed cost O(active rows). Measure first with the post-restart remeasure recipe in docs/contribute/perf-runbook.md, and confirm with tools/tui_freeze_report that capacity walks still appear before building it.


Epic sase-1q5's plan scoped this out explicitly ("An index-backed capacity query is out of scope. If the walk still shows up, record a PROPOSED FOLLOW-UP"). Phase sase-1q5.7 recorded it as note #1. It needs a new sase-core query surface and admission-parity tests, which the epic's bounded phases did not cover.

## Lineage

```mermaid
flowchart TD
    n0["sase-1q9: Serve the machine-capacity display report from the artifact index instead of a 17 s filesystem walk [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need remaining candidate details, umbrella j0 state, leftover 1i5.9 release phase, and 1qu leftover from j7 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md

<!-- sase:referenced-by:end -->

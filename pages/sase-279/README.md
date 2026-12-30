# Bead: sase-279 — sase-bob: make a dispatch\_tick with nothing to do cheap

[Bead Pages](../README.md) / sase-279

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-26s.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md) · **Size:** large
**Created:** 2026-12-29 09:13:02 EST · **Closed:** 2026-12-30 06:50:30 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-237][1] | sase-237 is about ticks that slow down with requests in flight; sase-279 is about ticks with nothing to do |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-237/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-26s.1.7 (note 5). Numbers come from the 30-minute idle sample on the Mac, 2026-12-28 23:43 to 2026-12-29 00:13 EST, in docs/contribute/perf-runbook.md. SASE used 71.80% of a core there; the target of sase-26s.1 was 60%.

routine:bob_dispatch used 12.44% of a core. dispatch_tick started 0.87 times a minute, took about 7 s each time, and was a no-op every time.

---

\## Feature proposal

Decide cheaply whether Bob has any work before the full tick runs. One option is an fs trigger with a max_quiet backstop, as bob_dispatch_lane already has. Tags in the vault must still be picked up as fast as now.

The code is in sase-bob, and sase-26s.1 planned these numbers as input for a later round and was told not to turn off more jobs to reach its target.

## Notes

[2026-12-30T11:50:07Z · sase-282--code] What kept opening a bead store on the idle Mac: a launched request whose agent had died without a verdict, and a Failed card, which any agent may take over at any age. Neither has work for a tick, but each made every tick read its bead. sase-282 lets a machine with nothing under way rest: each tick looks for changes first and runs in full only at the first one, or every five minutes (dispatch.rest_seconds). Measured on the Mac with its real vault and settings and copies of its ledger and journal: the look costs 0.43 s of CPU (median of ten runs, at most 0.47), with Python startup and bob included. A full tick costs about 8.5 s. At one look a minute and a full tick every five minutes that is an estimated 3.5% of a core, down from 12.4%. The real share can only be measured after sase update on the Mac.

## References

- [plan:202612/mac\_cpu\_diet.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_cpu_diet.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-279: sase-bob: make a dispatch_tick with nothing to do cheap [closed]"]
```

## Runs

- [sase-282](../sase-282/README.md) ✓ done · 2026-12-30

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-26s.1.land][1] | Check that the bead and its related link were saved | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->

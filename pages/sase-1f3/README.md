# Bead: sase-1f3 — Capture sase-1ez live after-measurement and 24h soak on a TUI restarted onto the landed code

[Bead Pages](../README.md) / sase-1f3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ez.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ez.land.md) · **Size:** small
**Created:** 2026-10-02 22:36:48 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nc][1] | Use existing long-lived measurement and soak acceptance; this task implements measured fixes |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nc/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Run the live before/after acceptance capture for epic sase-1ez (plan:202610/tui_freeze_gc_heap.md, phase `acceptance`) once the user's ACE TUI runs the landed code. The capture must include the sase-1ez closeout tale's config-token revalidator fix, and the TUI has to be restarted by the user, not by an agent (tui_perf.md rule 15).

1. Confirm the TUI has restarted onto landed code. `~/.sase/logs/tui_startup.jsonl` rows should carry `app_instance_id`, and `tui_stalls.jsonl` should contain `tui_gc_pause` / `tui_memory_heartbeat` rows. As of 2026-10-02 22:27 EDT there were none: the newest startup row (19:52) predates the telemetry. If no such rows exist, ask the user through /sase_questions to restart the TUI.
2. On one `app_instance_id` starting ≥20 min after the restart, run `tools/tui_freeze_report` over a busy hour, then over a 4-hour RSS window. Use /sase_monitor to wait out the windows.
3. Compare against the baselines: 10.7-12.9% frozen by the watchdog (sase-1ez.8 reproduced 12.31% over 478 s, median 2.5 s, on the old log); gen-2 at 16.7% and all GC at 25.5% of wall time; gen-2 p50 2.16 s; RSS 1.48 -> 4.66 GB plus 1.46 GB swap in 50 min.
4. Targets: zero automatic or backstop gen-2 collections starting within 2 s of input; idle-collection p95 ≤ 500 ms; total GC < 3% of wall time; < 0.5% of wall time in hitches, with no `late` hitches except idle-collection ones; RSS growth < 0.5 GB over 4 h with VmSwap about 0; j/k p95 < 16 ms (`SASE_TUI_PERF=1` or tests/ace/tui/bench_tui_jk.py).
5. Also run a 24-hour soak on the same instance, as sase-1ez.8 note #3 proposed.
6. Record a before/after table plus an evidence artifact. File each miss through /sase_new_task. A miss on idle collections or RSS makes the deferred LinkIndex-into-sase_core follow-up from the plan's Out of scope section worth reconsidering.


Proposed by sase-1ez.8 (notes #1 and #3). This cannot be part of the sase-1ez landing. It needs the user to restart their TUI onto code that includes the landing tale's own commit, followed by multi-hour capture windows (busy hour, 4 h RSS, 24 h soak). The epic closeout must not wait on that commit or those windows. The code, telemetry, and report tool (tools/tui_freeze_report) it uses have all landed and are verified by tests.

## Notes

[2026-10-20T14:39:52Z · 12g] PARTIAL MEASUREMENT: Retained telemetry on athena records a 32.44874-second MainThread generation-2 backstop collection at event timestamp 2026-10-20T11:35:03.287799Z, followed by a recovered hitch of 36.954 seconds with 33.138 seconds GC overlap. An idle collection later took 23.506427 seconds. Current heartbeat confirms raised threshold policy; apollo also has multi-second collections. Filed measured repair task sase-1nc as this task requests. Snapshot file:explicit:ad1e7ce90193b27acc2942c4 section 4 records quantiles, unequal retention windows, source evidence, and acceptance limits. These retained slices are not the full matched-workload four-hour/24-hour soak and do not close this acceptance task. Sampled stacks do not by themselves identify the source of cyclic allocations.

## +1 Evidence

> **+1** by `sase-1nf.14.1.land` · 2026-10-29 23:04:03 EDT
> **Observed since:** 2026-10-29 22:36:28 EDT
>
> Attempted on fixed code and still incomplete (from sase-1nf.14.1.7/.8, triaged by the sase-1nf.14.1 land agent). Fixed capture research:202610/tui_gc_fixed_capture_20261028.md covered ~4,520 s per host. The same-instance 24 h soak research:202610/tui_gc_fixed_soak_20261029.md was cut off at 2026-10-28T23:10Z, when both TUIs did an in-process --restart-service onto c33e9757. That kept the same PIDs, start ticks, and boot ID but minted new app_instance_ids, so only ~7,229 s of post-warmup coverage was observed. Every acceptance run exited 1 (FAIL/INCOMPLETE). Representative Agents j/k never met the 100-action/4-bin floor (best hours had 31/9 actions), no other tabs were declared, and Apollo had no text-entry activity. The user closed both measurement phases on the FAIL/INCOMPLETE matrix and asked for no further waiting on that epic. A new run needs freshly preflighted instances, with watchers pinned to app_instance_id rather than the PID, and should come after the re-landed graph-allocation fix (recovered diff file:explicit:cc1fcd3f9d4bd944a9c454b5).
>
> **References:** research:202610/tui\_gc\_fixed\_soak\_20261029.md, research:202610/tui\_gc\_fixed\_capture\_20261028.md, file:explicit:8ce7eae6df0b33fe4d6aae99

## References

- research:202610/tui\_gc\_fixed\_soak\_20261029.md
- research:202610/tui\_gc\_fixed\_capture\_20261028.md
- file:explicit:8ce7eae6df0b33fe4d6aae99

## Lineage

```mermaid
flowchart TD
    n0["sase-1f3: Capture sase-1ez live after-measurement and 24h soak on a TUI restarted onto the landed code [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Check whether the existing GC soak follow-up already covers the newly measured long collections | 1 |
| read-by | [agent:9b][2] | Determine whether audit issues are already being addressed by existing epics/phases | 1 |
| read-by | [agent:research.5k.gem][3] | Investigating TUI freeze acceptance targets and history | 1 |
| read-by | [agent:sase-1nf.12][4] | Need sase-1f3 targets for --acceptance mode | 1 |
| read-by | [agent:sase-1nf.13--6][5] | Check exact target units and busy-hour acceptance scope | 1 |
| read-by | [agent:sase-1nf.14.1.land--2][6] | confirm soak bead stays open | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.5k.gem/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1nf.12/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.13.md
[6]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1nf.14.1.land.md

<!-- sase:referenced-by:end -->

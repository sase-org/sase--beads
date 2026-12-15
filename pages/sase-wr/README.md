# Bead: sase-wr — Retire ace\_refresh\_tokens

[Bead Pages](../README.md) / sase-wr

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ace_refresh_tokens`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-wn.5` · **Size:** small
**Created:** 2026-09-04 13:09:56 EDT · **Closed:** 2026-10-10 08:55:45 EDT

## Flag

- **Key:** `ace_refresh_tokens`
- **Remove by date:** `2026-12-03`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Gate ACE and proc refreshes on per-surface stat-only change tokens.

---

\## Feature flag `ace_refresh_tokens` · sunset

- **On:** ACE auto-refresh and ProcObserver gate expensive surface loads on per-surface stat-only change tokens, while watcher dirty flags, exact agent deltas, and the sanity interval still force a refresh.
- **Off:** ACE auto-refresh keeps today's watcher-aware path, including the watcherless unconditional full reconcile, and ProcObserver parses the durable proc store on every poll.

**Remove when:** A soak on both Linux and macOS meets the idle CPU and freshness targets, with token-gated refreshes remaining correct under watcher and watcherless operation.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-05T22:06:22Z · sase-wn.land] From the sase-wn land agent: phase sase-wn.5 recorded a PROPOSED FOLLOW-UP to capture the 30-minute watcherless ACE idle CPU soak on Linux and macOS (idle CPU, stall-watchdog records, RSS trajectory); no soak was captured during the epic. That soak is exactly this flag's remove-when condition, so the proposal is routed here rather than to a new task. Capture recipe: docs/perf_runbook.md 'Idle-host CPU diet' (steps 3-5).

[2026-10-10T12:55:45Z · sase-1jc.7] Epic sase-1jc authorizes retiring ace_refresh_tokens, superseding the soak wait. Removed the registry definition and Off branches in proc_observer._store_rows and event_refresh auto-refresh; stat-only token gating with dirty/sanity recovery is now unconditional. Verified: test_proc_observer_tokens, auto-refresh debounce + notifications suites green.

## Lineage

```mermaid
flowchart TD
    n0["sase-wr: Retire ace_refresh_tokens [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0ze--code][1] | Feature-flags lint reports these closed flag beads still have surviving registry definitions | 1 |
| read-by | [agent:sase-1j6.10.5--1][2] | Check whether existing beads already track the feature-flag lint failures | 1 |
| read-by | [agent:sase-1jc.12][3] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ze.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.10.5.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->

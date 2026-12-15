# Bead: sase-1jr — tui\_perf.md rule 14 still conditions token refresh on the retired ace\_refresh\_tokens flag

[Bead Pages](../README.md) / sase-1jr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md) · **Size:** xsmall
**Created:** 2026-10-10 19:56:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1jc][1] | Proposed by every sase-1jc phase (sase-1jc.1 through sase-1jc.12 PROPOSED FOLLOW-UP notes); the epic's auto memory decision skipped this edit |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jc/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `tui_perf.md`

Epic sase-1jc retired the `ace_refresh_tokens` sunset flag; token-based refresh is now unconditional. Rule 14 in `sase/memory/tui_perf.md` ("Idle ticks skip unchanged surfaces.") still opens "With `ace_refresh_tokens` on (the default), auto-refresh probes stat-only change tokens...". Remove the flag condition so the rule reads that auto-refresh always probes stat-only change tokens and reloads only drifted surfaces. Preserve the rest of the rule verbatim: do not restore `not watcher_active => reload everything`, the `refresh.auto_tick` span counters (`surfaces_reloaded`, `surfaces`, `axe_file_opens`), the `axe.collect` `file_opens` events under `SASE_TUI_TRACE=1`, and the quiet-tick expectation. Republish with `sase memory init`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jr: tui_perf.md rule 14 still conditions token refresh on the retired ace_refresh_tokens flag [ready]"]
```

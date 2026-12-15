# Bead: sase-zx — Retire agents\_deferred\_history

[Bead Pages](../README.md) / sase-zx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_deferred_history`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zu.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zu.2/README.md) · **Size:** small
**Created:** 2026-09-12 14:15:56 EDT · **Closed:** 2026-09-13 15:32:16 EDT

## Flag

- **Key:** `agents_deferred_history`
- **Remove by date:** `2026-12-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Pushdown misses in the Agents tab serve the bounded recent-history window first and arm the existing quiet-window full-history reconcile.

---

\## Feature flag `agents_deferred_history` · beta

- **On:** Pushdown misses in the Agents tab serve the bounded recent-history window first and arm the existing quiet-window full-history reconcile.
- **Off:** A committed Agents-tab query that cannot be pushed down escalates immediately to the legacy full-history source scan.

**Remove when:** The deferred-history path has parity coverage for all planned query batteries and the epic removes its flag-gated fallback branch.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-13T19:32:16Z · sase-zu.8.5--1] Closed by sase-zu.8.5 acceptance. agents_deferred_history has no flag definition, registry entry, schema key or executable branch (grep over src/tests/tools/Justfile is empty); the deferred bounded-history path is unconditional. Evidence on sase-core pin 23f19f0: tests/test_agent_load_tiering_production_oracle.py zero-diff for the full query battery through load_tiered_agents; 13k synthetic production full history 0 missing / 0 extra; athena real ACE session with not machine:apollo got bounded first paint (agents_ready_seconds 6.457) and exactly one input_quiet_tier2_reconcile. Published in docs/perf_runbook.md 'Measured acceptance (sase-zu.8.5)'.

## Lineage

```mermaid
flowchart TD
    n0["sase-zx: Retire agents_deferred_history [closed]"]
```

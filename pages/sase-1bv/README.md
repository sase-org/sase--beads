# Bead: sase-1bv — Retire ace\_tool\_runs

[Bead Pages](../README.md) / sase-1bv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `ace_tool_runs` · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1bt.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1bt.3.md) · **Size:** small
**Created:** 2026-09-27 19:46:59 EDT · **Closed:** 2026-09-28 14:26:43 EDT

## Flag

- **Key:** `ace_tool_runs`
- **Remove by date:** `2026-12-26`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-09-28T16:37:20Z · done
>
> (none)
>
> Reopened 2026-09-28T17:29:20Z by `sase bead open`

## Description

row chips, header chip and field, copy target, Runs card and Tools chrome changes, v targets, LLM Calls/slow-tool/Context links, Admin Tools tab, OpenToolRun action, Procs marker, and palette commands render

---

\## Feature flag `ace_tool_runs` · beta

- **On:** row chips, header chip and field, copy target, Runs card and Tools chrome changes, v targets, LLM Calls/slow-tool/Context links, Admin Tools tab, OpenToolRun action, Procs marker, and palette commands render
- **Off:** rows, headers, Tools deck, Admin Center, notifications, and Procs render exactly as today with 7 Admin Center tabs

**Remove when:** cutover has verified goldens, live captures, and the j/k bench with the flag on

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-28T16:37:20Z · sase-1bt.12] ace_tool_runs removed: Off branches deleted across 26 source sites, tool_runs/flag.py deleted, registry + JSON schema entries removed, tests collapsed to single-state, 26 deterministic PNG goldens added and inspected. j/k bench on-vs-off shows no regression (next p95 21.95 vs 49.81ms, prev_agent_panel p95 80.46 vs 81.52ms on the large-list baseline).

[2026-09-28T17:29:41Z · 0tn--1] Reopened: bead was closed by sase-1bt.12 before the ace_tool_runs removal landed (registry + flag.py + Off branches still on origin/master 77438b4ef1, so rule 7 fails just check for every checkout). Re-close on landing the removal.

[2026-09-28T18:26:43Z · sase-1bt.land] Re-closed by sase-1bt.land: ace_tool_runs removal landed on master in 02ff49120f (sase-1bt.12) — sase flag show ace_tool_runs reports unknown flag, registry/schema/flag.py/Off branches gone; tools/check_feature_flags only warned rule 8 (live bead without definition), which this close resolves.

## Lineage

```mermaid
flowchart TD
    n0["sase-1bv: Retire ace_tool_runs [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1bt.12][1] | cutover needs the flag bead state for ace_tool_runs removal | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1bt.12/README.md

<!-- sase:referenced-by:end -->

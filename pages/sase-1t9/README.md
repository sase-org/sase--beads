# Bead: sase-1t9 — Hijack every bulk-marked agent with a per-agent decision summary

[Bead Pages](../README.md) / sase-1t9

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1t2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1t2.land/README.md) · **Size:** large
**Created:** 2026-11-17 05:39:09 EST

## Description

\## Feature proposal

Bulk-marked rows are refused by the v2 hijack decision with a bulk refusal code; `,k` acts on exactly one resolved occupant.

Proposal: let `,k` (and `sase agent hijack` with multiple names) hijack every marked agent, resolving each to its occupant, deduplicating by target key, and reporting a per-agent summary (immediate / latched / redirect / refused with code), with the same exactly-once and at-most-one-successor guarantees as single hijacks.


Epic sase-1t2 (plan:202611/agent_hijack_dependability.md) deferred bulk hijack in its land phase; the epic's scope was single-target correctness, and bulk needs its own UX for mixed per-agent decisions. Proposed by the plan's land phase sase-1t2.14 (not recorded there); filed by the sase-1t2 land agent.

## Lineage

```mermaid
flowchart TD
    n0["sase-1t9: Hijack every bulk-marked agent with a per-agent decision summary [ready]"]
```

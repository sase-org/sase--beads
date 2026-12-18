# Bead: sase-201 — just check sub-stages re-run \_refresh-sase-core-checkout and trigger repeated sase\_core\_rs rebuilds mid-check

[Bead Pages](../README.md) / sase-201

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zy.land/README.md) · **Size:** small
**Created:** 2026-12-17 19:04:11 EST

## Description

\## Bug

- **Location:** `Justfile (_setup at lines 123-137, check at lines 1022-1052, check-full at lines 1063+)`

Run sase tool run check while new commits land on linked sase-core's origin/master. Because check depends on _setup and then invokes sub-recipes (just _lint-mypy, just _lint-flags, just _lint-symvision, just validate, just test-scoped, etc.) that each also depend on _setup, every sub-stage re-runs _refresh-sase-core-checkout and pulls the newly landed sase-core commits, triggering a fresh ~18m sase_core_rs release rebuild inside the same check run. Observed 3 rebuilds inside ToolRun 95d7de2cd785c5795e8610de3cd2d665 (proposed by sase-1zy.2 note #3).

Inflates a single just check run by ~18 minutes per concurrent sase-core commit and shifts the sase_core_rs binary mid-verification across stages. Gate _refresh-sase-core-checkout (or _setup core refresh) with an exported env guard set by check/check-full once its top-level _setup finishes.

## Lineage

```mermaid
flowchart TD
    n0["sase-201: just check sub-stages re-run _refresh-sase-core-checkout and trigger repeated sase_core_rs rebuilds mid-check [open]"]
```

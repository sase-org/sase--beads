# Bead: sase-107 — Retire agents\_machine\_pushdown

[Bead Pages](../README.md) / sase-107

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_machine_pushdown`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zu.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zu.5/README.md) · **Size:** small
**Created:** 2026-09-13 07:06:51 EDT · **Closed:** 2026-09-13 15:33:07 EDT

## Flag

- **Key:** `agents_machine_pushdown`
- **Remove by date:** `2026-12-12`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Compile machine: filters into exact artifact-index candidate predicates.

---

\## Feature flag `agents_machine_pushdown` · beta

- **On:** The Agents-tab pushdown compilers compile machine:VAL and not machine:VAL into exact index candidate filters so those queries stay on the bounded window path.
- **Off:** machine: filters stay unpushable and fall off the indexed candidate path, matching pre-epic behavior.

**Remove when:** The parity oracle passes for machine:apollo, not machine:apollo, and mixed boolean compounds, and the agents-live field coverage contract is in place.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-13T19:33:07Z · sase-zu.8.5--1] Closed by sase-zu.8.5 acceptance. agents_machine_pushdown has no flag definition, registry entry, schema key or executable branch (grep over src/tests/tools/Justfile is empty); machine pushdown is unconditional. Evidence on sase-core pin 23f19f0 (index schema 30): production oracle zero-diff regressions for conflicting source/owner provenance under machine:apollo, mixed-provenance family trees for both polarities, meta-over-done precedence and post-index owner repair; not machine:apollo stays on the bounded window (13k synthetic 101.1 ms p50, athena real 1002.4 ms p50 vs 10866.4 ms source scan). Published in docs/perf_runbook.md.

## Lineage

```mermaid
flowchart TD
    n0["sase-107: Retire agents_machine_pushdown [closed]"]
```

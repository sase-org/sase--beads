# Bead: sase-1zc — Teach the Rust cleanup planner about gate turns and named procs

[Bead Pages](../README.md) / sase-1zc

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.4.1.land/README.md) · **Size:** large
**Created:** 2026-12-16 08:00:48 EST

## Description

\## Feature proposal

Proposed by sase-1yx.2.1.4.1.3 note 2. On a7bc52cf64 the attached probe_cleanup yields one candidate and one preview kill for a settling gate. ACE filters it at confirmation. AgentCleanupTargetWire v6 has monitor facts but no gate or named-proc state. Design a shared eligibility and skip contract in sase-core agent_cleanup, with parity tests for all scopes and mixed live, pending and terminal gates plus active and terminal named procs. Keep explicit pending cancellation and named-proc stops distinct from process kills. Cover the PyO3 binding and Python adapter, version compatibility and the sase-core pin.

The gate guard must exclude live rows in the current ACE selection and protect process signals now. A reusable schema for all frontends and both kinds of special rows is a broader change to the pre-existing planner. Preserve ACE’s skip counts, pending cancel and active proc semantics when replacing its filtering.

## References

- file:explicit:358f1b18b36bcfe36258461a

## Lineage

```mermaid
flowchart TD
    n0["sase-1zc: Teach the Rust cleanup planner about gate turns and named procs [open]"]
```

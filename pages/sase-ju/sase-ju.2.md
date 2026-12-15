# Bead: sase-ju.2 — Structured blocked reasons through the wait barrier

[Bead Pages](../README.md) / [sase-ju](README.md) / sase-ju.2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.y4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.y4/README.md) · **Assignee:** `sase-ju.2` · **Size:** medium
**Created:** 2026-08-12 07:29:29 EDT · **Closed:** 2026-08-12 08:14:47 EDT
**Plan:** [202608/bead\_wait\_store\_diagnostics.md](https://github.com/sase-org/sase--plans/blob/main/202608/bead_wait_store_diagnostics.md)

## Description

signal: give every blocked bead dependency a reason (store_unavailable, absent_from_store, not_closed), persist it on the waiting marker through the sase-core waiting wire, and make the wait_checks and bead_store_refresh chops report the undecidable cases instead of counting them as ordinary no-ops.

## Dependencies

- **Depends on:** [sase-ju.1](sase-ju.1.md) ✓ · ⧖ 2026-08-12
- **Blocks:** [sase-ju.3](sase-ju.3.md) ✓ · ⧖ 2026-08-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ju.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ju.2/README.md) | [sase-ju.2](sase-ju.2.md) | 0 |

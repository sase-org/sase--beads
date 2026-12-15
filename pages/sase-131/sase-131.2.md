# Bead: sase-131.2 — One batched Rust call per apply pass

[Bead Pages](../README.md) / [sase-131](README.md) / sase-131.2

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0n5.md) · **Assignee:** `sase-131.2` · **Size:** medium
**Created:** 2026-09-18 14:40:55 EDT · **Closed:** 2026-09-18 14:43:59 EDT
**Plan:** [202609/artifact\_link\_backfill\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md)

## Description

python-batched-adoption: rework apply_events_to_beads to collect every endpoint projection it currently issues one Rust call at a time and submit them as a single batched call through a new facade wrapper, preserving affected-key computation, changed aggregation, commit-once, and receipt semantics.

## Dependencies

- **Depends on:** [sase-131.1](sase-131.1.md) ✓ · ⧖ 2026-09-18
- **Blocks:** [sase-131.3](sase-131.3.md) ✓ · ⧖ 2026-09-18
- **Blocks:** [sase-131.5](sase-131.5.md) ✓ · ⧖ 2026-09-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-131.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.2/README.md) | [sase-131.2](sase-131.2.md) | 0 |

# Bead: sase-131.3 — Chop budget reaches every publication step

[Bead Pages](../README.md) / [sase-131](README.md) / sase-131.3

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0n5.md) · **Assignee:** `sase-131.3` · **Size:** medium
**Created:** 2026-09-18 14:40:57 EDT · **Closed:** 2026-09-18 14:43:59 EDT
**Plan:** [202609/artifact\_link\_backfill\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md)

## Description

deadline-propagation: thread an optional monotonic deadline from the artifact_link_backfill chop through persist_derived_link_candidates, drain_artifact_link_outbox, publish_artifact_link_events, and apply_events_to_beads so expiry defers remaining work with diagnostics and no receipts, leaving deferred outbox entries queued for the next tick.

## Dependencies

- **Depends on:** [sase-131.2](sase-131.2.md) ✓ · ⧖ 2026-09-18
- **Blocks:** [sase-131.5](sase-131.5.md) ✓ · ⧖ 2026-09-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-131.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-131.3/README.md) | [sase-131.3](sase-131.3.md) | 0 |

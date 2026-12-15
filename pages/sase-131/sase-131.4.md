# Bead: sase-131.4 — Stop the duplicate and fairness amplification

[Bead Pages](../README.md) / [sase-131](README.md) / sase-131.4

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0n5.md) · **Assignee:** `sase-131.4` · **Size:** small
**Created:** 2026-09-18 14:40:58 EDT · **Closed:** 2026-09-18 14:43:59 EDT
**Plan:** [202609/artifact\_link\_backfill\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md)

## Description

outbox-hygiene-and-chop-hardening: make append_artifact_link_outbox_event skip byte-identical duplicate events for an already-queued operation_id, and persist the chop's fairness cursor at project start so a hard kill still rotates the project order on the next tick.

## Dependencies

- **Blocks:** [sase-131.5](sase-131.5.md) ✓ · ⧖ 2026-09-18

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4n.final][1] | Verify who closed a bead while its launch was queued (closed-bead guard evidence) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4n.final/README.md

<!-- sase:referenced-by:end -->

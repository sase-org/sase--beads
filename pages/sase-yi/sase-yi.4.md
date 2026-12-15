# Bead: sase-yi.4 — Automatic link writes publish as events through the machine lane

[Bead Pages](../README.md) / [sase-yi](README.md) / sase-yi.4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.08o](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.08o.md) · **Assignee:** `sase-yi.4` · **Size:** large
**Created:** 2026-09-08 12:36:49 EDT · **Closed:** 2026-09-08 13:59:04 EDT
**Plan:** [202609/artifact\_link\_event\_store.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_event_store.md)

## Description

event-publisher: behind a new beta flag, automatic writers enqueue events instead of dirtying agent sidecar clones, and a serialized per-project publisher batches them into the hidden host-owned clones with bounded integrate-push retry.

## Dependencies

- **Depends on:** [sase-yi.3](sase-yi.3.md) ✓ · ⧖ 2026-09-08
- **Blocks:** [sase-yi.6](sase-yi.6.md) ✓ · ⧖ 2026-09-08

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-yi.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-yi.4/README.md) | [sase-yi.4](sase-yi.4.md) | 0 |

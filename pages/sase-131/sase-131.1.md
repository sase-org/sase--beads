# Bead: sase-131.1 — Batched bead endpoint projection in sase-core

[Bead Pages](../README.md) / [sase-131](README.md) / sase-131.1

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0n5.md) · **Assignee:** `sase-131.1` · **Size:** medium
**Created:** 2026-09-18 14:40:54 EDT · **Closed:** 2026-09-18 14:43:59 EDT
**Plan:** [202609/artifact\_link\_backfill\_timeout.md](https://github.com/sase-org/sase--plans/blob/main/202609/artifact_link_backfill_timeout.md)

## Description

rust-batched-projection: add a batched bead endpoint projection operation to the sase_core crate and its PyO3 binding that applies N projection specs with one store open/load and one persist, with sequential-parity semantics, per-spec outcomes, contract-validator updates, and a performance measurement gate.

## Dependencies

- **Blocks:** [sase-131.2](sase-131.2.md) ✓ · ⧖ 2026-09-18

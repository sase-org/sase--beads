# Bead: sase-rt.1 — Rust feature-flag preference store and bindings

[Bead Pages](../README.md) / [sase-rt](README.md) / sase-rt.1

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.09g](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.09g.md) · **Assignee:** `sase-rs.1` · **Size:** medium
**Created:** 2026-08-21 10:00:40 EDT
**Plan:** [202608/feature\_flag\_control\_center.md](https://github.com/sase-org/sase--plans/blob/main/202608/feature_flag_control_center.md)

## Description

core: add a versioned, locked, atomic machine-state store for persistent feature-flag booleans in sase-core, expose strict PyO3 read and set bindings, and prove concurrency, corruption, downgrade, and durability behavior.

## Dependencies

- **Blocks:** [sase-rt.2](sase-rt.2.md) ◐ · ⧖ 2026-08-21

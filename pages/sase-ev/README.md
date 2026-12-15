# Bead: sase-ev — Resolve the dormant Rust bead-show renderer divergence

[Bead Pages](../README.md) / sase-ev

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-en.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-en.land.md) · **Size:** medium
**Created:** 2026-08-03 10:49:42 EDT · **Closed:** 2026-08-05 15:01:19 EDT

## Description

Deferred by epic bead sase-en in plans:202608/bead_show_speed.md; not caused by that epic. crates/sase_core/src/bead/cli.rs::handle_show remains a dormant parity renderer that performs its own multi-issue read and lacks the live Python renderer's prose wrapping, style palette, refs, creator/page URLs, plan links, and the new single-pass detail snapshot. The host deliberately defers show away from this Rust path. Scope: decide and document whether to bring the Rust renderer to tested byte parity and activate it or delete the misleading deferred path; avoid maintaining a third output contract, and cover the chosen boundary end to end.

## Lineage

```mermaid
flowchart TD
    n0["sase-ev: Resolve the dormant Rust bead-show renderer divergence [closed]"]
```

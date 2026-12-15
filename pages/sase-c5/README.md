# Bead: sase-c5 — Reconcile widespread ACE PNG snapshot drift

[Bead Pages](../README.md) / sase-c5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 09:49:19 EDT · **Closed:** 2026-07-31 10:17:54 EDT

## Description

Discovered while running just test for sase-bp; also proposed in closed phase sase-bv.4. The full suite has 53 PNG golden mismatches across Config Center, inventory picker, models alias picker, and renamed family-root views. None involve files changed by sase-bp. Inspect the generated expected/actual/diff artifacts under .pytest_cache/sase-visual, determine whether the current rendering is intentional, update only intentional goldens, and rerun just test-visual.

## Lineage

```mermaid
flowchart TD
    n0["sase-c5: Reconcile widespread ACE PNG snapshot drift [closed]"]
```

# Bead: sase-c2 — Refresh stale generated provider skill copies

[Bead Pages](../README.md) / sase-c2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 09:41:37 EDT · **Closed:** 2026-07-31 09:49:46 EDT

## Description

Discovered while running just check for sase-bp; also proposed in closed phase sase-bv.4. sase validate reports init skills --check would overwrite 10 provider copies of sase_beads and sase_git_commit under the chezmoi source. Refresh and deploy the generated skills in the appropriate clean/landed workflow, then verify sase validate passes.

## Lineage

```mermaid
flowchart TD
    n0["sase-c2: Refresh stale generated provider skill copies [closed]"]
```

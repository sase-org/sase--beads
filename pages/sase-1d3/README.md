# Bead: sase-1d3 — Highlight the bead note @path attachment grammar in sase-nvim

[Bead Pages](../README.md) / sase-1d3

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ck.land/README.md) · **Size:** medium
**Created:** 2026-09-29 23:51:48 EDT

## Description

\## Feature proposal

In sase-nvim, highlight @<path>, quoted @"...", @@ escapes, and @attachment:<name> tokens in bead note buffers. Follow the sase-core grammar (boundary rules, path-shaped rule, literal zones), ideally through the existing LSP or scanner tokens rather than a divergent regex.


Epic sase-1ck did not touch the sase-nvim plugin, a separate linked repo. Editor highlighting is a new surface.

## Lineage

```mermaid
flowchart TD
    n0["sase-1d3: Highlight the bead note @path attachment grammar in sase-nvim [ready]"]
```

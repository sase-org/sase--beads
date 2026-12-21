# Bead: sase-22e — Patch named-proc rows on the Agents tab when the procs token drifts

[Bead Pages](../README.md) / sase-22e

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21z.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21z.land/README.md) · **Size:** large
**Created:** 2026-12-21 16:25:20 EST

## Description

\## Feature proposal

Refresh stand-alone named-proc rows on the Agents tab when the procs surface token drifts,
by patching only the affected proc rows instead of waiting for `rr` or the 300 s sanity
floor (sase-21z plan "Follow-ups" item 3, requirement R6). The procs token is probed in
`src/sase/ace/tui/actions/event_refresh/_surface_tokens/_probe.py`. Never use a Tier-1
broad load for this, and keep quiet ticks at zero loads.


Requirement R6 of epic sase-21z puts stand-alone named-proc rows out of scope: the epic's
cursor, watcher, and poll changes cover agent artifact rows only.

## Lineage

```mermaid
flowchart TD
    n0["sase-22e: Patch named-proc rows on the Agents tab when the procs token drifts [open]"]
```

# Bead: sase-1p7 — Set SASE\_CLIENT in sase-nvim and sase-telegram so Footprint records editor and chat hits

[Bead Pages](../README.md) / sase-1p7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1p1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1p1.land.md) · **Size:** small
**Created:** 2026-10-28 12:04:53 EDT

## Description

\## Feature proposal

Footprint's CLI recorder (src/sase/footprint/_actor.py) classifies a process as actor=human with via=editor when `SASE_CLIENT=nvim`, and via=chat when `SASE_CLIENT=telegram`. No first-party client sets the variable yet. Every `sase` subprocess that sase-nvim (completion, commands) or sase-telegram (chat-driven commands) spawns therefore records as human/cli, or as unknown when it has no TTY. Its editor and chat usage disappears into the CLI counts, and the plan's `editor`/`chat` via values never appear.

Proposal: set `SASE_CLIENT=nvim` in sase-nvim's environment for every `sase` subprocess it spawns, and `SASE_CLIENT=telegram` in sase-telegram's. Only add the variable to the child env; never overwrite an existing agent marker. Add one test per repo that asserts the spawned env carries the value. docs/reference/environment-variables.md in sase already documents SASE_CLIENT.


This was proposed by Footprint closeout phase sase-1p1.13 (PROPOSED FOLLOW-UP #2), as the plan required. The change lives in the linked sase-nvim and sase-telegram repos, which epic sase-1p1 never touched; its scope was the sase recorder that reads SASE_CLIENT.

## Lineage

```mermaid
flowchart TD
    n0["sase-1p7: Set SASE_CLIENT in sase-nvim and sase-telegram so Footprint records editor and chat hits [ready]"]
```

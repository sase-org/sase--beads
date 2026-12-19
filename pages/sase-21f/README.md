# Bead: sase-21f — bob-cli: add idempotent command to install or ensure the Agents Dash page (dash\_agents.md)

[Bead Pages](../README.md) / sase-21f

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 09:21:13 EST

## Description

Proposed by phase sase-1yx.9 (rollout-4, note #4). Creating the standalone Agents Dash page (`dash_agents.md` with `parent: "[[dash]]"` and a `bob-agents` block) required a one-off harness instead of a permanent guarded CLI verb.

---

\## Feature proposal

Add a permanent, idempotent, create-only `bob agents` subcommand (respecting the writer pin, vault lock, and no-overwrite semantics) to install or verify the standalone Agents Dash page (`dash_agents.md`).

Rollout-4 was an operational go-live phase and did not make permanent CLI additions to `bob-cli`.

## Lineage

```mermaid
flowchart TD
    n0["sase-21f: bob-cli: add idempotent command to install or ensure the Agents Dash page (dash_agents.md) [open]"]
```

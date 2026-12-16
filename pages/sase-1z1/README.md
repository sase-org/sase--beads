# Bead: sase-1z1 — Aggregate the commit-expectation no-commit chip on collapsed clan container rows

[Bead Pages](../README.md) / sase-1z1

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** small
**Created:** 2026-12-15 20:16:18 EST

## Description

\## Feature proposal

Collapsed clan container rows on the Agents tab do not aggregate the commit-expectation
chip (the amber/dim `⊘` no-commit chip added by epic sase-1yu). A member's chip shows only
once the clan is expanded, so a collapsed clan can hide an unexplained or blocked coder.
Proposal: give the clan container a compact loud count (for example `⊘2`) when any
member's settled commit-expectation record is loud, reading the same
`commit_expectation_status.json` records the member chip uses
(`src/sase/ace/tui/models/agent_commit_expectation.py`,
`src/sase/ace/tui/widgets/_agent_list_render_agent_status.py`). Keep it free of
per-repaint I/O (sase/memory/tui.md) and update the visual snapshots.

Proposed by phase bead sase-1yu.4 (note #3), epic sase-1yu.


Epic sase-1yu's plan specified a per-row chip and a prompt-panel detail line, not
clan-level aggregation. Whether collapsed clans hide unexplained coders often enough to
need it should come from post-land usage, not from the epic.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z1: Aggregate the commit-expectation no-commit chip on collapsed clan container rows [open]"]
```

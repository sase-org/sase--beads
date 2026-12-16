# Bead: sase-1z2 — Add a -j/--json mode to sase agent show, including the commit\_expectation block

[Bead Pages](../README.md) / sase-1z2

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yu.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.land/README.md) · **Size:** medium
**Created:** 2026-12-15 20:16:29 EST

## Description

\## Feature proposal

Add a `-j/--json` mode to `sase agent show`. Epic sase-1yu's notify-and-records phase was
asked to add a commit-expectation line to "the text and JSON output of `sase agent show`",
but the command has no JSON output at all, so only the text `Commit expectation:` line
landed (`src/sase/agents/cli_show.py`). `sase final status` already has a top-level
`commit_expectation` JSON block built by
`sase.finalizers.commit_expectation_surfaces.commit_expectation_json`. A JSON mode for
`sase agent show` should cover the fields the text view prints and include that block.
Read sase/memory/cli_rules.md first.

Proposed by phase bead sase-1yu.5 (note #2), epic sase-1yu.


A whole JSON output mode for `sase agent show` is a new CLI surface well beyond epic
sase-1yu's one-line commit-expectation addition. The epic delivered the text line and the
JSON block on `sase final status`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1z2: Add a -j/--json mode to sase agent show, including the commit_expectation block [open]"]
```

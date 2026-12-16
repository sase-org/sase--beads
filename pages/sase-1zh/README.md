# Bead: sase-1zh — just check's escalated full-suite lane can run on one worker token for hours under host load

[Bead Pages](../README.md) / sase-1zh

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) · **Size:** large
**Created:** 2026-12-16 10:21:18 EST

## Description

\## Bug

- **Location:** `tools/run_pytest scoped -> governed full test lane (suite-gate worker-token grant)`

ToolRun 7f287f1966cfb813e265a9d3dd7b1527 (`just check`, athena, 2026-12-15, load1 about 40; phase sase-1yx.2.1.5 of epic sase-1yx.2.1, PROPOSED FOLLOW-UP note #2):

- The change touched the Justfile and tests/_test_selection_manifest.py.
- Selection printed `test selection escalated to the full suite (rules: core-identity-changed, justfile, selection-tooling); 6158 test files in scope`, then `escalating to the governed full test lane`.
- The lane ran on a single xdist worker (only `[gw0]` appears). The suite-gate reclaim line names `1 token, max-hold`.
- `test (scoped)` took 260m 50s, and the whole check took 273m. The same suite at `-n 14` takes about 70m.

Every Justfile or selection-tooling edit fires these broadening rules. So any phase touching them gets an escalated full lane that, under host load, can be granted one worker token and run serially for hours.

Inspect: `sase tool show 7f287f1966cfb813e265a9d3dd7b1527 -l`, plus tools/run_pytest (scoped → governed full lane) and the suite-gate worker-token grant and width policy.


Phase agents that edit the Justfile or selection tooling cannot get a finished `just check` within one provider turn (ceiling 4h). Their verification ends incomplete or blocks the turn, and the run holds a suite-gate token for hours.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zh: just check's escalated full-suite lane can run on one worker token for hours under host load [open]"]
```

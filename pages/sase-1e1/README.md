# Bead: sase-1e1 — Four non-visual facades lack \_\_test\_\_ = False so their tests run twice

[Bead Pages](../README.md) / sase-1e1

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0uw](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0uw.md) · **Size:** small
**Created:** 2026-10-01 13:30:59 EDT

## Description

\## Bug

- **Location:** `tests/ace/tui/test_artifacts_beads_rendering.py, tests/ace/tui/test_kill_and_edit_launch_barrier.py, tests/ace/tui/test_tribe_panel_flicker.py, tests/test_agent_model_bundle.py`

Run pytest --collect-only on any of the four facades and count: each split test is collected twice. Only add __test__ = False after verifying the facade is not the sole collection point for _-prefixed split modules.

Doubled test collection wastes time and risks duplicate-path errors of the kind fixed in the four visual facades.

## Lineage

```mermaid
flowchart TD
    n0["sase-1e1: Four non-visual facades lack __test__ = False so their tests run twice [ready]"]
```

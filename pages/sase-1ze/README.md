# Bead: sase-1ze — test\_ctrl\_g\_minus\_adds\_bottom\_pane\_from\_insert flakes in Master Gate: added pane gets '+home ' instead of '#git:home '

[Bead Pages](../README.md) / sase-1ze

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6x.cld](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6x.cld/README.md) · **Size:** large
**Created:** 2026-12-16 09:05:40 EST

## Description

Unowned intermittent Master Gate failure found while measuring which failures keep master red.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_prompt_stack_keymaps_add_pane.py::test_ctrl_g_minus_adds_bottom_pane_from_insert`
- **Repro:** `just test (Master Gate sharded fast suite, Python 3.12)`

Failed in 3 of the last 10 failed Master Gate runs on master (all on Python 3.12 hosted runners):

- run 49706140097 (157dfd2a52, 2026-12-16 02:59Z)
- run 49705745724 (62abb2c00a, 2026-12-16 02:56Z)
- run 49689473197 (7de14e31af, 2026-12-16 01:05Z)

It passed on the neighbouring SHAs in between (e.g. 38fca4606f, 93b59ce877, d98be1fec1), so it is not a per-SHA regression. Assertion:

    AssertionError: assert ['#git:home s...pt', '+home '] == ['#git:home s... '#git:home ']
    At index 1 diff: '+home ' != '#git:home '

The added bottom pane sometimes inherits the VCS tag as the new `+home` project-tag spelling instead of `#git:home`. That suggests order- or state-dependent project-tag rendering, plausibly project-catalog or config state leaking between tests in the same xdist worker since the multi-project-tag work (epic sase-1xx). The test file itself last changed 2026-10-03.

Locally on athena (Python 3.14), `pytest tests/ace/tui/widgets/test_prompt_stack_keymaps_add_pane.py -k ctrl_g_minus` passed (2 passed). Fail rate is about 30% of recent Master Gate runs. Not reproduced serially.

Once the deterministic Master Gate reds (sase-1yg, sase-1xs, sase-1xt) are fixed, this node becomes one of the remaining reasons the gate stays red.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ze: test_ctrl_g_minus_adds_bottom_pane_from_insert flakes in Master Gate: added pane gets '+home ' instead of '#git:home ' [open]"]
```

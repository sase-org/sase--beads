# Bead: sase-1f7 — test\_tribe\_and\_tab\_modal\_shows\_tab\_input times out under the parallel check lane

[Bead Pages](../README.md) / sase-1f7

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eu.land.md) · **Size:** large
**Created:** 2026-10-02 23:15:22 EDT

## Description

\## Flake report

- **Test:** `tests/test_agent_tab_moves.py::test_tribe_and_tab_modal_shows_tab_input`
- **Repro:** `just check (scoped lane, parallel; ToolRun 3ccd10a67fb5e631bc89d0d57213f95a)`

Proposed by phase sase-1eu.8 note #3 and relayed by sase-1eu.land. It failed in scoped check ToolRun 3ccd10a67fb5e631bc89d0d57213f95a (2026-10-02, high host load) with WaitForScreenTimeout. It passed serially both with and without the sase-1eu.8 changes, and again serially at master ba91bf93c1 (sase-1eu.land, 2026-10-03). The test was added by sase-1bc.11 (647e053e94). It is unrelated to the sase-1eu three-pane work.

## Lineage

```mermaid
flowchart TD
    n0["sase-1f7: test_tribe_and_tab_modal_shows_tab_input times out under the parallel check lane [ready]"]
```

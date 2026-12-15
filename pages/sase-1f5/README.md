# Bead: sase-1f5 — test\_modal\_bucket\_renders\_grouped\_headers\_with\_single\_spacer times out under the full parallel check

[Bead Pages](../README.md) / sase-1f5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eu.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eu.land.md) · **Size:** large
**Created:** 2026-10-02 23:14:53 EDT

## Description

\## Flake report

- **Test:** `tests/test_alias_history_modal.py::test_modal_bucket_renders_grouped_headers_with_single_spacer`
- **Repro:** `just check under full parallel load (ToolRun 40273fef0363a073f4b6a66931adee00)`

Proposed by phase sase-1eu.5 note #2 and relayed by sase-1eu.land. It failed once in the 56-minute full just check ToolRun 40273fef0363a073f4b6a66931adee00 (2026-10-02) with textual.pilot.WaitForScreenTimeout ('Timed out while waiting for widgets to process pending messages'). It passed serially on the same tree, and again serially at master ba91bf93c1 (sase-1eu.land, 2026-10-03). Fail rate: 1 of 1 loaded full runs observed; 0 of 2 serial runs. The test was added by sase-n8.6 (bc529f11f5). It is unrelated to the sase-1eu three-pane work.

## Lineage

```mermaid
flowchart TD
    n0["sase-1f5: test_modal_bucket_renders_grouped_headers_with_single_spacer times out under the full parallel check [ready]"]
```

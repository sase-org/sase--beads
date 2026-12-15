# Bead: sase-ep — Stabilize plugin action modal scroll test under full-suite load

[Bead Pages](../README.md) / sase-ep

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sp](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sp.md) · **Size:** small
**Created:** 2026-08-03 09:01:33 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Description

During unrelated coder-alias verification on 2026-08-03, full just check failed tests/ace/tui/test_plugin_action_confirm_modal.py::test_plugin_action_modal_scrolls_overflowing_preview, but the same node passed in the immediate focused rerun. This looks like full-suite/xdist timing or layout-state sensitivity in the overflowing preview scroll assertion, not a deterministic regression in the alias changes. Reproduce under suite load, determine whether the modal interaction or test wait condition owns the flake, and make it deterministic while preserving coverage that overflowing plugin action previews scroll correctly.

## Lineage

```mermaid
flowchart TD
    n0["sase-ep: Stabilize plugin action modal scroll test under full-suite load [closed]"]
```

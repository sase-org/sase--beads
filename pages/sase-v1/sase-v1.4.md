# Bead: sase-v1.4 — Take per-project disk I/O off the prompt completion keystroke path

[Bead Pages](../README.md) / [sase-v1](README.md) / sase-v1.4

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fe.md) · **Assignee:** `sase-v1.4` · **Size:** medium
**Created:** 2026-08-28 08:55:46 EDT · **Closed:** 2026-08-28 09:04:15 EDT
**Plan:** [202608/tui\_freeze\_regression.md](https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_regression.md)

## Description

prompt_completion: cache project workflow-type and changespec-name lookups across calls and keep the debounced soft-completion timer callback free of synchronous per-project file reads.

## Dependencies

- **Blocks:** [sase-v1.6](sase-v1.6.md) ✓ · ⧖ 2026-08-28

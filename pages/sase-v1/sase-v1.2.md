# Bead: sase-v1.2 — Gate the countdown tick on prompt typing, not just j/k

[Bead Pages](../README.md) / [sase-v1](README.md) / sase-v1.2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fe.md) · **Assignee:** `sase-v1.2` · **Size:** small
**Created:** 2026-08-28 08:55:45 EDT · **Closed:** 2026-08-28 09:04:15 EDT
**Plan:** [202608/tui\_freeze\_regression.md](https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_regression.md)

## Description

countdown_gate: extend the activity gate so the one-second countdown tick defers its Agents-tab repaint work while the user is typing in the prompt input, matching the documented tui_perf activity-gate rule.

## Dependencies

- **Blocks:** [sase-v1.6](sase-v1.6.md) ✓ · ⧖ 2026-08-28

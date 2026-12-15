# Bead: sase-v1.1 — Stop the prompt panel double-render and cache its section anchors

[Bead Pages](../README.md) / [sase-v1](README.md) / sase-v1.1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0fe](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0fe.md) · **Assignee:** `sase-v1.1` · **Size:** medium
**Created:** 2026-08-28 08:55:44 EDT · **Closed:** 2026-08-28 09:04:15 EDT
**Plan:** [202608/tui\_freeze\_regression.md](https://github.com/sase-org/sase--plans/blob/main/202608/tui_freeze_regression.md)

## Description

section_visual: memoize prompt-panel section anchors per (generation, width) and stop SectionTrackingVisual.get_height from running a second full Rich console render on every measurement pass.

## Dependencies

- **Blocks:** [sase-v1.6](sase-v1.6.md) ✓ · ⧖ 2026-08-28

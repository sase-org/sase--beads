# Bead: sase-ap.6 — Preserve clan membership across the runner code refresh

[Bead Pages](../README.md) / [sase-ap](README.md) / sase-ap.6

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-ap.6` · **Size:** small
**Created:** 2026-07-29 08:28:08 EDT · **Closed:** 2026-07-29 08:35:28 EDT
**Plan:** [202607/agent\_id\_reference\_syntax.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_id_reference_syntax.md)

## Description

clanenv: stop the launcher-supplied clan payload from being lost when a waiting runner re-execs for a code refresh, which is the trigger that turned the drifting template into a hard failure.

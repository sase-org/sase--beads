# Bead: sase-ch — Regenerate stale sase\_beads provider skills

[Bead Pages](../README.md) / sase-ch

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 11:50:13 EDT · **Closed:** 2026-08-01 07:18:03 EDT

## Description

Discovered while running just check after splitting tests/ace/tui/widgets/test_agent_deltas.py. SASE validation fails at init skills --check because five generated sase_beads provider files in the chezmoi source need overwriting (Antigravity, Claude, Codex, OpenCode, and Qwen; each reports +6/-4). Regenerate the provider skill files and verify sase validate passes.

## Notes

[2026-08-01T11:18:03Z · qv] Closed during open task-bead audit on master d462e97bb. This is the same five-provider sase_beads generated-skill drift report covered by already closed sase-cm. Current sase validate is green, including init skills --check, so no distinct work remains here.

## Lineage

```mermaid
flowchart TD
    n0["sase-ch: Regenerate stale sase_beads provider skills [closed]"]
```

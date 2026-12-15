# Bead: sase-6u.4 — Docs, help sync, and end-to-end fold exercises

[Bead Pages](../README.md) / [sase-6u](README.md) / sase-6u.4

**Status:** ✓ closed · **Resolution:** (unrecorded) · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com` · **Assignee:** `sase-6u.4`
**Created:** 2026-07-18 13:46:52 EDT
**Plan:** [202607/agent\_panel\_folding\_clan\_summary.md](https://github.com/sase-org/sase--plans/blob/main/202607/agent_panel_folding_clan_summary.md)

## Description

'Docs, help sync, and end-to-end fold exercises' section: update user docs and the help popup, run end-to-end clan fold exercises against a real launched clan, and verify performance targets and visual goldens.

## Notes

[2026-07-18T20:34:50Z · bryanbugyi34@gmail.com] COMMIT: 25b37cf3f

[2026-07-30T22:04:21Z · bryanbugyi34@gmail.com] [2026-07-18T20:33:26Z · bryanbugyi34@gmail.com] (restored 2026-07-30) Updated docs/agent_families.md with clan summary fold levels, section controls, navigation, fold indicators, loading behavior, and uppercase-Z zoom. Verified help/keymap sync plus exact epic/swarm level 1-3 visual tests (119 focused tests passed). Launched and exercised real two-member clan sase-6u4-fold-exercise: zz all levels, zZ back, Ctrl+J/Ctrl+K sections, za/zA overrides, Z zoom, and ChangeSpec fold isolation. Real-terminal j/k paint p95: L1 12.37 ms, L2 13.89 ms, L3 14.36 ms; model p95 under 0.14 ms; zero new stall records. Strict docs build passed. Isolated freeze soak passed. Final just check passed with the local renderer-drift tolerance and the separately-green soak excluded from its parallel run.

## Dependencies

- **Depends on:** [sase-6u.3](sase-6u.3.md) ✓ · ⧖ 2026-07-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-6u.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-6u.4/README.md) | [sase-6u.4](sase-6u.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`bf61e8a`](https://github.com/sase-org/sase/commit/bf61e8acc5403fd3b418606eb368793d9228bd7b) | docs: document clan summary folding (sase-6u.4) | [sase-6u.4](sase-6u.4.md) | 2026-07-18 16:34:58 EDT |

# Bead: sase-qv.8 — Finish monitor-status landing integration

[Bead Pages](../README.md) / [sase-qv](README.md) / sase-qv.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qv.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-qv.land.md) · **Assignee:** `sase-qv.8.land`
**Created:** 2026-08-19 16:11:11 EDT · **Closed:** 2026-08-19 18:39:16 EDT
**Plan:** [202608/qv\_remaining.md](https://github.com/sase-org/sase--plans/blob/main/202608/qv_remaining.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/qv_remaining.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/qv_remaining.md

<!-- sase:links:end -->

## Description

Dismissed monitors with a custom stop label resolve waits from the bundle's recorded pair, and the family-conversation monitor PNG matches the pair-accent rendering this epic already shipped.

## Notes

[2026-08-19T22:39:16Z · sase-qv.8.land_2] VERIFIED (step 1). Both child phases are closed and the claimed work is on master.

sase-qv.8.1 (3df34525c): src/sase/core/dismissed_agent_completion.py::_archived_outcome_from_bundle now classifies dismissed-bundle monitor outcomes from the recorded monitor_stop_status via clamp_monitor_status_or_default (default MONITORED), compared case-insensitively after strip+upper. Known-status table still wins first; non-string status still fail-closes. Unrecorded custom labels (SLEPT with no pair) and mismatched pairs (SLEPT vs recorded TESTED) return None. tests/test_dismissed_agent_completion.py covers the five monitor_state cases for both default MONITORED (no pair) and recorded TESTED, plus mixed-case tested/TESTED, plus the two fail-closed cases. Re-ran tests/test_dismissed_agent_completion.py + tests/completion/test_snapshot.py at HEAD 9ca7fe19c: 39 passed. Completion spec sase monitor start description_digest remains 076adb65014057c7.

sase-qv.8.2 (5df623a97): regenerated tests/ace/tui/visual/snapshots/png/agents_family_conversation_monitor_120x40.png. Inspected the golden: family container shows pair-accent (MONITORED ✓) on visual-family-root, prompt-panel MONITOR section shows MONITORING → MONITORED. just test-visual of test_family_conversation_monitor_phase_png_snapshot and test_settled_monitor_lane_badge_png_snapshot: 2 passed in 9.28s. Phase left the required note on open task sase-q1; close remains an owner decision.

Notes on both children were addressed (wait-resolution tests, PNG regen, completion-spec confirm, later-surface audit, sase-q1 note). 8.1/8.2 commit messages also claimed Justfile --epic-symbol re-keys for closed sase-qx.5 / sase-r1.5, but those files were not in either stitch; sase-r0.8 (aa5249d36) did re-key them, and current Justfile has no sase-qv.8 (or sase-qx / sase-r1) --epic-symbol lines.

INTEGRATED (step 2). Commits since 3df34525c excluding this epic's stitches: ae87b1849 (Claude weekly-limit auto-disable), aa5249d36 (tmux-agent / Launch Control snapshots), 74952dd1a (Update panel PNG goldens), 9ca7fe19c (alias-pool last-resort tails). Grepped those trees plus later surfaces (tmux Agent, Launch Control, Update panel, Logs, Memory, filter-bar) for StartMonitorRequest / start_monitor / monitor_status_presentation and hard-coded MONITORING/MONITORED in src/: production literals remain only the contract defaults in monitor_status.py and the MONITORED fallback in status_buckets._TERMINAL_STATUSES (monitor rows still bucket via monitor_state_bucket). None of those later surfaces render a monitor status token; no wiring. Plugin-repo re-grep not required (no later plugin commits in this audit).

sase bead epic-symbols sase-qv.8: none.

FOLLOW-UPS from child notes:
- sase-qv.8.1 flake test_real_zsh_zcompile_and_registration: exact duplicate of ready task sase-p9. +1 recorded (now +4) with this epic's independent evidence. No new task.
- sase-qv.8.1 Justfile re-key of sase-qx.5 / sase-r1.5 leftovers: declined as a new task. Those re-keys were not this epic's stitches; current Justfile has no leftover --epic-symbol for those beads. Consuming or dropping unused public symbols remains sase-qx / sase-r1 land-agent work.
- sase-qv.8.2 just check-full cost-budget gate: exact duplicate of in-progress task sase-j0. +1 recorded (now +25) with recording 20260819T220310Z-3235935.json. No new task.

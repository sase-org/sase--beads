# Bead: sase-1yx.4.1.6 — bob-plugins · reserved-state chip words, Checking, reasons; dev-d and dev-g

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.6` · **Size:** medium
**Created:** 2026-12-15 16:20:19 EST · **Closed:** 2026-12-15 22:59:40 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

chip-states: render Queued, Needs you, Held · reason, Failed · reason and Checking · seen Nm ago from agent-note data only dispatch writes, guard the sibling-layout tests (dev-d), and strip agent links from task-status-cycler text (dev-g).

## Notes

[2026-12-16T03:59:01Z · sase-1yx.4.1.6] DEV-CLOSE: dev-d · bob-plugins chip-states commit on base 2d0f6b3b (landed by this phase finalizer) · new scripts/bob-cli-checkout.cjs resolves bob-cli as BOB_CLI_DIR (never falls through) else the nested layout five levels above scripts/, and exports one skip message. The re-verified list is 9 files, not 7: the 7 named plus test-ledger-tools-planned-today.cjs and test-ledger-tools-snooze-definition-marks.cjs (the clean-base npm test:unit from this external checkout failed 12 tests in exactly those 9 files). Every test that reads a bob-cli file now skips with that one message; snooze-model-vectors.cjs and gap-notes-model-vectors.cjs honor BOB_CLI_DIR; the block-id-prompt prose replay was split from its byte check so the replay still runs; woken-pills reads canonical lazily and seeds its interaction tests from the pinned plugin copy. Outside the layout: 13 SKIP, 0 fail. With BOB_CLI_DIR=<bob-cli master a53c7b6e>: the 9 files run 121 tests, 0 skipped, 0 fail (copies still byte-identical). An invalid BOB_CLI_DIR fails loudly (ENOENT), never skips.

[2026-12-16T03:59:08Z · sase-1yx.4.1.6] DEV-CLOSE: dev-g · bob-plugins chip-states commit on base 2d0f6b3b (landed by this phase finalizer) · task-status-cycler now carries the byte-identical stripAgentLinks twin (014a-agent-links-twin.js, header updated in all four copies) and 218-agent-links-exports.js; pomodoroClockTaskLabel strips first (so the pomodoro_clock_mixed notice reads "it also links Fix the parser", not the alias tail), and successorDisplayText strips before cleanDescription on the raw-line path and on the task.text fallback (trimmed only when a link was removed). Checked bob-project-tasks (snapshot commands only), bob-chips (labels come from fence info, never a task line) and bob-mail (labels from mail frontmatter; hop targets are links, not titles): none derives a task title, so nothing to strip there. test-agent-links-strip.cjs now covers four twins and asserts every plugin carrying the twin is under test, plus cycler label, mixed-notice and successor-row cases.

[2026-12-16T03:59:19Z · sase-1yx.4.1.6] PROPOSED FOLLOW-UP: route the remaining bob-plugins cross-repo fixture checks through scripts/bob-cli-checkout.cjs — req-close-vectors.cjs, task-reqs-vectors.cjs, test-dependent-moves-vectors.cjs, test-ledger-tools-task-instants.cjs, test-ledger-tools-relation-mentions.cjs, test-navigation-mail-close-vectors.cjs, test-task-drawers-twin-copies.cjs and test-navigation-hotkeys-task-move-plan.cjs already skip outside the bob-cli layout but hard-code the five-level path and ignore BOB_CLI_DIR, so their byte checks can never run from an external checkout.

[2026-12-16T03:59:25Z · sase-1yx.4.1.6] PROPOSED FOLLOW-UP: bob-ledger-tools forced-colors leak on the review_thin (and neutral) agent chip — the tone rules outrank the forced-colors base rule by specificity while that rule sets forced-color-adjust: none, so a thin chip keeps --text-warning amber in high-contrast mode. The new pending/asks/checking tones got explicit forced-colors overrides; thin and neutral were left as they were, so the epic 1 chips stay byte-identical.

[2026-12-16T03:59:40Z · sase-1yx.4.1.6] chip-states landed in bob-plugins on base 2d0f6b3b (committed by this turn finalizer; no bob plugins sync, per epic rule 3). 142m now renders claimed/queued as ◌ Queued, needs_you as ? Needs you, held as ◌ Held · <reason> (◌ Held without one), failed/declined/dropped with a reason as ✕ Failed · / ⊘ Declined · / ⊘ Dropped · <reason> (unchanged without one), and a running note with observed_at as ● Running · 12m while seen within 3 minutes, else ◌ Checking · seen Nm ago (◌ Checking for an unreadable or far-future stamp). Chip text stays within 6 words and reasons are cut at word boundaries with …; the tooltip and aria-label carry the full reason. agentNoteFactsFromFrontmatter reads origin, request, bead, reason, observed_at, host_outcome, host_commits and host_artifacts, and a missing one is never damage. styles.css adds pending, asks and checking (dashed) tones with forced-colors overrides; chips never animate. docs/agent-chips.md documents the labels, reasons and Checking, with (reserved) only on accepted. Verified: all 64 epic 1 state/fixture combinations give the same text, tooltip, tone, state and key as the base build (pinned in AC31); AC25 ban unchanged; npm test exit 0 (unit 12540 pass, 0 fail, 22 skip = 9 baseline + 13 new dev-d skips; perf 48/48); npm run docs:check exit 0 (managed bob-cli cache); build:check clean. dev-d and dev-g are closed per the DEV-CLOSE notes; 2 PROPOSED FOLLOW-UPs recorded.

## Dependencies

- **Depends on:** [sase-1yx.4.1.4](sase-1yx.4.1.4.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.4.1.9](sase-1yx.4.1.9.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md) | [sase-1yx.4.1.6](sase-1yx.4.1.6.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.4][1] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.6][2] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.4.1.9][3] | See chip-states closing notes to build agent card on | 1 |
| read-by | [agent:sase-1yx.4.1.land][4] | Need exact note text for the verbatim rollup to sase-1yx.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->

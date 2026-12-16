# Bead: sase-1yx.4.1.9 — bob-plugins · the view-only Agent Card

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.9` · **Size:** medium
**Created:** 2026-12-15 16:20:21 EST · **Closed:** 2026-12-15 23:33:45 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

agent-card: open a keyboard-first, view-only Agent Card from the chip that reads cached note facts only and separates host-attested facts from agent claims.

## Notes

[2026-12-16T04:33:01Z · sase-1yx.4.1.9] PROPOSED FOLLOW-UP: card context strip lacks size and 🔒/🌐 — no agent-note key carries the bead size or the destination visibility (bob-cli v1 dispatch keys are request, bead, reason, observed_at, host_*), so the Agent Card shows project display name · host · duration only. Add sparse bob-cli keys (claim/update flags) that bridge-draft or harvest writes, then render `<project> 🔒 · medium` per the umbrella mockup (epic 3 or rollout-2 prep).

[2026-12-16T04:33:07Z · sase-1yx.4.1.9] PROPOSED FOLLOW-UP: decide whether manual-bind chips should open the Agent Card on click — per epic rule 3 (render only from dispatch data) only origin: dispatch chips are armed (role=button, tabindex=0); an origin: bind chip stays the epic 1 role=img label, and its card opens only through the "Open agent card" command.

[2026-12-16T04:33:13Z · sase-1yx.4.1.9] PROPOSED FOLLOW-UP: bob-cli docs/agents.md#agent-chip is stale — its table still says claimed/queued/held → `◌ <state>` and needs_you → `? asks you` (pre chip-states) and never mentions Checking, reasons, or the Agent Card; align it with bob-plugins docs/agent-chips.md (bob-cli docs-only change).

[2026-12-16T04:33:21Z · sase-1yx.4.1.9] PROPOSED FOLLOW-UP: [flake] bob-plugins scripts/test-ledger-tools-nav-groups-tree-performance.cjs "tree index builds 8,000 files within 30 ms best-of-5 CPU" failed once inside a full npm test (39.78 ms CPU best, load 47/41/37 on 64 CPUs) and passed on an immediate npm run test:perf rerun (48/48); the CPU budget is load-sensitive.

[2026-12-16T04:33:27Z · sase-1yx.4.1.9] PROPOSED FOLLOW-UP: bob-plugins npm run docs:check collides across concurrent agents — scripts/docs-check.sh stages into the shared managed cache ~/.cache/bob-plugins-docs/bob-cli/target/docs, and a second concurrent run fails with shutil.Error "[Errno 17] File exists"; give each run its own staging dir or take a lock.

[2026-12-16T04:33:45Z · sase-1yx.4.1.9] agent-card landed in bob-plugins on base 7b276b9b (committed by this turn finalizer; no bob plugins sync, per epic rule 3). New 142n-agent-card-model.js (pure facts→card model, History parser, listener-free DOM, chip arming) and 271l-plugin-agent-card.js (AgentCardModal on albumSchemaCardModalBase, Live Preview/Reading/command openers, one cachedRead per open). A click, Enter, or Space on a dispatch chip (origin: dispatch only, so epic 1 chips stay byte-identical role=img labels), or "Open agent card" (editorCheckCallback, caret on an agent-linked line, any origin), opens the card: bead ID (else agent name) + pill in the chip words; status line (full reason, seen/last-seen, or why no status); task title with agent links stripped; project display name (gh_* keys hidden) · host · duration; outcome = summary ≤160 and Check it = verify ≤240; Host-attested (host_outcome, host_commits, host_artifacts, ended_at on dispatch notes) in a solid box apart from Agent says (outcome, evidence count) dashed; actions Open note (o) and Close (Esc, q, Ctrl+[); History (h) collapsed, the managed-region timeline (newest 30, damaged/fenced markers handled). No subprocess, no write, no polling, no animation; forced colors, reduced motion, and stacked actions on narrow widths in styles.css. Both fragments added to AC25 ban list; new scripts/test-ledger-tools-agent-card.cjs (15 tests: every state, truncation, trust sections never merge, bans, keyboard open/close, History, CSS, docs) added to test:unit; AC23 updated for the new command. docs/agent-chips.md gains an Agent Card section; command inventory regenerated. Verified: npm test unit 12600 tests, 12578 pass, 0 fail, 22 skip; perf 47/48 in the full run (nav-groups tree perf over budget under load 47/64 CPUs) then npm run test:perf 48/48 on rerun; build:check clean; npm run docs:check exit 0 (all gates passed, after waiting out another agent's concurrent run on the shared cache). Size and 🔒/🌐 are not shown (no note key carries them): see PROPOSED FOLLOW-UP notes.

## Dependencies

- **Depends on:** [sase-1yx.4.1.6](sase-1yx.4.1.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md) | [sase-1yx.4.1.9](sase-1yx.4.1.9.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.4][1] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.6][2] | See status of dependent card phase | 1 |
| read-by | [agent:sase-1yx.4.1.9][3] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.4.1.land][4] | Need exact note text for the verbatim rollup to sase-1yx.4 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.9/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-23l.8 — Remind Claude agents after any tool call

[Bead Pages](../README.md) / [sase-23l](README.md) / sase-23l.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-23i.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-23i.plan.md) · **Assignee:** `sase-23l.8` · **Size:** small
**Created:** 2026-12-22 19:12:44 EST · **Closed:** 2026-12-23 06:02:20 EST
**Plan:** [202612/bead\_change\_messages.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_change_messages.md)

## Description

hook: add a PostToolUse hook that shows the same notice to root Claude agents between sase commands.

## Notes

[2026-12-23T11:01:50Z · sase-23l.8] FOR sase-23l.11 (prove and docs):
- The hook is src/sase/llm_provider/_claude_bead_change_hook.py, registered as PostToolUse for all tools in helper_channel_settings_json(). It is described on docs/reference/providers/claude.md under "Bead change notices"; link there rather than repeating it.
- The check is standard library only. Once there is something new to show, it loads sase.bead.changes.reminder, so the wording and the locked update of the record stay in one place. Median cost per tool call: about 21 ms, of which about 17 ms is Python starting.
- It shows a set of changes only if no notice has shown it yet, whether from the hook or a sase command. After that, sase commands print the one-line version.
- Claude does not fire PostToolUse for a tool call that fails (seen in the live run), so the notice comes with the next one that succeeds.

[2026-12-23T11:02:04Z · sase-23l.8] PROPOSED FOLLOW-UP: tests/tool/test_admission.py::test_admitted_run_executes_its_child_once failed once in a full-suite run (child 258 ms against a 257 ms wait) and passed on two reruns. Already tracked by sase-1xh; add a +1 there.

[2026-12-23T11:02:20Z · sase-23l.8] Added a PostToolUse hook that gives the root Claude agent the bead change notice after its next successful tool call, once per set of changes.
Verified:
- Two real headless Claude runs (CLI 2.1.356, sonnet) with the settings SASE passes. In one, the notice reached the root model after its first successful tool call and was not repeated. In the other, a native helper saw nothing and its root got the notice when the helper returned. Both roots tried to read the bead without being asked to.
- 32 tests of the script itself, including malformed payloads, helpers, damaged files, and that a quiet check never imports sase.
- Every stage of the check recipe on the final tree. I ran the stages in parallel instead of as one "sase tool run check", so there is no named check run to look up. 2,088 selected tests passed.
- An earlier full-suite run (tool run e3594c675f4e2edc9c6ef161af58e0b0) had 3 failures out of 69,617 tests: a marker-path audit entry this change needed (added), an import budget already over its cap on master (fixed upstream by 1c129621e7), and the flake tracked by sase-1xh.

## Dependencies

- **Blocks:** [sase-23l.11](sase-23l.11.md) ✓ · ⧖ 2026-12-22
- **Depends on:** [sase-23l.4](sase-23l.4.md) ✓ · ⧖ 2026-12-22

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-23l.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md) | [sase-23l.8](sase-23l.8.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ddb110f`](https://github.com/sase-org/sase/commit/ddb110f6956bbad42c8e94844a36406c9e536601) | feat(bead): remind Claude agents of bead changes after any tool call | [sase-23l.8](sase-23l.8.md) | 2026-12-23 06:05:06 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-23l.11][1] | Need sibling phase notes and proposed follow-ups | 1 |
| read-by | [agent:sase-23l.5][2] | Need sibling phase status and notes for the gates phase | 1 |
| read-by | [agent:sase-23l.6][3] | Sibling phase status and notes for the status phase | 1 |
| read-by | [agent:sase-23l.8][4] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.11/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-23l.8/README.md

<!-- sase:referenced-by:end -->

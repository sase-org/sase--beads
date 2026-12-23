# Bead: sase-241.1.2 — Let Accept settle a run on an email task

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.2` · **Size:** medium
**Created:** 2026-12-23 12:56:17 EST · **Closed:** 2026-12-23 14:01:27 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

accept: In bob-cli, make `bob agents accept` settle runs on open and Done Gmail Tasks, and refuse when it would silently close an email subtask.

## Notes

[2026-12-23T19:01:27Z · sase-241.1.2] bob-cli: `bob agents accept` checks Done before the mail rule, so a Done Gmail Task takes the note-only path. An open Gmail Task has only its agent note accepted: no task file changes, JSON has task_changed false and task_left_open "gmail", and the text output says the email task is still open. An accept that would also close an embedded Gmail Task refuses with mail_close_confirmation_required (exit 2), names each such task, and writes nothing; closing it by hand and accepting again works. A repeat accept is a no-op and omits task_left_open. Recurring and Canceled refusals keep their place. Help, docs/agents.md (new #accept-email), json-outputs.md, mail-close-card.md and the generated CLI reference are updated. Verified: `sase tool run check` in bob-cli passed (run 2ffcf006ee74d6b79e0942ebbf065c17), `just docs-check` passed, and the 8 new accept tests pass (link on the line, in a child bullet, by bare note name; open and Done; repeat; crash; nested email subtask). The change is additive, so the commit needs no `!`.

## Dependencies

- **Blocks:** [sase-241.1.3](sase-241.1.3.md) ✓ · ⧖ 2026-12-23
- **Blocks:** [sase-241.1.6](sase-241.1.6.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.2/README.md) | [sase-241.1.2](sase-241.1.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.2][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-241.1.3][2] | What the previous phase landed | 1 |
| read-by | [agent:sase-241.1.4][3] | What the second phase delivered | 1 |
| read-by | [agent:sase-241.1.5][4] | See what earlier phases landed and noted | 1 |
| read-by | [agent:sase-241.1.6][5] | See what the dependency phase landed (accept results) | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.6/README.md

<!-- sase:referenced-by:end -->

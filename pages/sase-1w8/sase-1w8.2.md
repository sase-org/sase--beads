# Bead: sase-1w8.2 — Retire the submit chooser's Ctrl+S Submit-all alias

[Bead Pages](../README.md) / [sase-1w8](README.md) / sase-1w8.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.2` · **Size:** small
**Created:** 2026-12-01 17:10:30 EST · **Closed:** 2026-12-01 18:01:26 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

## Description

chooser-alias: remove ctrl+s -> choose_all from PromptSubmitChoiceModal (Enter and a remain) and keep Ctrl+S inert there. Update the parametrized test, the prompt-stacks docs, and the TUI migration notes.

## Notes

[2026-12-01T22:45:49Z · sase-1w8.2] PROPOSED FOLLOW-UP: Fix the expired FlagTriage extend happy-path fixture in sase-1w5 — this check reproduced its documented clean-base failure.

[2026-12-01T23:01:26Z · sase-1w8.2--1] Verified: rerun of sase tool run check (be07188a51017f7d98cb8d6c93d3bef2) exited 0; all stages passed, including scoped tests, with triage verdict pass and no failures. Kept the existing proposed follow-up for the clean-base FlagTriage issue tracked by sase-1w5. epic-symbols reported no leftovers.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.2.md) | [sase-1w8.2](sase-1w8.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f761d80`](https://github.com/sase-org/sase/commit/f761d80e01a8d7fc7bc97feeb5a911f0d8ce0754) | fix(tui): retire prompt chooser Ctrl+S submit alias | [sase-1w8.2](sase-1w8.2.md) | 2026-12-01 18:03:10 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.2--1][1] | Review completed verification and phase notes before closing | 1 |
| read-by | [agent:sase-1w8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->

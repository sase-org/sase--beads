# Bead: sase-241.1.1 — Block the Gmail connector in SASE's Claude agents

[Bead Pages](../README.md) / [sase-241.1](sase-241.1.md) / sase-241.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-241.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-241.plan.md) · **Assignee:** `sase-241.1.1` · **Size:** small
**Created:** 2026-12-23 12:56:17 EST · **Closed:** 2026-12-23 14:22:37 EST
**Plan:** [202612/gmail\_tasks\_for\_agents.md](https://github.com/sase-org/sase--plans/blob/main/202612/gmail_tasks_for_agents.md)

## Description

connector: In sase, add the claude.ai Gmail server to the Claude provider's denied tools, with launch-argument tests and the provider doc.

## Notes

[2026-12-23T19:22:29Z · sase-241.1.1] PROPOSED FOLLOW-UP: symvision lint fails in a workspace whose linked sase-bob checkout has not been opened — sase tool run check (de45618c1cfec18f846a9e369239bfc7) failed only lint (symvision), with five pragma errors in src/sase/agent/bead_binding.py and src/sase/bead/approved_launch.py, files this phase did not touch. Running `sase repo open sase-bob` cloned the missing checkout and just _lint-symvision then passed. Same symptom as open bead sase-20b; the lint could open the checkout itself or name that command in its error.

[2026-12-23T19:22:37Z · sase-241.1.1] Added mcp__claude_ai_Gmail to the Claude provider --disallowedTools; Docs, Calendar, and Drive stay allowed per blocked_connectors = gmail. The exact-set and exact-argv tests are updated, and the delivery test harness now asserts the entry on every captured launch (explicit, legacy, unsupported helper, materialization failure, interrupt, resume). Provider doc explains the block and the command example matches the code. Live claude -p probes: without the entry ToolSearch resolves the Gmail send tool; with it neither the root nor a native helper can, while Drive still resolves. No Gmail tool was called. sase tool run check de45618c1cfec18f846a9e369239bfc7: all stages passed, including the full-suite test lane and docs build, except lint (symvision), which failed because the linked sase-bob checkout was missing; after sase repo open sase-bob, just _lint-symvision passed on the same tree.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-241.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.1/README.md) | [sase-241.1.1](sase-241.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ef74425`](https://github.com/sase-org/sase/commit/ef744258fc9603596fa3a7faf65b30b022929524) | fix(claude): block the claude.ai Gmail connector in SASE agents | [sase-241.1.1](sase-241.1.1.md) | 2026-12-23 14:24:44 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-241.1.1][1] | Confirm the bead is unchanged after the long check | 2 |
| read-by | [agent:sase-241.1.4][2] | What the first phases delivered | 1 |
| read-by | [agent:sase-241.1.5][3] | See what earlier phases landed and noted | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.5/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-254.1.1 — A Bob machine can list its hostnames

[Bead Pages](../README.md) / [sase-254.1](sase-254.1.md) / sase-254.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-254.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-254.plan.md) · **Assignee:** `sase-254.1.1` · **Size:** medium
**Created:** 2026-12-26 15:08:00 EST · **Closed:** 2026-12-26 17:06:00 EST
**Plan:** [202612/mac\_bob\_machine.md](https://github.com/sase-org/sase--plans/blob/main/202612/mac_bob_machine.md)

## Description

hosts: let an agents.machines row in bob-cli list hostnames, use the row's name wherever Bob decides who owns a request, and prove it with sase-bob.

## Notes

[2026-12-26T22:05:32Z · sase-254.1.1] PROPOSED FOLLOW-UP: sase-bob tests/e2e/test_questions.py::test_a_question_closed_without_an_answer_fails_then_recovers fails in both variants on a clean tree — the agent note says ("running", None) where the test expects ("failed", "no answer"). Seen with an unmodified sase-bob checkout, current source sase, and the installed bob as well as this phase's debug bob.

[2026-12-26T22:05:40Z · sase-254.1.1] PROPOSED FOLLOW-UP: 13 sase-bob unit tests still fail on a clean tree with current source sase — 7 in tests/test_reactions.py ("task changed" where "changed" is expected, and others) and 6 in tests/test_macro_workflow.py ("already_bound"). They are the ones recorded in the notes of sase-24k.1.3 to sase-24k.1.6.

[2026-12-26T22:06:00Z · sase-254.1.1] bob-cli: agents.machines rows take hosts. One lookup (MachinesPin::name_of) turns a hostname into its row name in ownership, claims (dispatch_host), the note queue owner check, the sync marker, and the Keep labels. Empty, non-string, or shared hostnames make the list invalid. Memory: new decisions:machine-is-known-by-its-row, machine-owns-agent-request superseded in part, hosts in glossary:agent-machine. sase-bob: routing test with mac, an e2e case with HOSTNAME=Kellys-MacBook-Pro.local (claimed, launched, harvested; dispatch_host: mac, host keeps the real hostname), and docs; no source change. Verified on current origin heads: bob-cli full check and docs-check pass; the new e2e case and the crash suite pass with the debug bob from that tree. sase-bob lint passes, and the unit suite has only the 13 failures that a clean tree has too. The other harness-based e2e files (live updates, mail, linked tasks, privacy timing, heartbeats) pass except two question cases that also fail on a clean tree. The real-SASE e2e cases were not run. Note for switch_on: the agents.writer check in bob gkeep sync still compares the real hostname, which is fine while athena is the writer. bob-plugins reads agents.machines rows by key, so an extra hosts key does not break them.

## Dependencies

- **Blocks:** [sase-254.1.4](sase-254.1.4.md) ✓ · ⧖ 2026-12-26

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-254.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.1/README.md) | [sase-254.1.1](sase-254.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@5a97f65`](https://github.com/bobs-org/sase-bob/commit/5a97f654915d00c36dfae84e9faee80f78015222) | test(dispatch): run a task on a machine known by its hosts | [sase-254.1.1](sase-254.1.1.md) | 2026-12-26 17:07:16 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-254.1.1][1] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-254.1.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-254.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-254.1.land.md

<!-- sase:referenced-by:end -->

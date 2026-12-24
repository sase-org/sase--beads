# Bead: sase-24k.1.3 — Linked tasks with beads become bead links

[Bead Pages](../README.md) / [sase-24k.1](sase-24k.1.md) / sase-24k.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.sase-24k.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.sase-24k.plan.md) · **Assignee:** `sase-24k.1.3` · **Size:** medium
**Created:** 2026-12-24 10:22:04 EST · **Closed:** 2026-12-24 12:30:44 EST
**Plan:** [202612/bob\_task\_link\_mirroring.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_task_link_mirroring.md)

## Description

bead-links: in sase-bob, gather linked tasks, apply the privacy rule, and write bead links that work across projects and never replace an existing one.

## Notes

[2026-12-24T17:30:04Z · sase-24k.1.3] PROPOSED FOLLOW-UP: 14 sase-bob tests fail on the clean base commit f4851c6 (sase tool run check is red without this phase) — test_mirror_tooling.py::test_v11_adds_mirror_digest_defaulting_to_null still asserts SCHEMA_VERSION == 11 (it is 12); 7 in test_reactions.py expect "changed" / "destination not dispatchable" but get "task changed" / "store visibility unknown" (redo_rechecks_route, redo_holds_when_the_live_recipe_drifts x3, redo_recovered_bead x2, redo_never_binds_a_drafted_bead_whose_recipe_was_tampered); 6 in test_macro_workflow.py get "already_bound" or no recorded return. All reproduce with the agent environment stripped. Tested with sase from source and sase-core at the pinned 1f8ebdabce.

[2026-12-24T17:30:13Z · sase-24k.1.3] PROPOSED FOLLOW-UP: sase-bob tests need sase-research-artifacts but its dev install does not include it — without the plugin 5 research tests (2 in test_draft.py, 3 in test_reactions.py) fail because #research_swarm is unknown; they pass once it is installed in the venv. PyPI sase 0.18.1, which just install-venv picks, is also too old: it lacks sase.bead.approved_launch and every test errors.

[2026-12-24T17:30:20Z · sase-24k.1.3] PROPOSED FOLLOW-UP: a bead renamed at publication keeps its old ID inside the reasons of its Bob links — the reason text names both beads and is written before the push, so a relocated ID is stale there (the link target itself is not the reason text). Not tested; found by reading the code.

[2026-12-24T17:30:44Z · sase-24k.1.3] sase-bob now gathers a task's linked tasks (managed lines and inline links), finds their beads on any machine with one 'bob agents list' per pass, applies the privacy rule, and writes one SASE link per bead on draft, redo and claim; 'sase bob mirror' shows the same bead IDs. The old code passed bead:<id> to a lookup that takes a bare ID, so no Bob link was ever written. Verified: new tests build links with _draft_links and cover implemented by / superseded by both ways, hand-made links kept from either side, another project's bead, a redo with implements links, a private linked task on a public bead, and a failing list; the link writes run against a real sase bead store. A read-only run over real vault tasks with a debug bob found 8 bead links, e.g. sase-24k mentions bob-cli-15m. 'sase tool run check': ruff, format, mypy and coverage (91%) pass; 2524 tests pass and 14 fail, the same 14 that fail on the clean base commit f4851c6 (see PROPOSED FOLLOW-UP notes). just e2e was not run: the plan requires it from the section phase on. Docs, schema and the bob_sase.linked_tasks.enabled off switch are in place.

## Dependencies

- **Depends on:** [sase-24k.1.1](sase-24k.1.1.md) ✓ · ⧖ 2026-12-24
- **Blocks:** [sase-24k.1.4](sase-24k.1.4.md) ✓ · ⧖ 2026-12-24

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-24k.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.3/README.md) | [sase-24k.1.3](sase-24k.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@5f81937`](https://github.com/bobs-org/sase-bob/commit/5f819371ae0a0004d71e9ace596dfe8bd523954b) | feat(dispatch): link a bead to the beads of its task's linked tasks | [sase-24k.1.3](sase-24k.1.3.md) | 2026-12-24 12:31:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24k.1.3][1] | Check for changes to the phase before closing it | 2 |
| read-by | [agent:sase-24k.1.4][2] | Dependency phase: what landed for bead links | 1 |
| read-by | [agent:sase-24k.1.5][3] | Need prior phase outcome for snapshots phase | 1 |
| read-by | [agent:sase-24k.1.6][4] | Prior phase outcome for late-links phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-24k.1.6/README.md

<!-- sase:referenced-by:end -->

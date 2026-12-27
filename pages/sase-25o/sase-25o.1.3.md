# Bead: sase-25o.1.3 — Drop the prefix in the research\_swarm macro

[Bead Pages](../README.md) / [sase-25o.1](sase-25o.1.md) / sase-25o.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-25o.md) · **Assignee:** `sase-25o.1.3` · **Size:** small
**Created:** 2026-12-27 09:01:02 EST · **Closed:** 2026-12-27 14:11:11 EST
**Plan:** [202612/strip\_research\_clan\_prefix.md](https://github.com/sase-org/sase--plans/blob/main/202612/strip_research_clan_prefix.md)

## Description

flip: change the clan name in the `sase-research-artifacts` macro, update its file hook veto, docs and tests, then update sase's real-plugin test, docs and skill examples, and prove the renamed swarm end to end.

## Notes

[2026-12-27T19:10:46Z · sase-25o.1.3] PROPOSED FOLLOW-UP: tests/ace/tui/test_agent_archive_column_app.py::test_open_mounts_the_archive_column_without_a_flag flakes under load — _wait_for_rows hit its 10 s wait_for timeout in the escalated full lane of check run 095984307900c093129146eac4bcd5f2 (1 failed, 72051 passed). The file then passed 4 of 4 runs on the phase tree and 3 of 3 on the clean base tree. Triage names sase-1ky (same file area, Today-banner repaint) as a possible owner; that bead covers a different node.

[2026-12-27T19:10:52Z · sase-25o.1.3] For the land agent: (1) deploy the changed sase_var skill from the merged tree (sase skill init --force); this phase did not deploy it. (2) In a swarm, the linker reads agents["<clan>.audio"] by concrete name for bound and unbound swarms, because {@1} is replaced before any member starts; docs/macros.md in sase-research-artifacts now says so. (3) No sase-bob or sase-core change was needed.

[2026-12-27T19:11:11Z · sase-25o.1.3] research_swarm now names its clan after the bead (dots kept) or a bare auto name. sase-research-artifacts: macro, researcher veto !*.<suffix>, plan macro, docs and tests; sase: real-plugin test (accepts old and new plugin), docs, sase_var examples. End-to-end proof on the editable plugin with an isolated SASE_HOME: (1) dry run with image and plan: every name starts with the bead ID, one member binds it, no research. in %id/%clan/%wait/#fork; (2) captured spawn after real reservations: agent_clan_tribe=research on every member; (3) unbound swarm: bare auto name in directives and prose, second swarm gets a new one; (4) sase-bob decision on that metadata: only .plan binds, or only .final without a planner. Plugin check passed: run acd9f1a9fcbfd08d2d40821a2760f9fe. sase check run 095984307900c093129146eac4bcd5f2: all lint and docs stages and 72051 tests passed, 1 failed: a TUI archive-column wait timeout that passed 4 of 4 reruns here and 3 of 3 on the clean base (noted as follow-up).

## Dependencies

- **Depends on:** [sase-25o.1.1](sase-25o.1.1.md) ✓ · ⧖ 2026-12-27
- **Depends on:** [sase-25o.1.2](sase-25o.1.2.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-25o.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.3/README.md) | [sase-25o.1.3](sase-25o.1.3.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`314a642`](https://github.com/sase-org/sase/commit/314a642d83d7a2948a15c458220be87be8a093cd) | docs(research): describe swarms that are named after their bead | [sase-25o.1.3](sase-25o.1.3.md) | 2026-12-27 14:12:53 EST |
| sase-research-artifacts | [`sase-research-artifacts@53857e6`](https://github.com/sase-org/sase-research-artifacts/commit/53857e6330bdfeffd8ccd77ad3dd3c0e9449c34c) | feat(research-swarm): name swarms after their bead, without the research. prefix | [sase-25o.1.3](sase-25o.1.3.md) | 2026-12-27 14:13:37 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-25o.1.3][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.3/README.md

<!-- sase:referenced-by:end -->

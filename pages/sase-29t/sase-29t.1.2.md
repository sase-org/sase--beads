# Bead: sase-29t.1.2 — The %role directive, \`sase role list\`, and correct defaults on every surface

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.2` · **Size:** medium
**Created:** 2026-12-30 23:09:55 EST · **Closed:** 2026-12-31 12:33:30 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

declare: let a prompt or macro name its role, list each role's values and sources, and make the approval panel, `sase bead work` and scheduled jobs use the plan's own project.

## Notes

[2026-12-31T17:32:53Z · sase-29t.1.2] PROPOSED FOLLOW-UP: Update the primary checkouts of sase, bob-cli and dev before phase switch verifies them — roles are read from the primary checkout. On athena at 07:02 on 2026-12-31 all three were behind origin (15, 8 and 4 commits) and lacked roles.worker.weight: 4, so sase role list -p sase showed worker weight 1. Phase switch must update them on every machine before it checks for weight 4.

[2026-12-31T17:33:01Z · sase-29t.1.2] PROPOSED FOLLOW-UP: test_wrapper_records_non_main_thread_call is a load flake — tests/test_config_reader_probe.py waits 2.0s of wall-clock time. It failed once in ToolRun check on 308499974a with this phase applied, then passed 3/3 alone and with all 684 test_config* tests on the unchanged tree. Triage named sase-1im as a possible owner.

[2026-12-31T17:33:08Z · sase-29t.1.2] PROPOSED FOLLOW-UP: Startup import budget is nearly used up — upstream 308499974a measures 11,366,237 of 11,366,949 bytes and this phase adds 388, leaving 324. Phases request and agents_tab add startup code and should defer imports or remove an edge first.

[2026-12-31T17:33:15Z · sase-29t.1.2] Known failure, not caused here: tests/main/test_init_skills_formatting.py::test_handler_output_passes_prettier_check fails under bare pytest on a clean 308499974a too. Already tracked by sase-1ui.

[2026-12-31T17:33:30Z · sase-29t.1.2] Added %role (core metadata, typed units, merge_agent_role binding; Python collector, launch check and runner check), %role:planner in #plan, with_worker_role for jobs (also in bugyi-chops toobig_split, which still works with older sase), sase role list, the role limit in the approval panel, #plan phases counted as planners by sase bead work, the doctor check config.role_weights, docs, and the %role row in macros.md. Verified: sase-core check passed on c8457d30 plus this patch; bugyi-chops just check passed; sase check on 308499974a passed every lint and docs stage with 75,402 tests passed and 1 failed, a 2s wall-clock wait that passes on rerun (noted); 28 plan-gate snapshots unchanged. Follow-ups recorded as notes, including stale primary checkouts that phase switch must update.

## Dependencies

- **Depends on:** [sase-29t.1.1](sase-29t.1.1.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29t.1.4](sase-29t.1.4.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.2/README.md) | [sase-29t.1.2](sase-29t.1.2.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@7e0e25e`](https://github.com/sase-org/sase-core/commit/7e0e25ef3efb47c46a3fb600c3bfcff846fbb648) | feat(directives): parse %role and carry it through typed launch units | [sase-29t.1.2](sase-29t.1.2.md) | 2026-12-31 12:34:44 EST |
| sase | [`a0d270c`](https://github.com/sase-org/sase/commit/a0d270c2b59cbce7a62cb11cf59b2ec6797019d6) | feat(roles): add %role, \`sase role list\`, and per-project role defaults everywhere | [sase-29t.1.2](sase-29t.1.2.md) | 2026-12-31 12:36:08 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-29t.1.3][2] | Coordinate sase role parser with sibling phase | 1 |
| read-by | [agent:sase-29t.1.4][3] | See what the directive phase landed and left | 1 |
| read-by | [agent:sase-29t.1.5][4] | Prior phase notes for the switch phase | 2 |
| read-by | [agent:sase-29y][5] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.cld][6] | Check the state of phases the role line depends on | 1 |
| read-by | [agent:sase-2a0.final][7] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.gem][8] | Check phase 2 (%role directive) notes/status | 1 |
| read-by | [agent:sase-2a0.grk][9] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.4/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.cld/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.gem/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->

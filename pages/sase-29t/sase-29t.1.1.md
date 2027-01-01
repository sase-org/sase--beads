# Bead: sase-29t.1.1 — Role settings per project, with one worker role

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.1` · **Size:** medium
**Created:** 2026-12-30 23:09:55 EST · **Closed:** 2026-12-31 04:51:08 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

roles: add the `roles` config with user-over-project precedence, give every turn a role, and replace the coder, epic_phase and epic_land weights with `worker`, which also carries a capacity.

## Notes

[2026-12-31T04:34:15Z · sase-29t.1.1] PROPOSED FOLLOW-UP: Define a config check for +dev if it should participate in cross-project verification — sase tool run check reports unknown tool, sase tool list has no entries, and HEAD:sase/sase.yml has no tools catalog. Validated the new roles section against the schema and loaded worker weight 4 from the project file directly.

[2026-12-31T07:23:40Z · sase-29t.1.1] PROPOSED FOLLOW-UP: Update test_member_slot_gives_members for wait.results — clean SASE 597d3e9587 with an unmodified build of sase-core 3f08dc0f (dev-4f.1.7) reproduces the identical tests/ace/tui/widgets/test_prompt_jinja_menu.py:186 failure. Completion returns chats, artifacts, results while the test expects only chats, artifacts. No existing matching SASE task found.

[2026-12-31T09:51:08Z · sase-29t.1.1] Implemented per-project role settings and unified workers in SASE and sase-core. Verified precedence, legacy roles, inheritance, typed overrides, live capacity refresh, in-process admission and machine caps at 32/20/4/2. Worker weight 4 validated in sase, bob-cli and dev. Checks passed for sase-core and bob-cli, and 25 TUI snapshots matched locally and in UTC. SASE check 87b7c355b62dae05d4c3652b8be50a4a passed 74,986 tests with 26 skipped and only the known wait.results failure, reproduced on clean bases. Recorded that and dev's missing check as proposed follow-ups. No epic symbols remain.

[2026-12-31T11:05:24Z · sase-29t.1.1] PROPOSED FOLLOW-UP: Existing bug sase-25h reproduced during the roles rebase at 4ccfd8195f. One import check timed out and the next reported Can't open orphan path. Running check_repository against the final tree reproduced the error importing sase.ace.tui.modals.plan_approval_modal. All 837 distinct first-party imports across both commits resolved with the normal Python loader on the verified tree. All 141 post-resume integration tests passed. The pre-resume check 3dfb8ee7f823de6d9a4df9eddabbee6c passed with 75,218 tests and 25 skips. The role patch was unchanged by the final automatic rebase.

## Dependencies

- **Blocks:** [sase-29t.1.2](sase-29t.1.2.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29t.1.3](sase-29t.1.3.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.1/README.md) | [sase-29t.1.1](sase-29t.1.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@db0d2c6`](https://github.com/sase-org/sase-core/commit/db0d2c659cd9ab8f54672f67bb0e6d02593e5f9e) | feat(runner-capacity)!: resolve named roles and bound role budgets by machine capacity | [sase-29t.1.1](sase-29t.1.1.md) | 2026-12-31 04:52:37 EST |
| sase | [`4ccfd81`](https://github.com/sase-org/sase/commit/4ccfd8195f1e631d6ff28a779c072b854f91ce96) | feat(roles): resolve project roles and apply live capacity limits to workers | [sase-29t.1.1](sase-29t.1.1.md) | 2026-12-31 06:02:19 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.1][1] | Confirm phase status and follow-up routing for the host rebase repair | 5 |
| read-by | [agent:sase-29t.1.2][2] | See what phase 1 delivered and noted | 1 |
| read-by | [agent:sase-29t.1.5][3] | Prior phase notes for the switch phase | 2 |
| read-by | [agent:sase-29y][4] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.grk][5] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.2/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->

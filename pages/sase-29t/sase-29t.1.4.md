# Bead: sase-29t.1.4 — Show requests and grants on the Agents tab

[Bead Pages](../README.md) / [sase-29t.1](sase-29t.1.md) / sase-29t.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.plan.md) · **Assignee:** `sase-29t.1.4` · **Size:** medium
**Created:** 2026-12-30 23:09:56 EST · **Closed:** 2026-12-31 21:31:16 EST
**Plan:** [202612/worker\_role\_requests.md](https://github.com/sase-org/sase--plans/blob/main/202612/worker_role_requests.md)

## Description

agents_tab: add the `↑worker` row mark and the `Role:` detail field, and show the real role in `sase agent load` and the capacity inspector.

## Notes

[2027-01-01T02:30:48Z · sase-29t.1.4] PROPOSED FOLLOW-UP: test_a_lost_command_continues_its_agent_in_this_boot is a load flake — tests/fakey/test_reboot_pause_e2e.py failed once in ToolRun 1f70fd4155bdd277b16b1d84d6fe58c1 because `git config --local gc.pruneExpire` found .git/config locked. It passed when run alone. No open bead named it.

[2027-01-01T02:31:01Z · sase-29t.1.4] PROPOSED FOLLOW-UP: a symvision run without the sase-bob checkout fails with 9 misleading errors — sase tool run check said sase-bob "does not reference" symbols it does use, because this workspace had never opened sase-bob. Opening it with sase repo open fixed it. The gate could say that the checkout is missing.

[2027-01-01T02:31:08Z · sase-29t.1.4] For phase switch: until every sase process on a machine is upgraded, sase agent load can show KIND "default" for a worker, because older processes write the shared scan cache without agent_role. sase agent load -r shows the real role. Also, a viewer older than this version rejects a remote row that carries role_grant (only rows with a request), so update all three machines together.

[2027-01-01T02:31:16Z · sase-29t.1.4] Added the ↑role row mark, the Role: field above Queue:, and real roles in sase agent load and the capacity inspector; sase agent list -j gains agent_role and role_grant. sase-core carries both on the scan and list records, and role_grant on fleet rows. Verified: sase-core check passed (33bd82522bcbd1548e07c17bd8119986). sase check 1f70fd4155bdd277b16b1d84d6fe58c1 passed every lint and docs stage; 75,667 tests passed and 3 failed: one old label expectation, fixed and rerun green; one git-lock load flake that passes alone (noted); and sase-2ah, already tracked. The full check was not rerun after that one-line test fix. Seven new PNG goldens pass --check in New York and UTC time. A full visual run changed only the capacity inspector and help goldens; pager history goldens drift on the base too (sase-28d) and were left alone. Live sase agent load -r shows worker for running coders. TUI startup import is back under its budget, which the base exceeded.

## Dependencies

- **Depends on:** [sase-29t.1.2](sase-29t.1.2.md) ✓ · ⧖ 2026-12-30
- **Depends on:** [sase-29t.1.3](sase-29t.1.3.md) ✓ · ⧖ 2026-12-30
- **Blocks:** [sase-29t.1.5](sase-29t.1.5.md) ✓ · ⧖ 2026-12-30

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-29t.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.4/README.md) | [sase-29t.1.4](sase-29t.1.4.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@eac2a3c`](https://github.com/sase-org/sase-core/commit/eac2a3c038181024485704dc18b53efeacc4af53) | feat(agent-scan): carry agent\_role and role\_grant to lists and fleet rows | [sase-29t.1.4](sase-29t.1.4.md) | 2026-12-31 21:32:40 EST |
| sase | [`7cb1bc9`](https://github.com/sase-org/sase/commit/7cb1bc9c2877b8c15047e2d32f27e4528b67ffee) | feat(tui): show role requests and grants on the Agents tab | [sase-29t.1.4](sase-29t.1.4.md) | 2026-12-31 23:09:07 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-29t.1.4][1] | Check for notes or changes before closing | 2 |
| read-by | [agent:sase-29t.1.5][2] | Prior phase notes for the switch phase | 2 |
| read-by | [agent:sase-29y][3] | Check phase status, notes, and whether it covers the stale dev checkout | 1 |
| read-by | [agent:sase-2a0.final][4] | Landed wire names for roles and grants | 1 |
| read-by | [agent:sase-2a0.grk][5] | See which role phases are in progress before the role-queue design depends on them | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-29t.1.5.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29y/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.final/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-2a0.grk/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-260.1.4 — Set a project up when a launch names it

[Bead Pages](../README.md) / [sase-260.1](sase-260.1.md) / sase-260.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-260--review](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-260.md) · **Assignee:** `sase-260.1.4` · **Size:** medium
**Created:** 2026-12-27 15:46:18 EST · **Closed:** 2026-12-29 05:02:55 EST
**Plan:** [202612/configured\_projects.md](https://github.com/sase-org/sase--plans/blob/main/202612/configured_projects.md)

## Description

launch: find every configured workspace in a submission and finish setup before spawning, while keeping previews read-only.

## Notes

[2026-12-28T15:36:49Z · sase-260.1.4] Verified 289 launch, approval, onboarding, process, dispatch and bead tests, including actual workspace keys, a local bare Git checkout and zero spawns on setup failure. Both documentation generator checks pass after just fix. Removed the setup_configured_project exemption and wired the launch preflight to it. The pre-commit close guard sees the removed line only on origin/master. The host should close this phase after the primary commit lands.

[2026-12-28T15:38:59Z · bryanbugyi34@gmail.com] NO COMMIT (unexplained): ended at agent failed (agent sase-260.1.4--plan)

[2026-12-28T17:13:28Z · sase-26o--code] Unlanded work from the first run is saved in ~/.sase/rescue/202612/20261228T153935Z-ws13-lease-checkout-1b9b6369/ (on athena), based on 4622c67d39. `git apply --check` for its worktree.patch passes on 3bf7d2135b when both `Justfile` and `.env` are excluded. Review the `Justfile` change separately and leave out the `.env` deletion. Later runs failed on a stray refs/remotes/pr/327 in the assigned workspace; sase-26o fixes that.

[2026-12-29T10:00:30Z · sase-260.1.4] PROPOSED FOLLOW-UP: TUI import budget is red on clean master bbffb521de — tests/ace/tui/test_app_import_budget.py::test_tui_app_import_stays_under_startup_budget fails because event_refresh/_reboot.py:11 eagerly imports sase/reboot/store.py, which pulls in sase.core.atomic_temp and sase.notification_gates.durability. Not caused by this phase; notes on in-progress sase-252.1.9.1 already mention this test, so corroborate there rather than filing a duplicate.

[2026-12-29T10:00:55Z · sase-260.1.4] Landed the rescued launch-preflight work (without the .env deletion) and fixed one regression it carried: launch_catalog now imports the loader from sase.project_tags.catalog, so TUI launch toasts and counts use the same catalog as every other caller. Final sase tool run -k check (2f5959d97fb842971077fcf38003ae9a): every lint/docs/validation gate passed and 73078 tests passed; the only failure is the KNOWN TUI import budget, reproduced on clean bbffb521de. The setup_configured_project epic symbol is removed. The host closes this phase with the primary commit.

[2026-12-29T10:02:55Z · sase-260.1.4] Closed by explicit `sase stitch create -B close` after create_commit landed dbf9868f53 ("feat(project): set configured projects up when a launch names them"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-260.1.4` if more work remains.

## Dependencies

- **Depends on:** [sase-260.1.3](sase-260.1.3.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.5](sase-260.1.5.md) ✓ · ⧖ 2026-12-27
- **Blocks:** [sase-260.1.6](sase-260.1.6.md) ✓ · ⧖ 2026-12-27

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-260.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md) | [sase-260.1.4](sase-260.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`dbf9868`](https://github.com/sase-org/sase/commit/dbf9868f53c57c735428b8ca4ceaed65abb32519) | feat(project): set configured projects up when a launch names them | [sase-260.1.4](sase-260.1.4.md) | 2026-12-29 05:02:11 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-260.1.3][1] | Verify the next phase consumes setup_configured_project before adding its temporary Symvision exemption | 1 |
| read-by | [agent:sase-260.1.4][2] | Check for late changes before the final declaration | 2 |
| read-by | [agent:sase-260.1.5][3] | See what earlier phases landed and noted | 1 |
| read-by | [agent:sase-260.1.6][4] | Check earlier phase notes for the API I build on | 1 |
| read-by | [agent:sase-26o--code][5] | Plan step 3: decide whether to note the rescued work | 2 |
| read-by | [agent:sase-26s.1.land][6] | Landing sase-26s.1: who already looks at the import budget overrun | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-260.1.6/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-26o.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-26s.1.land/README.md

<!-- sase:referenced-by:end -->

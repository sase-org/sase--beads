# Bead: sase-252.1.8.1.3 — Authenticate once and wait for an explicit reboot order

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.3` · **Size:** medium
**Created:** 2026-12-28 07:58:08 EST · **Closed:** 2026-12-28 09:20:34 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

helper: implement and isolate the fixed sudo helper, its ready and go protocol, safe cancellation and the unconditional pytest guard.

## Notes

[2026-12-28T14:19:56Z · sase-252.1.8.1.3] PROPOSED FOLLOW-UP: Investigate five configured-project GitHub failures in tests/project_onboarding/test_configured.py — check c4d5b840bc7d9a0f1c36e7eacc47afca and a clean git status on 3a5663373330ce69068822cce7afdc771aeeaa83 running .venv/bin/pytest -q tests/project_onboarding/test_configured.py both fail identically at lines 82, 93, 143, 169 and 255. gh:org/code is not recognized and resolver.parse returns None with sase-github 0.2.11. The tests landed in sase-260.1.2, and I found no matching task.

[2026-12-28T14:20:34Z · sase-252.1.8.1.3] Implemented sase.reboot.helper.start_reboot_helper() and the injectable RebootHelper protocol (wait_ready, is_alive, order, poll, close). The engine in sase-252.1.8.1.5 should consume the factory, protocol and RebootHelperError and remove their Justfile entries. No epic symbols remain for this phase. Verified the exact order and EOF, cancellation, reader and terminal loss, fork/exec isolation, child reaping and production spawn guards with harmless peers only. No sudo or actual reboot was run. 488 reboot/CLI/job/fakey tests passed. just fix succeeded. Check c4d5b840bc7d9a0f1c36e7eacc47afca found a missing signal audit entry, now fixed with all 55 helper and signal tests passing, and five onboarding failures reproduced identically on clean 3a56633733 and recorded in note 1.

[2026-12-28T15:46:43Z · sase-252.1.8.1.3] PROPOSED FOLLOW-UP: Check concurrent Git configuration in tests/fakey/test_reboot_e2e.py::test_a_cut_off_command_is_handed_over_once[power-cut]. In check b5f181da228e8fe86d6f8c891e482416 (12 workers) launch_prompts started builder and quiet concurrently. One launch failed before reboot setup when git config --local gc.pruneExpire never could not lock .git/config in the test primary checkout. Observed once in one full run, passed once on serial rerun on the same staged tree before any dependency changes. No matching task found. Separately, the five failures in note 1 reproduced with sase-github 0.2.11 lacking ws_parse_repo_ref. Opening the linked plugin and rerunning just _setup-required-plugins installed 0.2.26 and all eight test_configured.py tests passed.

## Dependencies

- **Blocks:** [sase-252.1.8.1.5](sase-252.1.8.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.3/README.md) | [sase-252.1.8.1.3](sase-252.1.8.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`42c5c5b`](https://github.com/sase-org/sase/commit/42c5c5b8694750a41eb3722d168a8c28542ce6f9) | feat(reboot): authenticate once and require an explicit reboot order | [sase-252.1.8.1.3](sase-252.1.8.1.3.md) | 2026-12-28 12:56:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.3][1] | Determine if this rebase run is attached to the reboot phase and should leave proposed follow-up notes on it. | 3 |
| read-by | [agent:sase-252.1.8.1.4][2] | Its follow-up note mentions pruneExpire; check for a duplicate of a git config lock flake | 2 |
| read-by | [agent:sase-252.1.8.1.5][3] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.7][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->

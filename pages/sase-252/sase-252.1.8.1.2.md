# Bead: sase-252.1.8.1.2 — Preview live work and check whether the machine can restart

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.2` · **Size:** medium
**Created:** 2026-12-28 07:58:08 EST · **Closed:** 2026-12-28 12:07:49 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

preview: build a read-only local inventory, before-restart judgments and boot readiness checks, and expose the grouped preview through sase reboot -n.

## Notes

[2026-12-28T13:24:12Z · sase-252.1.8.1.2] PROPOSED FOLLOW-UP: Annotate existing fixture parameters in tests/test_bead/test_workspace_resolution.py if extending mypy to tests — an extra direct mypy run reports the same 21 no-untyped-def errors on the file from HEAD and the edited copy. The configured repository type check targets src only.

[2026-12-28T13:27:07Z · sase-252.1.8.1.2] PROPOSED FOLLOW-UP: Investigate flaky fakey boot-ID rewrite — tests/fakey/test_reboot_trouble_e2e.py::test_a_job_that_dies_anywhere_starts_nobody_twice[next-boot] failed once at _reboot_harness.py:809 with sqlite3.DatabaseError on agent_artifact_index.sqlite during the first simulated power cut. It passed in isolation on the unchanged tree. Check handling of SQLite WAL files during _rename_boot.

[2026-12-28T14:25:41Z · sase-252.1.8.1.2] PROPOSED FOLLOW-UP: Ensure the sase-bob checkout is available for Symvision (related sase-20b) — without it the initial check and a clean git archive of 3a56633733 emitted six identical missing external-reference errors in host_completion.py, bead_binding.py and approved_launch.py. Opening the current linked sase-bob checkout resolves those six errors.

[2026-12-28T15:47:45Z · sase-252.1.8.1.2] PROPOSED FOLLOW-UP: Check the required sase-github version for configured project onboarding — all five tests in tests/project_onboarding/test_configured.py failed identically on a clean archive of 3a56633733 and the edited tree with sase-github 0.2.16 (gh:org/code was unrecognized). The same cases passed with the linked 0.2.26 checkout.

[2026-12-28T17:07:49Z · sase-252.1.8.1.2] Verified read-only sase reboot -n/--dry-run, grouped live turns and exact Rust verdicts, cancellation and monitor supervision, boot and systemd refusals, and byte-for-byte unchanged state. Bare reboot still prints help. Regenerated CLI and completion files. 570 focused tests passed, the isolated fakey retry passed, and final sase tool run check 8e0d712514d6fe38331e730cce6f1361 passed all stages with 2,686 scoped test files selected. git diff --check passed and epic-symbols found no entries. No real reboot or service changes.

## Dependencies

- **Blocks:** [sase-252.1.8.1.5](sase-252.1.8.1.5.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.2/README.md) | [sase-252.1.8.1.2](sase-252.1.8.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`b48b596`](https://github.com/sase-org/sase/commit/b48b5960fc655444d05647f58cdd8216146b3ed7) | feat(reboot): preview live work and verify Linux boot readiness | [sase-252.1.8.1.2](sase-252.1.8.1.2.md) | 2026-12-28 12:10:14 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.2][1] | Verify the exact phase acceptance criteria against the completed preview and generated CLI files | 2 |
| read-by | [agent:sase-252.1.8.1.4][2] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.5][3] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.7][4] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->

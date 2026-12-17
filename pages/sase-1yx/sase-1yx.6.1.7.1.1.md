# Bead: sase-1yx.6.1.7.1.1 — Enforce the return contract on status updates in sase-core

[Bead Pages](../README.md) / [sase-1yx.6.1.7.1](sase-1yx.6.1.7.1.md) / sase-1yx.6.1.7.1.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6.1.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.7.md) · **Assignee:** `sase-1yx.6.1.7.1.1` · **Size:** medium
**Created:** 2026-12-16 12:20:44 EST · **Closed:** 2026-12-16 13:29:05 EST
**Plan:** [202612/bead\_return\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bead_return_enforcement.md)

## Description

core-update: guard every transition to a done close in the locked Rust update mutation, verify evidence syntax on new returns and test atomic refusal and exemptions.

## Notes

[2026-12-16T18:29:05Z · sase-1yx.6.1.7.1.1--1] Verified core-update: notes_update done-close guard with is_new_done_close, mutate_commands usage_error mapping for fast updates/closes, strict evidence-kind checks on new return records; new dual-mode mutation, CLI, and binding tests. Evidence: sase-core commit 75538db2, sase tool run check exit 0 (run 4368e97f398e3ac49b00aeab794f0cfe), focused sase_core bead::mutation suite 282 passed, epic-symbols clean.

## Dependencies

- **Blocks:** [sase-1yx.6.1.7.1.2](sase-1yx.6.1.7.1.2.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.7.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.7.1.1.md) | [sase-1yx.6.1.7.1.1](sase-1yx.6.1.7.1.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@75538db`](https://github.com/sase-org/sase-core/commit/75538db216ff686db0538f48d03eba134c07ac79) | feat(beads): enforce return contract on status updates and evidence kinds | [sase-1yx.6.1.7.1.1](sase-1yx.6.1.7.1.1.md) | 2026-12-16 13:12:28 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.7.1.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.7.1.land/README.md

<!-- sase:referenced-by:end -->

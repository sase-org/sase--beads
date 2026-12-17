# Bead: sase-1yx.6.1.3 — sase-core · the bead return record and close.require\_evidence

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.3` · **Size:** medium
**Created:** 2026-12-16 10:48:46 EST · **Closed:** 2026-12-16 12:06:28 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

core-return: add the bead return record, the task-type close.require_evidence policy stamped on the bead at create, done-close refusal without a return on every close path including the cascade, and return facts in the finalizer bead decision.

## Notes

[2026-12-16T17:06:28Z · sase-1yx.6.1.3] Implemented BeadReturnWire with validation, close_requires_return stamp, TaskType close key, record_return mutation with ReturnRecorded events, close enforcement on all paths including delegated-parent withholding, and finalizer return facts; bindings and Rust tests added; sase tool run check succeeded (20m, exit 0)

## Dependencies

- **Blocks:** [sase-1yx.6.1.7](sase-1yx.6.1.7.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.3/README.md) | [sase-1yx.6.1.3](sase-1yx.6.1.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@6b72724`](https://github.com/sase-org/sase-core/commit/6b7272465d9d1eeae2c3fdec117ce8334ba10281) | feat(beads): add bead return record and close.require\_evidence | [sase-1yx.6.1.3](sase-1yx.6.1.3.md) | 2026-12-16 12:08:13 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.3][1] | Need the phase scope and design file | 4 |
| read-by | [agent:sase-1yx.6.1.land][2] | Confirm exact forwarded proposals, planning-only notes and phase statuses before proposing the repair tale | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->

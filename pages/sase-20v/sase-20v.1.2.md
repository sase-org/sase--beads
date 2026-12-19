# Bead: sase-20v.1.2 — Support initial note attachments and authorized image imports

[Bead Pages](../README.md) / [sase-20v.1](sase-20v.1.md) / sase-20v.1.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-20v](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-20v.md) · **Assignee:** `sase-20v.1.2` · **Size:** medium
**Created:** 2026-12-19 08:37:45 EST · **Closed:** 2026-12-19 09:36:31 EST
**Plan:** [202612/bob\_bead\_notes.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_bead_notes.md)

## Description

core: Extend the Rust create mutation and binding, and enforce a narrow audience decision for approved machine imports without changing ordinary agent permissions.

## Notes

[2026-12-19T14:36:15Z · sase-20v.1.2] PROPOSED FOLLOW-UP: sase-core just check gate red on 13 sase_gateway federation_worker tests (listener lock, local IPC socket, remote host inventory) that fail identically on the clean base tree; unrelated to the sase-20v.1.2 bead/attachment changes, whose sase_core (6718) and sase_core_py (496) suites pass

[2026-12-19T14:36:31Z · sase-20v.1.2] sase-core: create carries validated initial-attachment manifest through NoteAppended and returned note; new trusted-host task-image import decision with allow/deny matrix; capability binding bead_create_supports_initial_attachments; sase_core 6718 and sase_core_py 496 tests pass, gateway 13 failures pre-existing on base

## Dependencies

- **Blocks:** [sase-20v.1.3](sase-20v.1.3.md) ✓ · ⧖ 2026-12-19

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-20v.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.2/README.md) | [sase-20v.1.2](sase-20v.1.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@2e0a4fa`](https://github.com/sase-org/sase-core/commit/2e0a4fa210b971d40d898478b79e168eb3f4343f) | feat(beads): support initial note attachments and trusted task-image imports | [sase-20v.1.2](sase-20v.1.2.md) | 2026-12-19 09:37:51 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-20v.1.2][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-20v.1.3][2] | Check predecessor phase notes and landed commits | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.2/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-20v.1.3/README.md

<!-- sase:referenced-by:end -->

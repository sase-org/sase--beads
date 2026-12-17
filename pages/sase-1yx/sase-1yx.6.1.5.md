# Bead: sase-1yx.6.1.5 — bob-cli · human-only accept, drop and redo verbs, redo claims, sparse size and visibility keys

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.5` · **Size:** medium
**Created:** 2026-12-16 10:48:47 EST · **Closed:** 2026-12-16 12:28:08 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

bob-verbs: add bob agents accept (settles the task through the task-complete engine), drop and redo, all refused under an agent signature and idempotent on exact retry, plus an additive redo claim and sparse size and visibility keys.

## Notes

[2026-12-16T17:27:38Z · sase-1yx.6.1.5] PROPOSED FOLLOW-UP: flake native::highlights_ref::diagrams::tests::swap_replaces_local_svg_image_and_keeps_caption_width — pandoc withBinaryFile does not exist on a unique TempDir under parallel lib tests; passed on isolated retry and on sase tool run check e4fbc95c

[2026-12-16T17:28:08Z · sase-1yx.6.1.5] Landed bob agents accept|drop|redo (human-only refuse_agent_actor, --expect-state, idempotent retries), bind --supersedes, sparse size/visibility/next, catalog exclusions and completion kinds. just docs-check green. sase tool run check e4fbc95c green. epic-symbols empty.

## Dependencies

- **Blocks:** [sase-1yx.6.1.11](sase-1yx.6.1.11.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1yx.6.1.8](sase-1yx.6.1.8.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.5/README.md) | [sase-1yx.6.1.5](sase-1yx.6.1.5.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.5][1] | Need the phase scope, design file, notes, and DECISIONS before implementing bob-verbs | 12 |
| read-by | [agent:sase-1yx.6.1.land][2] | Confirm exact forwarded proposals, planning-only notes and phase statuses before proposing the repair tale | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->

# Bead: sase-1yx.6.1.8 — bob-plugins · Agent Card Accept & close, Request changes and Drop behind an off switch

[Bead Pages](../README.md) / [sase-1yx.6.1](sase-1yx.6.1.md) / sase-1yx.6.1.8

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.md) · **Assignee:** `sase-1yx.6.1.8` · **Size:** medium
**Created:** 2026-12-16 10:48:48 EST · **Closed:** 2026-12-16 13:22:04 EST
**Plan:** [202612/bob\_loop\_epic3\_enforcement.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic3_enforcement.md)

## Description

card-actions: add keyboard-first Accept & close, Request changes (feedback modal showing the destination and its visibility) and Drop to the Agent Card through the new bob verbs, with coalesced double presses, behind an off-by-default switch.

## Notes

[2026-12-16T18:22:04Z · sase-1yx.6.1.8] Implemented opt-in dispatch-only agent card actions, safe identity/state guards, feedback visibility checks, contextual UI and docs. Verified npm test (12,622 unit passed, 22 skipped; 48/48 performance passed), npm run docs:check, focused card/config/prose tests (63 passed), generated build check, and git diff --check. Clean-base timing check passed; no epic symbols remain.

## Dependencies

- **Blocks:** [sase-1yx.6.1.12](sase-1yx.6.1.12.md) ✓ · ⧖ 2026-12-16
- **Depends on:** [sase-1yx.6.1.5](sase-1yx.6.1.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.6.1.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.8/README.md) | [sase-1yx.6.1.8](sase-1yx.6.1.8.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.6.1.8][1] | Need the phase scope, design file, and prior notes before completing assigned work | 1 |
| read-by | [agent:sase-1yx.6.1.land][2] | Need the child scope and notes | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.6.1.8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.6.1.land.md

<!-- sase:referenced-by:end -->

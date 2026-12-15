# Bead: sase-1w8.4 — Write applied values back into the composer from the submit path

[Bead Pages](../README.md) / [sase-1w8](README.md) / sase-1w8.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.4` · **Size:** medium
**Created:** 2026-12-01 17:10:30 EST · **Closed:** 2026-12-01 20:39:51 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

## Description

panel-apply: give composer-origin launches a write-back target. Apply rewrites only the originating agent panes in place (one undo step per pane) through a primitive shared with gf. It has no launch, history, or stash side effects and keeps values recoverable when the origin is stale. Adds docs and help entries.

## Notes

[2026-12-02T01:39:51Z · sase-1w8.4] Implemented raw-only placeholder Apply from a live prompt composer origin, with per-agent-pane undo, stale/partial recovery, help/docs, and submit-path tests. Verified: focused tests passed; just fmt passed; git diff --check clean; sase tool run check passed (scoped suite 22m 15s); no epic-symbol entries remain.

## Dependencies

- **Depends on:** [sase-1w8.1](sase-1w8.1.md) ✓ · ⧖ 2026-12-01
- **Depends on:** [sase-1w8.3](sase-1w8.3.md) ✓ · ⧖ 2026-12-01
- **Blocks:** [sase-1w8.5](sase-1w8.5.md) ✓ · ⧖ 2026-12-01

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.4/README.md) | [sase-1w8.4](sase-1w8.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5292014`](https://github.com/sase-org/sase/commit/5292014f753242476ba93a2c65751e596a2d0359) | feat(prompt-inputs): apply placeholder values back to composer panes | [sase-1w8.4](sase-1w8.4.md) | 2026-12-01 20:41:49 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.4][1] | Verify this phase was closed after its implementation and checks | 2 |
| read-by | [agent:sase-1w8.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->

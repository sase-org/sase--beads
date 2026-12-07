# Bead: sase-1wr.4 — Virtual target inlay after bare %w in the raw prompt

[Bead Pages](../README.md) / [sase-1wr](README.md) / sase-1wr.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ku](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ku.md) · **Assignee:** `sase-1wr.4` · **Size:** small
**Created:** 2026-12-06 21:19:30 EST · **Closed:** 2026-12-07 00:52:37 EST
**Plan:** [202612/bare\_wait\_target\_visibility.md](https://github.com/sase-org/sase--plans/blob/main/202612/bare_wait_target_visibility.md)

## Description

inlay: the raw prompt view renders a virtual arrow-and-name inlay after each bare wait directive token.

## Notes

[2026-12-07T05:52:37Z · sase-1wr.4] Implemented the raw prompt bare-wait target inlay with source-span protection and detached prompt cache invalidation; targeted renderer tests, the new 200x40 visual golden twice under TZ=UTC, and just check all passed.

## Dependencies

- **Depends on:** [sase-1wr.3](sase-1wr.3.md) ✓ · ⧖ 2026-12-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wr.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.4/README.md) | [sase-1wr.4](sase-1wr.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`2874fe9`](https://github.com/sase-org/sase/commit/2874fe9f345c8b95990d77b373f208b21c903b50) | feat(tui): show bare wait targets in raw prompts | [sase-1wr.4](sase-1wr.4.md) | 2026-12-07 00:54:23 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wr.4][1] | Need the phase scope, design file, and prior work notes before continuing assigned phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wr.4/README.md

<!-- sase:referenced-by:end -->

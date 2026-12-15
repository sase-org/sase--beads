# Bead: sase-1vc.3 — Keep the starter's workspace for scratch-directory monitors

[Bead Pages](../README.md) / [sase-1vc](README.md) / sase-1vc.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1gj](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1gj.md) · **Assignee:** `sase-1vc.3` · **Size:** medium
**Created:** 2026-11-26 07:38:28 EST · **Closed:** 2026-11-26 08:11:49 EST
**Plan:** [202611/linked\_repo\_commit\_finalization\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/linked_repo_commit_finalization_fixes.md)

## Description

monitor_scratch_workspace: resolve a monitor cwd outside every managed checkout to the starter's workspace so the follow-up returns there; update tests and monitor docs.

## Notes

[2026-11-26T13:11:49Z · sase-1vc.3] Implemented scratch workspace resolution, added monitor start and follow-up regressions, and verified with targeted tests plus passing sase tool run check; no epic-symbol entries remain.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1vc.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vc.3/README.md) | [sase-1vc.3](sase-1vc.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`45a205c`](https://github.com/sase-org/sase/commit/45a205c5490f0a2624319f1fcddf0ba53bb5a5d5) | fix(monitor): preserve starter workspace for scratch monitors | [sase-1vc.3](sase-1vc.3.md) | 2026-11-26 08:15:45 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vc.3][1] | Need the phase scope, design file, decisions, and prior notes before completing this assigned phase | 1 |
| read-by | [agent:sase-1vc.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vc.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vc.land/README.md

<!-- sase:referenced-by:end -->

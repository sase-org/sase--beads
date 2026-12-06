# Bead: sase-1wq.3 — Preserve local-only commits before replacing or resetting a checkout

[Bead Pages](../README.md) / [sase-1wq](README.md) / sase-1wq.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ko](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ko.md) · **Assignee:** `sase-1wq.3` · **Size:** medium
**Created:** 2026-12-06 15:09:50 EST · **Closed:** 2026-12-06 16:25:49 EST
**Plan:** [202612/managed\_workspace\_origin\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)

## Description

preserve-before-replace: find how ws 13 was replaced, and bundle local-only commits outside the pool before any corrupt-replacement, re-clone, or prep reset.

## Notes

[2026-12-06T20:33:24Z · sase-1wq.3] Reproduction finding: a managed clone with origin removed and a local-only commit still passes git status. Current managed-origin reconciliation returns fail, so materialize_leased_checkout raises before _prepare_from_primary_remote and leaves the checkout HEAD/path intact; origin removal alone does not explain ws13 replacement. The lease prep force-checkout and runner workspace prep reset now bundle local HEAD first. Corrupt/reclone replacement bundles local-only refs, and quarantines the whole checkout if bundling fails.

[2026-12-06T21:25:49Z · sase-1wq.3] Preserved local-only commits before corrupt checkout replacement, managed-workspace recreation, lease forced checkout, runner workspace branch reset, and linked-repo reclone; preservation failures now quarantine the complete checkout or refuse replacement. Confirmed an origin-less checkout with a local-only commit fails managed-origin reconciliation before lease prep and remains intact. Targeted affected tests: 91 passed; just fmt passed; sase tool run check succeeded; epic-symbol check reports no entries.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wq.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.3/README.md) | [sase-1wq.3](sase-1wq.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`8c836e2`](https://github.com/sase-org/sase/commit/8c836e29fdc43345cb48a2d8afe7b52e5f88c7e3) | fix(workspace): preserve local commits before checkout replacement | [sase-1wq.3](sase-1wq.3.md) | 2026-12-06 16:27:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1wq.3][1] | Need the phase scope, notes, and design file before implementation | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.3/README.md

<!-- sase:referenced-by:end -->

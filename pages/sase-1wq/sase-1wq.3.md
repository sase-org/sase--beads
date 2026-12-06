# Bead: sase-1wq.3 — Preserve local-only commits before replacing or resetting a checkout

[Bead Pages](../README.md) / [sase-1wq](README.md) / sase-1wq.3

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ko](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ko.md) · **Assignee:** `sase-1wq.3` · **Size:** medium
**Created:** 2026-12-06 15:09:50 EST
**Plan:** [202612/managed\_workspace\_origin\_loss.md](https://github.com/sase-org/sase--plans/blob/main/202612/managed_workspace_origin_loss.md)

## Description

preserve-before-replace: find how ws 13 was replaced, and bundle local-only commits outside the pool before any corrupt-replacement, re-clone, or prep reset.

## Notes

[2026-12-06T20:33:24Z · sase-1wq.3] Reproduction finding: a managed clone with origin removed and a local-only commit still passes git status. Current managed-origin reconciliation returns fail, so materialize_leased_checkout raises before _prepare_from_primary_remote and leaves the checkout HEAD/path intact; origin removal alone does not explain ws13 replacement. The lease prep force-checkout and runner workspace prep reset now bundle local HEAD first. Corrupt/reclone replacement bundles local-only refs, and quarantines the whole checkout if bundling fails.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1wq.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1wq.3/README.md) | [sase-1wq.3](sase-1wq.3.md) | 0 |

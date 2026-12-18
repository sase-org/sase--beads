# Bead: sase-204.1 — Tale model routing, cross-tier guard, and directive formatting

[Bead Pages](../README.md) / [sase-204](README.md) / sase-204.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.77.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.77.plan.md) · **Assignee:** `sase-204.1` · **Size:** medium
**Created:** 2026-12-18 08:46:59 EST · **Closed:** 2026-12-18 10:17:39 EST
**Plan:** [202612/tale\_explicit\_model\_routing.md](https://github.com/sase-org/sase--plans/blob/main/202612/tale_explicit_model_routing.md)

## Description

routing: wire `plan.model` in tale follow-up routing, strip epic land `model` on epic-to-tale downgrade, remove the direct-approval `@medium` fallback swallow, extract shared `%model` directive formatting, and fix `@effort` handling in `format_model_directive_value`.

## Notes

[2026-12-18T14:01:40Z · sase-204.1] Phase 1 routing/guard/formatting implemented. just fix passed. No leftover --epic-symbol rows. just check handed to prepared host completion.

[2026-12-18T14:17:25Z · sase-204.1--1] Recovery: replaced private _ValidatedPlan import with an in-file Protocol, then allowlisted TaleFollowupModelRoute and validated_tale_followup_model_route on sase-204.3 until the surfaces phase consumes them.

[2026-12-18T15:17:39Z · sase-204.1--mon-0] Closed by explicit `sase stitch create -B close` after create_commit landed cb4234bd8e ("feat(plan): honor tale plan.model in follow-up routing"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-204.1` if more work remains.

## Dependencies

- **Blocks:** [sase-204.2](sase-204.2.md) ✓ · ⧖ 2026-12-18
- **Blocks:** [sase-204.3](sase-204.3.md) ✓ · ⧖ 2026-12-18

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-204.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-204.1.md) | [sase-204.1](sase-204.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`cb4234b`](https://github.com/sase-org/sase/commit/cb4234bd8e90dcfd94a5c15db3f68ba8142863e5) | feat(plan): honor tale plan.model in follow-up routing | [sase-204.1](sase-204.1.md) | 2026-12-18 10:17:03 EST |

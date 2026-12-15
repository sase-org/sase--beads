# Bead: sase-1w1.6.1.4 — Apply semantic deduplication and delivery rules to direct toasts

[Bead Pages](../README.md) / [sase-1w1.6.1](sase-1w1.6.1.md) / sase-1w1.6.1.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.md) · **Assignee:** `sase-1w1.6.1.4` · **Size:** medium
**Created:** 2026-11-29 15:04:47 EST · **Closed:** 2026-11-30 06:43:36 EST
**Plan:** [202611/remote\_attention\_delivery.md](https://github.com/sase-org/sase--plans/blob/main/202611/remote_attention_delivery.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1w2][1] | Proposing phase: toast_policy made both remote toast paths honor delivery rules but left them separately deduped |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1w2/README.md

<!-- sase:links:end -->

## Description

toast_policy: carry context into followed attention, migrate notice deduplication, and resolve direct remote toast delivery through the same notification projection and rules.

## Notes

[2026-11-30T02:27:21Z · sase-1w1.6.1.4] PROPOSED FOLLOW-UP: durable arrival toasts and direct followed toasts use separate dedupe domains (activity cursor vs notice ledger), so a brand-new unique remote gate can toast twice for one semantic event — consider suppressing durable RemoteAttention arrival toasts now that direct toasts honor delivery rules -r toast phase overlap observation from code reading

[2026-11-30T03:04:31Z · sase-1w1.6.1.4--1] PROPOSED FOLLOW-UP: test_axe_chop_output_contract_retention_prune_real_store protection-warning-dedupes test fails identically on the clean base tree (verified via stash); unrelated to toast policy, no tracking task bead found -r "check triage: pre-existing check failure needs a task bead"

[2026-11-30T03:09:59Z · sase-1w1.6.1.4--1] PROPOSED FOLLOW-UP: sase-1w1.6.1.4 close is refused solely by the origin/master epic-symbol row - land agent must commit this tree (Justfile re-keys project_remote_attention_notification to open sase-1w1.6.1.5) to master, then close passes; phase work is complete and verified, see prior notes -r close-blocker handoff: upstream row blocks phase close until land commits the in-tree re-key

[2026-11-30T11:43:36Z · sase-1w1.6.1.4] Phase work landed on master in f82fbf5cb0 (v2 notice ledger with semantic baselines + quiet v1 upgrade via Rust fleet_decide_attention_inbox_activity, followed-row context without raw-entry fields, direct toasts batch-resolved through resolve_notification_deliveries off-pump, full origin/request identity keys). Justfile row re-keyed to sase-1w1.6.1.5, so epic-symbols is clean. Verified on clean master: 53 attention toast/notice/inbox tests pass and 392 non-visual tests importing the changed modules pass.

## Dependencies

- **Depends on:** [sase-1w1.6.1.3](sase-1w1.6.1.3.md) ✓ · ⧖ 2026-11-29
- **Blocks:** [sase-1w1.6.1.5](sase-1w1.6.1.5.md) ✓ · ⧖ 2026-11-29

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w1.6.1.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.1.4.md) | [sase-1w1.6.1.4](sase-1w1.6.1.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f82fbf5`](https://github.com/sase-org/sase/commit/f82fbf5cb0ad4d95b618570dce07cca52570c803) | feat(dispatch): resolve direct remote toasts through inbox projection and rules | [sase-1w1.6.1.4](sase-1w1.6.1.4.md) | 2026-11-29 22:13:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w1.6.1.4--1][1] | Need full phase scope, DECISIONS, and design file to finish verification | 2 |
| read-by | [agent:sase-1w1.6.1.land][2] | Need the child scope and notes | 1 |
| read-by | [agent:sase-1w1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w1.6.1.4.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.6.1.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w1.land/README.md

<!-- sase:referenced-by:end -->

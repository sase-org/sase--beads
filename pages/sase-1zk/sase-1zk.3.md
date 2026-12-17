# Bead: sase-1zk.3 — Reconcile the Codex catalog before the 2026-12-23 retirement

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.3

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.3` · **Size:** medium
**Created:** 2026-12-16 10:37:03 EST · **Closed:** 2026-12-16 13:59:45 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

codex-catalog: sase-1yr and sase-1l0 — add the live gpt-6.x models, drop the retiring gpt-5.6-sol/terra, move fixtures and docs, and re-point codex tiers.small off codex-mini-latest.

## Notes

[2026-12-16T18:58:27Z · sase-1zk.3] Verification at HEAD ee0749687403c09894b9908b5a3d5943e12130bc: `just fix` and `git diff --check` passed; model policy in `sase tool run check` passed. Focused model catalog/routing/completion tests passed (58); the corrected model-naming node passed in isolation. Targeted screenshot capture passed (34 tests), exact verification passed (9), and 9 expected PNG goldens were updated with no skipped, unstable, or stale records. The wrapped check run 2414db8670425c554c3bff587407d68c had 66,652 passed, 17 skipped, and 3 failures: one stale model-naming expectation now fixed, plus two unrelated loaded-lane flakes. The warmup test passed alone; the service-host worker crash is tracked by sase-1vm.

[2026-12-16T18:58:56Z · sase-1zk.3] PROPOSED FOLLOW-UP: Investigate the xdist-only leftover pump task in test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads from check 2414db8670425c554c3bff587407d68c; the failure was a pending sase-agents-fleet-refresh task and the isolated rerun passed. sase-1v2 tracks the same test for a different FinalizerInventoryWorkerResult GC leak, so confirm whether this signature shares that root cause or is a separate cleanup issue.

[2026-12-16T18:59:21Z · sase-1zk.3] PROPOSED FOLLOW-UP: The scoped check 2414db8670425c554c3bff587407d68c again crashed an xdist worker in test_run_host_registers_for_its_lifetime_and_removes_on_exit; sase-1vm already tracks this loaded-lane SIGTERM failure, with isolated passes recorded there.

[2026-12-16T18:59:45Z · sase-1zk.3] Codex catalog and small tier updated; generated docs and fixtures migrated; focused tests and targeted visual goldens verified. Scoped check had two tracked loaded-lane flakes recorded as follow-ups, and the changed model-naming expectation was corrected and passed in isolation.

## Dependencies

- **Depends on:** [sase-1zk.2](sase-1zk.2.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.4](sase-1zk.4.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.3/README.md) | [sase-1zk.3](sase-1zk.3.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`a2bf0a6`](https://github.com/sase-org/sase/commit/a2bf0a67d0cacb565904d07dcba59d94ad8715f9) | feat(llm-provider): reconcile Codex model catalog | [sase-1zk.3](sase-1zk.3.md) | 2026-12-16 14:04:50 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.3][1] | Need the phase scope, design file, and prior phase notes before implementing assigned work | 1 |
| read-by | [agent:sase-1zk.land][2] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->

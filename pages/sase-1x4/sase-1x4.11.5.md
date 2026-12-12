# Bead: sase-1x4.11.5 — Agents tab chip and ledger reads, voluntary routes, esc suffix, and records

[Bead Pages](../README.md) / [sase-1x4.11](sase-1x4.11.md) / sase-1x4.11.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1x4.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1x4.land.md) · **Assignee:** `sase-1x4.11.5` · **Size:** medium
**Created:** 2026-12-12 03:52:26 EST · **Closed:** 2026-12-12 08:07:42 EST
**Plan:** [202612/escalation\_floors\_landing\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/escalation_floors_landing_fixes.md)

## Description

surfaces-and-records: show the escalation chip on the compact load path, read the ledger without a per-load lock, surface voluntary incidents, register the --esc suffix in sase-core and the TUI, list sase_escalate in the helper template, and update docs.

## Notes

[2026-12-12T12:06:31Z · sase-1x4.11.5] PROPOSED FOLLOW-UP: skipped decisions:escalation-floors accepted-status metadata — auto decision memory_decision_metadata=no forbids editing that record; land should file a memory task for the missing accepted-status metadata

[2026-12-12T12:06:37Z · sase-1x4.11.5] PROPOSED FOLLOW-UP: test_concurrent_modal_and_chop_strand_reservations_claim_one_episode fails on clean master — reserve_strand_escalation_incident payload includes project/stranded_since/last_turn/cause, but apply_escalation_incident_transition accepts only questions_json, plan_path, plan_tier, bead_id; not caused by this phase ledger cache

[2026-12-12T13:07:26Z · sase-1x4.11.5] PROPOSED FOLLOW-UP: scoped just check hit tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads leftover FinalizerInventoryWorkerResult (ToolRun 6d1728c2e2029b7b0751b6e6d10ac2d7); isolated rerun passed on clean HEAD; already tracked as flake sase-1v2

[2026-12-12T13:07:42Z · sase-1x4.11.5] Verified compact/full lineage chip, lock-free ledger reads (hang-lock <0.5s, mtime+size cache), voluntary Enter routes, --esc suffix, helper sase_escalate, and escalation-outcomes docs. sase-core sase tool run check ce4058ec30fca7b1fabf658006eafb21 passed. sase just check 6d1728c2e2029b7b0751b6e6d10ac2d7 failed only the known warmup GC flake sase-1v2; targeted phase tests passed except pre-existing concurrent strand payload schema error. Did not edit decisions:escalation-floors.

## Dependencies

- **Depends on:** [sase-1x4.11.2](sase-1x4.11.2.md) ✓ · ⧖ 2026-12-12
- **Depends on:** [sase-1x4.11.4](sase-1x4.11.4.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1x4.11.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.5/README.md) | [sase-1x4.11.5](sase-1x4.11.5.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@89d4494`](https://github.com/sase-org/sase-core/commit/89d449472ab2c1353aa7a8bf1af3cf69ad8c691e) | feat(agent-scan): project escalation\_lineage and recognize --esc | [sase-1x4.11.5](sase-1x4.11.5.md) | 2026-12-12 08:08:49 EST |
| sase | [`be551d1`](https://github.com/sase-org/sase/commit/be551d1898505142499c874298044f0f9f0dbe21) | feat(agents): show escalation chip, lock-free ledger reads, and --esc | [sase-1x4.11.5](sase-1x4.11.5.md) | 2026-12-12 08:10:05 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1x4.11.5][1] | Need current phase status, notes, and remaining work before finishing verification | 4 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1x4.11.5/README.md

<!-- sase:referenced-by:end -->

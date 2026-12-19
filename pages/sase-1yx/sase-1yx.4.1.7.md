# Bead: sase-1yx.4.1.7 — sase-bob · default-off routine tick: observe, settle, qualify, anchor, reserve, refuse

[Bead Pages](../README.md) / [sase-1yx.4.1](sase-1yx.4.1.md) / sase-1yx.4.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.4.md) · **Assignee:** `sase-1yx.4.1.7` · **Size:** medium
**Created:** 2026-12-15 16:20:20 EST · **Closed:** 2026-12-15 23:45:26 EST
**Plan:** [202612/bob\_loop\_epic2\_dispatch.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic2_dispatch.md)

## Description

bridge-intake: ship the default-off axe routine and single-instance tick runner, and implement observe, settle with first-enable baseline, qualify, anchor, reserve, caps, kill switch and self-clearing refusal rows.

## Notes

[2026-12-16T04:44:25Z · sase-1yx.4.1.7] IMPLEMENTED (sase-bob): bob_sase.intake (observe, settle + first-enable baseline, qualify incl. daily_cap and unreviewed_hold, anchor, self-clearing refusal rows, reserve with the identity rules), bob_sase.tick (single-instance runner under the ledger flock; intake-gated vs every-tick Stage registry for later phases: draft/claim intake=True, gates/harvest intake=False), console script bob-sase-dispatch-tick on sase.jobs (counts-only summary and JobResultBuilder result; dry_run touches nothing), axe.routines.bob_dispatch (interval 60, job dispatch_tick enabled: false) in default_config.yml, BobClient.anchor/refuse under a separate DISPATCH_CONTRACTS (status/doctor verb list unchanged), AgentRequest occurrence/note_revision/intent_digest. Docs: docs/dispatch.md (tick, intake), docs/bob-contracts.md. Fixtures re-recorded from a debug bob of bob-cli a2921b64 (additive only), plus anchor/refuse/not_writer recordings.

[2026-12-16T04:44:31Z · sase-1yx.4.1.7] DESIGN NOTES for later phases: (1) observe records every family mode, not only #agent, so the later-epic refusal row in qualify can fire. (2) A refused line is anchored BEFORE its row is written: verified on real bob that an id-less path@hex8 locator returns task_not_found once the tag is removed, so an unanchored row could never be cleared. (3) A line whose block has a live generation joins it before routing (no row, no debit); an intent change holds it as changed. (4) Holds from intake are ledger-only (reserved/drafted/claimed/gated -> held, reason changed); no note write. (5) A restored id-less copy (live request whose anchored line answers task_not_found to requests --task) holds that request and stays SETTLED, re-probed each tick. (6) Tick outcomes: ok/no_op/busy/refused(not_writer)/failed -> job status ok/no_op/no_op/no_op/check_error; errors report class and bob code only, never messages.

[2026-12-16T04:44:37Z · sase-1yx.4.1.7] PROPOSED FOLLOW-UP: launch-gate/harvest must write the agent note for intake ledger holds — intake moves claimed/gated requests to held(changed) in the ledger only (BobClient has no update --origin dispatch yet), so the note keeps showing claimed/needs_you until a later stage syncs held + reason to the note.

[2026-12-16T04:44:43Z · sase-1yx.4.1.7] PROPOSED FOLLOW-UP: bridge-draft claim stage should re-bind a joined line — when a claimed request's tag reappears on its anchored line (sync restore with block ID), intake hands the observation back to the live generation (joined) but does not re-claim; the plan says "re-claim it idempotently", which belongs to the claim stage.

[2026-12-16T04:44:49Z · sase-1yx.4.1.7] PROPOSED FOLLOW-UP: editor schema rejects bob_sase: — the installed sase.schema.json has top-level additionalProperties:false and no bob_sase property, so yaml-language-server flags the bob_sase: block in sase.yml (sase doctor stays clean: identical problem set with and without the new keys/routine on a fresh home). Needs a plugin-contributed schema fragment in sase (epic 3 / sase change, not made here per rule 1).

[2026-12-16T04:44:55Z · sase-1yx.4.1.7] PROPOSED FOLLOW-UP: bob-cli refuse --clear on closed tasks — bob refuses every refuse write on a Done/Cancelled task, even --clear, so a refused task that Bryan closes keeps its ⚠️ AGENT row forever; intake forgets it. Consider letting --clear remove a managed row under a closed task.

[2026-12-16T04:45:01Z · sase-1yx.4.1.7] PROPOSED FOLLOW-UP: baseline matches by (locator, occurrence) — editing the text of an id-less baselined #agent line changes its path@hex8 locator, so after first enable it fires as a new tag (after settle, still behind dispatch_ok and the launch gate). Document or tighten during rollout-2 if it surprises.

[2026-12-16T04:45:26Z · sase-1yx.4.1.7] Verified: sase-bob sase tool run check green (ruff, mypy --strict, 488 tests, 98.4% coverage incl. contract tests vs installed sase 0.18.1). Installed axe load_axe_config accepts routine bob_dispatch (interval 60, job dispatch_tick disabled); sase doctor problem set identical with/without the new keys and routine on a fresh home. Intake tests (fake vault + fake clock) cover two-tick settle, first-enable baseline and baselined tag returning, refusal rows added/rewritten/cleared with no churn, digest race at anchor, twins by occurrence, caps across a New York midnight restart (no double debit, no resurrected reservation), kill switch off = zero bob calls, second tick busy (in-process and cross-process), not_writer -> refused. Fixtures re-recorded from a debug bob of bob-cli a2921b64; anchor/refuse/requests -t behaviors probed on a temp vault. No epic symbols.

## Dependencies

- **Depends on:** [sase-1yx.4.1.1](sase-1yx.4.1.1.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4.1.3](sase-1yx.4.1.3.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yx.4.1.5](sase-1yx.4.1.5.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yx.4.1.8](sase-1yx.4.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.4.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md) | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@2a34d1f`](https://github.com/bobs-org/sase-bob/commit/2a34d1fa8081d5c74c461ff2853946d5be0789bc) | feat(dispatch): add the default-off dispatch tick and #agent intake | [sase-1yx.4.1.7](sase-1yx.4.1.7.md) | 2026-12-15 23:46:12 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.4.1.10][1] | Build on bridge-draft, bridge-intake and bridge-ledger notes for the launch-gate phase | 1 |
| read-by | [agent:sase-1yx.4.1.4][2] | Check sibling phase status and bob-anchor notes to build on | 1 |
| read-by | [agent:sase-1yx.4.1.7][3] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.4.1.8][4] | Need notes from bridge-intake, bob-claim and bridge-ledger phases that bridge-draft builds on | 1 |
| read-by | [agent:sase-1yx.4.1.land][5] | Need the child scope and notes | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.10/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.7/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.8/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.4.1.land/README.md

<!-- sase:referenced-by:end -->

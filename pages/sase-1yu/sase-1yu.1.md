# Bead: sase-1yu.1 — sase-core commit-expectation projection, reason validator, and binding

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.1` · **Size:** medium
**Created:** 2026-12-15 13:01:30 EST · **Closed:** 2026-12-15 14:37:35 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

core-projection: add the pure sase-core qualifying-commit classifier, NO_COMMIT_REASON parser, and session status projection, with a PyO3 binding, a pin bump, and a thin Python adapter; no behavior change.

## Notes

[2026-12-15T19:37:35Z · sase-1yu.1] core-projection landed (no behavior change; nothing outside tests calls it). sase-core: new pure module sase_core::finalizer::commit_expectation (wire.rs/reason.rs/projection.rs + 33 unit tests) with classify_qualifying_commit (A1: create_commit/create_proposal/create_pull_request, pushed!=false, not settled/superseded, not beads_sidecar, has sha or result; sdd_commit never), parse_no_commit_reason/check_no_commit_reason (A2 kinds, case/hyphen-tolerant kind, whitespace-collapsed detail, typed errors empty|missing_separator|unknown_kind|placeholder_detail|short_detail(<16)|long_detail(>500)), and project_session_commit_status over CommitExpectationFactsWire {schema_version=1, mode required|optional|absent, markers, upheld_deferrals, no_commit_reason, assigned_bead{id,state open|closed,closed_by_session}, terminal settled|handoff_pending|dead_chain, terminal_cause, evidence_errors}. Status record: not_expected|met|pending|explained|optional_none|unexplained|unavailable + loud + cause_code (missing_reason|invalid_reason|contradicted_reason|dead_chain) + shared summary line ('NO COMMIT (<kind>): <detail>' / 'NO COMMIT (unexplained): <cause>'). Precedence: absent->not_expected; handoff_pending->pending (before evidence errors, so non-terminal turns never emit a verdict); evidence errors->unavailable; commit/deferral->met (distinct (cwd, sha|result), so copied markers count once); optional->optional_none; dead_chain->unexplained('ended at <cause>'); then reason adjudication (blocked/incomplete + session closed own bead -> unexplained contradicted_reason; already_done + open bead -> explained with warning). PyO3 bindings in bead_decisions: commit_expectation_wire_schema_version, classify_qualifying_commit, parse_no_commit_reason (returns check dict, never raises), project_session_commit_status, with round-trip test. sase: thin adapter src/sase/finalizers/commit_expectation_core.py (NoCommitReasonCheck, CommitExpectationStatus with verbatim .wire dict for persistence, parse_no_commit_reason, project_session_commit_status, commit_expectation_status_from_dict) + 19 tests; Justfile --epic-symbol rows keyed to consuming phases sase-1yu.3/.4/.6. sase-core-revision.txt is moved by the host's revision_pin when it commits both repos. Verified: sase-core 'sase tool run check' succeeded (run 53e7e40c); sase 'sase tool run check' succeeded incl. symvision and scoped tests (run c24fe170).

## Dependencies

- **Blocks:** [sase-1yu.3](sase-1yu.3.md) ✓ · ⧖ 2026-12-15
- **Blocks:** [sase-1yu.7](sase-1yu.7.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.1/README.md) | [sase-1yu.1](sase-1yu.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@f224c95`](https://github.com/sase-org/sase-core/commit/f224c954bda8647bddec508586e5665a97abc395) | feat(finalizer): add commit-expectation projection and bindings | [sase-1yu.1](sase-1yu.1.md) | 2026-12-15 14:38:44 EST |
| sase | [`32e1110`](https://github.com/sase-org/sase/commit/32e1110310171993f869ca9c529f8ccd2956f067) | feat(finalizers): add commit-expectation core adapter | [sase-1yu.1](sase-1yu.1.md) | 2026-12-15 14:40:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.1][1] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yu.3][2] | Inspect closed bead JSON fields for closed_by attribution | 2 |
| read-by | [agent:sase-1yu.7][3] | See how sibling core phase did pin bump and binding | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.3/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.7/README.md

<!-- sase:referenced-by:end -->

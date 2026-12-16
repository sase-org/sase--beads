# Bead: sase-1yu.9 — End-to-end acceptance sweep and flag lifecycle

[Bead Pages](../README.md) / [sase-1yu](README.md) / sase-1yu.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6w.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6w.plan.md) · **Assignee:** `sase-1yu.9` · **Size:** small
**Created:** 2026-12-15 13:01:33 EST · **Closed:** 2026-12-15 20:03:29 EST
**Plan:** [202612/expected\_commit\_policy.md](https://github.com/sase-org/sase--plans/blob/main/202612/expected_commit_policy.md)

## Description

acceptance-and-flag: add cross-phase regression tests for the acceptance anchors, then apply the flag_lifecycle decision.

## Notes

[2026-12-16T01:03:29Z · sase-1yu.9] VERIFIED (acceptance-and-flag): added tests/test_commit_expectation_acceptance.py (19 cross-phase anchors driving real launch env -> runner stamp -> finalize/monitor settlement -> advisory, publication, CLI line, TUI view): committing fallback coder (no advisory/chip/publication), clean phase worker ladder + already_done/blocked/unexplained loudness and one bead note, commit then completed verification monitor = met, prepared host completion = met, sase-1ra.11.1.1 stopped-monitor chain = unexplained('ended at --mon stopped') warning once across replayed settlement/marker copy/republish, sdd-only/linked-only/mixed/deferral-only/%final:none evidence with advisory agreeing with the record, landers/planners/researchers unstamped, opted-out (optional) stamps riding the truthy-copy loop to optional_none, phase relaunch by bead ID starting a fresh assignment, in-process retry archiving a stale reason, and core errors falling back with a diagnostic; mutation-checked (breaking optional inheritance or publication fails 6 anchors). Applied flag_lifecycle=scaffold: deleted every expected_commit_policy Off branch (stamp, plan opt-out, metadata build, bead work publish, settlement, advisory, surfaces, cli_status, agent show, receipt, TUI loader memo), removed commit_expectation_policy_enabled/commit_expectation_enabled, the registry entry, schema, and generated doc rows, updated hand-written docs, dropped flag-off tests and override_flags fixtures, and closed flag bead sase-1yv. sase tool run check 1b97e4a2: all lint stages passed; escalated full lane 66372 passed, 3 failed = exact launch-env assertions in tests/test_bead (phase/task envs now always carry SASE_COMMIT_EXPECTATION), fixed and re-run (47 passed); repo mypy clean; check_feature_flags clean after closing sase-1yv.

## Dependencies

- **Depends on:** [sase-1yu.4](sase-1yu.4.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yu.5](sase-1yu.5.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yu.6](sase-1yu.6.md) ✓ · ⧖ 2026-12-15
- **Depends on:** [sase-1yu.8](sase-1yu.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yu.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md) | [sase-1yu.9](sase-1yu.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7de14e3`](https://github.com/sase-org/sase/commit/7de14e31af663832ae754a76ed77bc0dfe099084) | feat(finalizers): retire expected\_commit\_policy flag and add cross-phase acceptance tests | [sase-1yu.9](sase-1yu.9.md) | 2026-12-15 20:04:58 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yu.8][1] | Check whether the dependent acceptance phase relies on an opt-out source format | 1 |
| read-by | [agent:sase-1yu.9][2] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.8/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yu.9/README.md

<!-- sase:referenced-by:end -->

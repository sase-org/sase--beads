# Bead: sase-fr.9 — Ship the close-history reducer so bead reopen provenance actually works

[Bead Pages](../README.md) / [sase-fr](README.md) / sase-fr.9

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-fr.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-fr.land/README.md) · **Assignee:** `sase-fr.9.land`
**Created:** 2026-08-06 00:19:22 EDT · **Closed:** 2026-08-06 12:48:31 EDT
**Plan:** [202608/close\_history\_landing.md](https://github.com/sase-org/sase--plans/blob/main/202608/close_history_landing.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/close_history_landing.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/close_history_landing.md

<!-- sase:links:end -->

## Description

A bead that is closed and later reopened really does keep its close reason at runtime, not only in tests: the sase-core reducer that archives close metadata is released and adopted, and `sase bead search` finds an archived close reason.

## Notes

[2026-08-06T16:48:31Z · u7] LAND VERIFICATION (u7, 2026-08-06): all three phases verified independently against master and the live toolchain. Both gaps that blocked sase-fr are closed. (1) core-search: sase-core PR #86 merged as 60f96d1 and shipped in v0.18.3; crates/sase_core/src/bead/search.rs now carries close_history in BEAD_SEARCH_FIELD_NAMES (line 20), an arm in searchable_fields, and three dedicated matcher tests. (2) adopt: 6b0976bcb raised the floor and adopted the reducer; the pin is now sase-core-rs>=0.18.4,<0.19.0 (0.18.4 released after the adopt phase, superset of 0.18.3), the end-to-end test's pytest.skip guard is gone, and tests/test_bead/test_close_history_cli_integration.py covers CLI search and history. (3) land: verification note recorded, symvision clean.

EVIDENCE: 1487 tests pass across tests/test_bead/, the two ACE beads-pane suites, and the chop task-triage suite; the reopened-detail PNG snapshot passes under just test-visual; just symvision reports no unused symbols. Live probe on a scratch store against sase-core-rs 0.18.4: close(canceled, reason) then +1 renders the [+1] [↺1] badges in sase bead show and sase bead list, a PREVIOUSLY CLOSED section carrying the reason plus 'Reopened ... by a +1 from @claude.probe', a marked '↺ reopened this task' +1 entry, --format json with issue.close_history[0] (closed_at, close_reason, resolution, reopened_at, reopened_via=plus_one, reopened_by) and plus_one_evidence[0].reopened_bead=true, and 'sase bead search "retry shim"' matching the archived close reason.

Plan plans:202608/close_history_landing.md set to status: done. Closed by the project owner's direction because no sase-fr.9.land agent is running; the sase-fr.9.3 phase note recorded this close as the one act it could not perform itself.

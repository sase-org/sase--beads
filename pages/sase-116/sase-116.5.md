# Bead: sase-116.5 — Finish global bead routing contracts and command acceptance

[Bead Pages](../README.md) / [sase-116](README.md) / sase-116.5

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-116.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-116.land.md) · **Assignee:** `sase-116.5.land`
**Created:** 2026-09-15 13:51:56 EDT
**Plan:** [202609/global\_bead\_resolution\_landing\_repairs.md](https://github.com/sase-org/sase--plans/blob/main/202609/global_bead_resolution_landing_repairs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/global_bead_resolution_landing_repairs.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/global_bead_resolution_landing_repairs.md

<!-- sase:links:end -->

## Description

Full-ID bead routing remains local-first, treats routing and publication failures as terminal, stores owner-correct plan references, and is proven across every existing-ID command surface before sase-116 lands.

## Notes

[2026-09-15T20:57:46Z · 0lj--code] DISCOVERED ISSUE: During monitor_followup_auto_propagation verification on 2026-09-15, after the monitor-focused tests passed and just check's scoped lane escalated, tests/test_bead/test_claimed_status.py::test_show_explains_claim_owner failed with SystemExit 1 and stderr 'Error: issue not found: sase-claimed'. The node also failed in focused reruns, including SASE_PYTEST_WORKERS=1 just test -- tests/test_bead/test_claimed_status.py::test_show_explains_claim_owner, so this is a stable failure, not a flake. The monitor patch only touches src/sase/monitor/continuation_delivery.py, src/sase/monitor/followup.py, and monitor tests; this bead test failure is causally related to this epic's global bead routing/show command acceptance because the test monkeypatches cli_query.get_read_view but bead show now routes through ShowStoreRouter and misses the mocked local issue.

# Bead: sase-12a — Selection-health flake: fleet refresh apply defers behind navigation

[Bead Pages](../README.md) / sase-12a

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mi--6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mi.md) · **Size:** large
**Created:** 2026-09-18 01:16:36 EDT · **Closed:** 2026-10-27 09:01:08 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14b][1] | Same fleet-refresh subsystem, different node: sase-12a is test_fleet_refresh_apply_defers_behind_active_navigation; a late fleet-refresh apply is the leading hypothesis for this golden's contamination too. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14b/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_agents_fleet_refresh_laziness.py::test_fleet_refresh_apply_defers_behind_active_navigation`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-18, just selection-health --fail-on-new-flake reports this node exceeds tests/reproducible_flake_baseline.txt. Gate evidence after effective-after 2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file sets, with dirty-audit and fixed-at evidence discounted: first 20260910T203507Z-f5a3f5c99ec7-468223-full-run.json, last 20260917T212328Z-5e4c866eb5e5-3119571-full-run.json. The hold-launch closure diff does not touch this test; no serial root-cause repro was attempted in this baseline hygiene pass.

## Notes

[2026-10-27T13:01:08Z · sase-1oh.land--1] Dormant-flake close (epic sase-1oh landing, decision dormant_flakes=close; sase-1oh.land follow-up, 2026-10-27). Not reproducing: test_fleet_refresh_apply_defers_behind_active_navigation has 0 gate-countable failures in the 1,071 full-lane selection-health records of the last 30 days (~/.sase/test-selection/gh_sase-org__sase, 2026-09-27..2026-10-27). The node still exists, and any tests/reproducible_flake_baseline.txt entry stays in place. +1 to reopen.

## Lineage

```mermaid
flowchart TD
    n0["sase-12a: Selection-health flake: fleet refresh apply defers behind navigation [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | verify closed status before pruning baseline entry | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->

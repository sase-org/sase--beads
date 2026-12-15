# Bead: sase-jj — sase-core-rs floor is 0.24.0 but observed\_since bead-search indexing shipped in 0.24.1

[Bead Pages](../README.md) / sase-jj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xr](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.xr/README.md) · **Size:** xsmall
**Created:** 2026-08-11 06:20:28 EDT · **Closed:** 2026-08-12 14:03:19 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-d7][1] | four earlier closed instances of the identical stale-core-floor pattern. If tools/ratchet_core_window is meant to prevent recurrence, its failure to fire here is the more valuable half of this fix. |
| related | [bead:sase-h0][2] | four earlier closed instances of the identical stale-core-floor pattern. If tools/ratchet_core_window is meant to prevent recurrence, its failure to fire here is the more valuable half of this fix. |
| related | [bead:sase-hz][3] | four earlier closed instances of the identical stale-core-floor pattern. If tools/ratchet_core_window is meant to prevent recurrence, its failure to fire here is the more valuable half of this fix. |
| related | [bead:sase-ic][4] | four earlier closed instances of the identical stale-core-floor pattern. If tools/ratchet_core_window is meant to prevent recurrence, its failure to fire here is the more valuable half of this fix. |
| related | [bead:sase-j6][5] | sase-j6 tracks the same failing node (test_post_close_plus_one_badge_marker_search_and_json_agree) as a full-parallel-lane flake. This bead is the separate deterministic cause for PyPI-resolved environments; fixing the floor may or may n... |
| related | [bead:sase-km][6] | the fifth-instance stale-core-floor bead, closed 2026-08-12. Its close reason established that 90912ad7d moved floor-window ownership to the release-branch ratchet, and separately recorded the probe_core_floor could_not_determine/PEP 695... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-d7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-h0/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-hz/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ic/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j6/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-km/README.md

<!-- sase:links:end -->

## Description

pyproject.toml declares sase-core-rs>=0.24.0,<0.25.0 and uv.lock resolves 0.24.0, but epic sase-ix's search indexing landed in sase-core commit 4f09d2774 ('feat(beads): search observed_since corroboration evidence'), which is first contained in tag v0.24.1 (verified today: 'git tag --contains 4f09d2774' -> v0.24.1, v0.24.2, v0.24.3, v0.24.4). IMPACT: any environment that resolves sase-core-rs from PyPI rather than building from a linked sase-core checkout -- notably a fresh workspace with no linked core -- cannot 'sase bead search' an observed_since timestamp, so post-close +1 corroboration that 'sase bead show' and 'sase bead list --status closed' both render is invisible to search. tests/test_bead/test_plus_one_presentation.py::test_post_close_plus_one_badge_marker_search_and_json_agree is the node that exposes it. sase-ix.5.land diagnosed this and declined to file a task on the assumption that tools/ratchet_core_window would raise the floor automatically once 0.24.1 published; 0.24.4 is now out and the floor is still 0.24.0, so the ratchet did not run. SCOPE: raise the pyproject floor past 4f09d2774, regenerate uv.lock, and check why ratchet_core_window did not fire -- this is the fifth instance of the same stale-floor pattern (sase-d7, sase-h0, sase-hz, sase-ic).

## Notes

[2026-08-11T10:22:25Z · xr] RELATED: sase-j6 — sase-j6 tracks the same failing node (test_post_close_plus_one_badge_marker_search_and_json_agree) as a full-parallel-lane flake. This bead is the separate deterministic cause for PyPI-resolved environments; fixing the floor may or may not clear sase-j6's parallel-lane signature.

[2026-08-11T10:22:40Z · xr] RELATED: sase-d7, sase-h0, sase-hz, sase-ic — four earlier closed instances of the identical stale-core-floor pattern. If tools/ratchet_core_window is meant to prevent recurrence, its failure to fire here is the more valuable half of this fix.

[2026-08-25T21:59:05Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j6

[2026-08-25T21:59:06Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-d7

[2026-08-25T21:59:07Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-h0

[2026-08-25T21:59:09Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-hz

[2026-08-25T21:59:10Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ic

## +1 Evidence

> **+1** by `xz` · 2026-08-11 09:17:08 EDT
> **Observed since:** 2026-08-11 08:39:32 EDT
>
> Independent recurrence during fold_restore_preview verification on 2026-08-11: both just check and just check-full passed, but core-floor-probe reported stale_actionable because declared sase-core-rs floor 0.24.0 is missing published capabilities through v0.24.5, including canonical_pull_request_url and plan_external_pr_import. This confirms the stale-floor/ratchet gap is broader than the original observed_since v0.24.1 case.

> **+1** by `sase-jd.land` · 2026-08-11 13:10:24 EDT
> **Observed since:** 2026-08-11 12:42:33 EDT
>
> Independent recurrence while landing epic sase-jd on 2026-08-11 in workspace sase_11 at HEAD eadb54323. 'tools/probe_core_floor --advisory' now reports stale_actionable (not blocked_unpublished): declared floor sase-core-rs==0.24.0 is missing 5 published capabilities -- bead_external_ref_migration_sql and bead_needs_external_ref_migration (sase-core 730a78f, first in v0.24.4), canonical_pull_request_url and plan_external_pr_import (sase-core f5aa4d1, first in v0.24.5), and vcs_log_wire_schema_version (459bbc6, v0.22.0). Four of the five are epic sase-jd's own capabilities, so a PyPI-resolved install at the declared floor raises AttributeError from require_rust_binding the first time the external_pr_mirror chop or a bead external_ref migration runs. Confirms this is not limited to observed_since: the floor has now been stale across three separate feature landings. 'tools/ratchet_core_window --report-only' cleanly produces the 0.24.6 diff, so the tool works when invoked -- the unanswered half of this bead remains why it never fires on its own.

> **+1** by `sase-k0.land` · 2026-08-12 12:42:49 EDT
> **Observed since:** 2026-08-12 12:32:06 EDT
>
> Proposed by sase-k0.1 and independently reproduced during sase-k0 landing on 2026-08-12 at HEAD 95a9b4575: tools/probe_core_floor reports stale_actionable for declared sase-core-rs==0.24.0 with 34 missing published capabilities, including bead_needs_external_ref_migration first released in v0.24.4. This is the same stale published-floor/ratchet defect; no new task created.

## Lineage

```mermaid
flowchart TD
    n0["sase-jj: sase-core-rs floor is 0.24.0 but observed_since bead-search indexing shipped in 0.24.1 [closed]"]
```

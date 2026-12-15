# Bead: sase-1k0 — test\_watchdog\_stops\_unjoined\_run\_when\_starter\_dies fails under the loaded check lane, passes on re-run

[Bead Pages](../README.md) / sase-1k0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jm.3.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1jm.3.1.land.md) · **Size:** large
**Created:** 2026-10-11 19:09:22 EDT · **Closed:** 2026-10-26 13:59:45 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1jk][1] | Sibling watchdog test in the same sase tool detach/join area that also fails only under the loaded check lane; likely shares load-sensitive timing. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1jk/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/tool/test_detach.py::test_watchdog_stops_unjoined_run_when_starter_dies`
- **Repro:** `sase tool run check (full lane under host load)`

Failed once in sase tool run check 9c43d3572ffccbeefcc15c66b36b8aa6 on 2026-10-11 during sase-1jm.3.1.6 work (host heavily loaded; phase touched unrelated Archive TUI code only), then passed when re-run in isolation on the same tree. Fail rate unknown (1 observed failure); not reproduced serially. Retrieve the failing output with: sase tool show 9c43d3572ffccbeefcc15c66b36b8aa6 -l

## Notes

[2026-10-26T17:59:45Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Its 10-10 retained log shows 'tool run store is busy: database is locked' from _settle_run_id, which 0a1bdf5279 (10-13) made busy-tolerant; last failure 10-11.

## Lineage

```mermaid
flowchart TD
    n0["sase-1k0: test_watchdog_stops_unjoined_run_when_starter_dies fails under the loaded check lane, passes on re-run [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1r5.1.4][1] | Check whether the existing loaded-lane watchdog flake task tracks this check failure | 1 |
| read-by | [agent:sase-1r5.1.land][2] | Check whether the Muse watchdog flake proposed by sase-1r5.1.4 is already tracked | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.4/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1r5.1.land/README.md

<!-- sase:referenced-by:end -->

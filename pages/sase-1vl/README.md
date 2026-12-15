# Bead: sase-1vl — test\_global\_state\_leak\_detector nested-pytest nodes hit 60s subprocess timeouts under the loaded full lane

[Bead Pages](../README.md) / sase-1vl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1vd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vd.land/README.md) · **Size:** large
**Created:** 2026-11-26 19:16:11 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1vz][1] | Same leak-detector nested-pytest file and loaded-lane class; sase-1vl is 60s timeouts on different nodes, this is a sibling xdist temp leftover failing ret==0 |
| related | [bead:sase-t6][2] | Same test file and loaded-lane flake class; sase-t6 is a different node (thread-count snapshot), so merge only if a shared root is shown |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1vz/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-t6/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-1vd.4--1 (PROPOSED FOLLOW-UP note #2) of epic sase-1vd; filed by the sase-1vd land agent.

The phase's `sase tool run check` full lane failed only on two nodes in `tests/test_global_state_leak_detector.py`, both as 60 s subprocess timeouts under xdist load (worker gw5):

- `tests/test_global_state_leak_detector.py::test_fail_on_poison_mode_fails_pytest_on_poison`
- `tests/test_global_state_leak_detector.py::test_protocol_drain_clears_refresh_thread_restarted_after_fixtures`

Both passed 3/3 in isolation on the phase tree and on the clean base tree. The whole detector file plus the phase's new tests also passed together under `-n 4` (38 passed). The phase diff (question pane cues) touched no leak-detector code.

The phase attributed these to sase-t6. The land agent did not treat them as a duplicate: sase-t6 tracks a different node (`test_snapshot_includes_live_config_token_refresh_threads`) failing on thread-count state, while these are nested-pytest subprocess timeouts. If triage finds a shared root (host load starving the nested pytest subprocess), merge them.

Investigate whether the nested-pytest subprocess these nodes spawn needs a load-aware budget or a semantic wait, rather than only raising the 60 s timeout.

---

\## Flake report

- **Test:** `tests/test_global_state_leak_detector.py::test_fail_on_poison_mode_fails_pytest_on_poison`
- **Repro:** `sase tool run check (full lane under xdist load); isolated: .venv/bin/python -m pytest tests/test_global_state_leak_detector.py -q`

1 full-lane failure of both test_fail_on_poison_mode_fails_pytest_on_poison and test_protocol_drain_clears_refresh_thread_restarted_after_fixtures (60s subprocess timeouts, gw5) during sase-1vd.4--1 on 2026-11-26; 3/3 isolated passes on the phase tree and on the clean base; 38 passed with the file under -n 4. Not reproduced serially.

## Lineage

```mermaid
flowchart TD
    n0["sase-1vl: test_global_state_leak_detector nested-pytest nodes hit 60s subprocess timeouts under the loaded full lane [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1vy.land][1] | Check whether these leak-detector/config-token beads were caused by or should integrate with epic sase-1vy phase 1 | 1 |
| read-by | [agent:toobig-av.test_recovery_claims.0][2] | Need the named possible owner of the NEW leak-detector check failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1vy.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-av.test_recovery_claims.0/README.md

<!-- sase:referenced-by:end -->

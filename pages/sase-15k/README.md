# Bead: sase-15k — test\_guard\_wiring\_fails\_a\_leaking\_test\_but\_not\_a\_monkeypatched\_one fails under a heavily loaded just check, passes in isolation

[Bead Pages](../README.md) / sase-15k

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-14n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-14n.land.md) · **Size:** large
**Created:** 2026-09-21 14:28:57 EDT

## Description

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

---

\## Flake report

- **Test:** `tests/test_tmp_env_leak_guard.py::test_guard_wiring_fails_a_leaking_test_but_not_a_monkeypatched_one`
- **Repro:** `.venv/bin/python -m pytest -q tests/test_tmp_env_leak_guard.py`

Proposed by phase sase-14n.12 (PROPOSED FOLLOW-UP #1), filed by the sase-14n land agent. On 2026-09-20 the recorded check run 45eb5cda0623db2456752cfd945d1ca1 (just check under heavy host load, load average 44+; 44232 passed) failed this node together with three other unrelated nodes. The phase agent reran it in isolation on the same tree and it passed. The phase diff (gate-shell continuation mode in src/sase/notification_gates/model_request.py and validation.py) does not touch this code. Observed fail rate: 1 failure under the loaded full lane, 0 in isolation.

## Lineage

```mermaid
flowchart TD
    n0["sase-15k: test_guard_wiring_fails_a_leaking_test_but_not_a_monkeypatched_one fails under a heavily loaded just check, passes in isolation [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:toobig-b9.test_axe_chop_escalation.0--1][1] | Triage named it as possible owner of the tmp_env_leak_guard timeout in ToolRun ef9dccc1 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.toobig-b9.test_axe_chop_escalation.0.md

<!-- sase:referenced-by:end -->

# Bead: sase-12l — Monitor follow-up tests assume pid-fd spawn even when detach\_scope uses systemd-run pid files

[Bead Pages](../README.md) / sase-12l

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0mm--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0mm.md) · **Size:** medium
**Created:** 2026-09-18 04:18:21 EDT · **Closed:** 2026-10-26 13:48:09 EDT

## Description

While landing sase-11y.2.1, monitored just check-full pmztzxqgca9a failed inside the pytest test-cost lane with 48 monitor/followup/resume/capacity failures plus completion snapshot drift. The monitor-specific cascade is reproducible outside the monitor and is unrelated to service/supervision/procs config foundations: the focused service regression batch already passed 90 tests, and the failures are in monitor continuation test infrastructure. Fix by making the fake supervisor spawn helpers support both --pid-fd and --pid-file, or force SASE_DETACH_SCOPE_DISABLE in the relevant tests, then rerun the named monitor/fakey follow-up subsets.

---

\## Bug

- **Location:** `tests/monitor/_followup_fixtures.py, tests/monitor/test_continuation_delivery.py, tests/monitor/_resume_fixtures.py, tests/fakey/test_monitor_capacity_e2e.py, tests/fakey/test_pipe_e2e.py; src/sase/procs/spawn.py`

Run .venv/bin/pytest tests/shells/test_followup_vcs_preallocation.py::test_monitor_followup_forwards_recorded_vcs_ref -q on a host where detach_scope selects systemd-run. It fails with IndexError: tuple index out of range in tests/monitor/_followup_fixtures.py::fake_popen because src/sase/procs/spawn.py passes --pid-file and pass_fds=(), while the fixture unconditionally reads pass_fds[0] and writes a --pid-fd payload. The full monitor pmztzxqgca9a showed the broader cascade across monitor follow-up/resume/capacity tests.

just check-full cannot produce a clean landing signal on current athena for unrelated epics; monitor-continuation tests fail before test-cost budget evaluation, obscuring real landing failures and forcing every land agent to triage the same pid-file fixture mismatch.

## Notes

[2026-10-26T17:48:09Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. The leak that let detach_scope pick systemd-run inside tests is closed. tests/conftest.py:150-165 autouse-sets SASE_DETACH_SCOPE_DISABLE/SASE_AXE_DISABLE_SYSTEMD_SCOPE for the whole session (86458d2607), and 9cfa200675 (2026-09-19) keeps those keys out of the per-test env-snapshot restore so they cannot be dropped. The named node (moved to tests/turns/test_followup_vcs_preallocation.py::test_monitor_followup_forwards_recorded_vcs_ref) passes today even with the variable unset in the parent env.

## Lineage

```mermaid
flowchart TD
    n0["sase-12l: Monitor follow-up tests assume pid-fd spawn even when detach_scope uses systemd-run pid files [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:159--1][1] | Check whether the test failure about monitor supervisor spawning duplicates today's repeated failures | 1 |
| read-by | [agent:sase-16k.land][2] | Need the candidate report | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.159.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-16k.land/README.md

<!-- sase:referenced-by:end -->

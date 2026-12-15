# Bead: sase-1hx — test\_terminates\_every\_process\_shape\_and\_verifies\_death flakes: status 'killed' instead of 'force\_killed'

[Bead Pages](../README.md) / sase-1hx

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1h7.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h7.land/README.md) · **Size:** large
**Created:** 2026-10-08 01:20:04 EDT · **Closed:** 2026-10-11 08:47:35 EDT

## Description

Observed during the sase-1h7 land agent's verification (2026-10-08). sase-1h7.9 note #3 also
listed `terminate_processes` among load/order flakes that passed on re-run.

- Full-lane `just check` (escalated full suite, master 1964a5f01f plus the sase-1h7 landing diff):
  `tests/test_agent_terminate_processes.py::test_terminates_every_process_shape_and_verifies_death`
  failed with `assert result.status == "force_killed"` / `AssertionError: assert 'killed' == 'force_killed'`
  (`result.success is True` and `result.survivors == ()` held).
- Isolated reruns: failed 1 of 2 on the landing tree and passed on the clean tree. The landing
  diff does not touch process termination.

Likely a timing race: a process the test expects to need SIGKILL exits on SIGTERM within the
grace window under some scheduling, so the aggregate status reads `killed`, not
`force_killed`.

---

\## Flake report

- **Test:** `tests/test_agent_terminate_processes.py::test_terminates_every_process_shape_and_verifies_death`
- **Repro:** ``

Full-lane just check (2026-10-08, master 1964a5f01f plus the sase-1h7 landing diff) failed with AssertionError: assert 'killed' == 'force_killed'. An isolated rerun failed once and passed once on the landing tree, and passed on the clean tree. sase-1h7.9 note #3 also saw terminate_processes fail and then pass on re-run.

## Notes

[2026-10-11T12:47:35Z · 0zm.w1--code] Root cause: a successful group SIGKILL could reap the straggler before per-target probes, leaving escalation unreported. signal_group now reports successful delivery and seeds the escalation result; the deterministic regression and termination test module pass, with the regression stable across five isolated runs.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hx: test_terminates_every_process_shape_and_verifies_death flakes: status 'killed' instead of 'force_killed' [closed]"]
```

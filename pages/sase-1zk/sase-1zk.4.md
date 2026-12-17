# Bead: sase-1zk.4 — Triage names the owning bead under load

[Bead Pages](../README.md) / [sase-1zk](README.md) / sase-1zk.4

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6y.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6y.plan.md) · **Assignee:** `sase-1zk.4` · **Size:** medium
**Created:** 2026-12-16 10:37:03 EST · **Closed:** 2026-12-16 15:01:36 EST
**Plan:** [202612/master\_gate\_green\_codex\_cliff\_round.md](https://github.com/sase-org/sase--plans/blob/main/202612/master_gate_green_codex_cliff_round.md)

## Description

triage-owners: sase-1zd gives owner-candidate lookup its own budget or runs gatherers concurrently; sase-1yt adds bob-sase-* to the tmp-leak guard.

## Notes

[2026-12-16T19:15:36Z · sase-1zk.4] sase-1zd: owner-candidate gatherer now starts concurrently with ancestry/baseline/selection and has a reserved 3.0s slice (`_TRIAGE_OWNER_GATHERER_SECONDS`). Earlier gatherers can no longer consume its budget. No sase-core cache.

Failing-before: on this tree at a2bf0a67d0, `gather_owner_candidates(<workspace>)` took 1.501s cold (352 candidates) — over the old 1.0s per-gatherer cap. Bead evidence was 13/60 failed checks with `triage owner candidates timed out`.

Passing-after:
- `.venv/bin/python -m pytest tests/tool/test_triage_inputs_executor.py tests/test_tmp_leak_guard.py` → 29 passed, including `test_slow_earlier_gatherer_cannot_starve_owner_matching` (overlap) and `test_gatherer_timeout_stores_diagnostic_and_keeps_exit_code` (exit code unchanged).
- Injected failure of `tests/ace/tui/test_refresh_warmup_gc.py::test_auto_refresh_merge_live_hints_and_warmup_release_obsolete_payloads` (ToolRun 5abd5d616e2b0efce9dffe5ebca3e583, isolated SASE_HOME, real owner projection): `UNKNOWN … possible owner sase-1v2` (`matched_on: location`), class stayed UNKNOWN, exit 9. Warm gather was 0.130s.

sase-1yt: added `bob-sase-*` to `FOREIGN_ENTRY_PATTERNS`; `test_bob_sase_packaging_scratch_from_other_processes_is_ignored` covers the five names from the bead (dist/gate/smoke/venv/venv-master).

Task beads sase-1zd and sase-1yt left ready for the lander. No `--epic-symbol` leftovers.

[2026-12-16T20:01:36Z · sase-1zk.4--mon-0] Closed by explicit `sase stitch create -B close` after create_commit landed 68dbe1a9b2 ("fix(tool): keep owner-candidate triage from starving under load"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-1zk.4` if more work remains.

## Dependencies

- **Depends on:** [sase-1zk.3](sase-1zk.3.md) ✓ · ⧖ 2026-12-16
- **Blocks:** [sase-1zk.5](sase-1zk.5.md) ✓ · ⧖ 2026-12-16

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1zk.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.4.md) | [sase-1zk.4](sase-1zk.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`68dbe1a`](https://github.com/sase-org/sase/commit/68dbe1a9b2b01d71673097dddd97cc6668f27f4c) | fix(tool): keep owner-candidate triage from starving under load | [sase-1zk.4](sase-1zk.4.md) | 2026-12-16 15:00:56 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1zk.land][1] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1zk.land.md

<!-- sase:referenced-by:end -->

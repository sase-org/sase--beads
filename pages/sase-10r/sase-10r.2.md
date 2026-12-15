# Bead: sase-10r.2 — Runner-exit scratch cleanup and low-free-space pressure reaping

[Bead Pages](../README.md) / [sase-10r](README.md) / sase-10r.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.0l` · **Assignee:** `sase-10r.2` · **Size:** medium
**Created:** 2026-09-14 06:56:22 EDT · **Closed:** 2026-09-14 11:30:21 EDT
**Plan:** [202609/apollo\_disk\_reclaim\_1.md](https://github.com/sase-org/sase--plans/blob/main/202609/apollo_disk_reclaim_1.md)

## Previously Closed

> ↺ Closed 2026-09-14T12:11:18Z · done
>
> (none)
>
> Reopened 2026-09-14T14:54:30Z by `sase bead open`

## Description

agent-scratch-exit-cleanup: remove the runner's launch-assigned cargo-targets and agent-tmp directories at exit, and use a 1h pressure min age whenever the free-space floor is breached regardless of which pressure trigger fired, with tests.

## Notes

[2026-09-14T12:10:20Z · sase-10r.2] PROPOSED FOLLOW-UP: unrelated full-suite verification failures after core-identity escalation — investigate shell substrate stale monitor/start.py audit, gate singleton mount ordering, AF_UNIX socket path length under long workspaces, unquoted sys.executable in commit-hook test, and /tmp symlink path expectation on macOS.

[2026-09-14T12:11:18Z · sase-10r.2] Implemented runner-exit managed scratch cleanup and low-free-space pressure age change. Verified: .venv/bin/python tools/run_pytest fast tests/test_managed_tmp_reaper.py tests/test_run_agent_runner_scratch_cleanup.py tests/test_axe_chop_output_contract.py::test_managed_tmp_reap_emits_noop_summary tests/test_axe_chop_output_contract.py::test_managed_tmp_reap_emits_action_summary tests/test_agent_artifact_directory_operation_audit.py::test_artifact_directory_operation_sites_are_reviewed (42 passed); targeted stale audit/terminology rerun (6 passed); just fmt-py-check; just _lint-ruff; just _lint-symvision. Also ran just check: lint gates passed, then test-scoped escalated to full suite due core-identity-changed and failed unrelated tests recorded as PROPOSED FOLLOW-UP.

[2026-09-14T14:54:54Z · 0kk--code] Reopening: this phase was closed as done, but its changes did not reach master. There is no landed commit referencing sase-10r.2, and commit 6a60ee5fb7 from sase-zw.8.1 replaced the Python reaper implementation that the original phase edited. This turn is completing the phase by putting the low-free-space pressure min-age rule in the Rust managed-tmp owner and adding liveness-guarded runner-exit cleanup for launch-assigned scratch.

[2026-09-14T15:30:21Z · 0kk--code] Completed the previously-missing phase work. Landed liveness-guarded runner-exit cleanup for launch-assigned managed scratch: launches export SASE_LAUNCH_SCRATCH_KEY; runner cleanup removes only matching cargo-targets/<key> and agent-tmp/<key> direct children, skips monitor/gate handoffs and missing procfs, keeps both trees if any live same-uid procfs environ/cwd reference remains, and never raises. Landed Rust-owned managed-tmp low-free-space pressure age: additive request field pressure_low_free_space_min_age_seconds, config managed_tmp.pressure.low_free_space_min_age_seconds default 3600, effective pressure age min(base, low-space) whenever the free-space floor is breached, result field pressure_effective_min_age_seconds, and chop summary pressure_min_age_seconds. Python remains a thin adapter. Docs/schema/default_config/tests updated. Verification: just install passed; core focused cargo test -p sase_core managed_tmp passed (17 managed_tmp tests); focused Python run passed (106 passed). Core just check is blocked by unrelated clippy::too_many_arguments in crates/sase_core/src/procs/runtime.rs:evaluate_candidate; main just check is blocked by unrelated Symvision findings continuation_protected_dirs and iter_ace_run_month_dirs after earlier gates passed; both routed to active Green CI epic sase-10w. sase-core-revision.txt intentionally not edited; normal ratchet-core-revision flow is still pending after the core commit publishes.

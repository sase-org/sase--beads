# Bead: sase-1yx.2.1.5 — Agent-opened sase checkouts build a current sase\_core\_rs

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.5

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.5` · **Size:** medium
**Created:** 2026-12-15 16:01:36 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

core-freshness: dev-6; install-venv in an agent-opened sase checkout builds sase_core_rs from sase-core at or past sase-core-revision.txt, or fails loudly; never silently installs an older binding.

## Notes

[2026-12-16T00:47:14Z · sase-1yx.2.1.5] REPRO (before fix): fresh sase clone at d918356a4c laid out as an agent-opened external checkout (<host>/sase/repos/external/projects/sase, no sase-core beside it, no SASE_CORE/linked core env, i.e. a host such as dev/bob-cli/actstat that does not link sase-core). `sase tool run -- just install-venv` succeeded in 9.3s with no warning and installed the published sase-core-rs 0.44.2 wheel; sase-core-revision.txt pins 97430698 (core 0.46.6). tools/validate_sase_core_rs: 19 missing bindings (prompt_capture_audience_decision, normalize_question_copy, memory_audit_query, artifact_read_audit_query, finalizer_provenance_id, select_unscanned_coverage, project_tag_clusters, bead_triage_owner_candidates, decide_local_command_trust, ...). Full `just test` on that venv: ~3,700 F of ~66k (far more than the ~13 dev-6 saw, because the published pin now lags further), then hung at 99% and was stopped. Binding subset (10 files: config_local_trust{,_management}, project_tag_clusters, unscanned_writes_{finish,guard}, memory/test_memory_audit_query, test_core_facade/test_question_copy_facade, tool/test_triage_owner_candidates, test_artifact_read_log, agents_sync/test_capture_privacy_notice): 67 failed / 90 passed. AFTER FIX (second identical clone + this phase changes): install-venv printed "Cloned sase-core from https://github.com/sase-org/sase-core.git into sase/repos/linked/sase-core", installed sase-core-rs 0.46.6 built at 97430698, validate_sase_core_rs OK; same subset 167 passed / 0 failed; rerun resolves sase_core_dir to the checkout-local clone even with a host primary-core env.

## Dependencies

- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 0 |

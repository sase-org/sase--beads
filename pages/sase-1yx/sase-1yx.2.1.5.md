# Bead: sase-1yx.2.1.5 — Agent-opened sase checkouts build a current sase\_core\_rs

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.5

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.5` · **Size:** medium
**Created:** 2026-12-15 16:01:36 EST · **Closed:** 2026-12-15 23:00:49 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

core-freshness: dev-6; install-venv in an agent-opened sase checkout builds sase_core_rs from sase-core at or past sase-core-revision.txt, or fails loudly; never silently installs an older binding.

## Notes

[2026-12-16T00:47:14Z · sase-1yx.2.1.5] REPRO (before fix): fresh sase clone at d918356a4c laid out as an agent-opened external checkout (<host>/sase/repos/external/projects/sase, no sase-core beside it, no SASE_CORE/linked core env, i.e. a host such as dev/bob-cli/actstat that does not link sase-core). `sase tool run -- just install-venv` succeeded in 9.3s with no warning and installed the published sase-core-rs 0.44.2 wheel; sase-core-revision.txt pins 97430698 (core 0.46.6). tools/validate_sase_core_rs: 19 missing bindings (prompt_capture_audience_decision, normalize_question_copy, memory_audit_query, artifact_read_audit_query, finalizer_provenance_id, select_unscanned_coverage, project_tag_clusters, bead_triage_owner_candidates, decide_local_command_trust, ...). Full `just test` on that venv: ~3,700 F of ~66k (far more than the ~13 dev-6 saw, because the published pin now lags further), then hung at 99% and was stopped. Binding subset (10 files: config_local_trust{,_management}, project_tag_clusters, unscanned_writes_{finish,guard}, memory/test_memory_audit_query, test_core_facade/test_question_copy_facade, tool/test_triage_owner_candidates, test_artifact_read_log, agents_sync/test_capture_privacy_notice): 67 failed / 90 passed. AFTER FIX (second identical clone + this phase changes): install-venv printed "Cloned sase-core from https://github.com/sase-org/sase-core.git into sase/repos/linked/sase-core", installed sase-core-rs 0.46.6 built at 97430698, validate_sase_core_rs OK; same subset 167 passed / 0 failed; rerun resolves sase_core_dir to the checkout-local clone even with a host primary-core env.

[2026-12-16T04:00:22Z · sase-1yx.2.1.5] PROPOSED FOLLOW-UP: [ci] just check full-suite escalation runs serially for hours — any Justfile or tests/_test_selection_manifest.py edit fires the justfile/selection-tooling rules, and the escalated test (scoped) lane ran pytest -n 1 for 260m 50s on athena (load1 ~40; ToolRun 7f287f1966cfb813e265a9d3dd7b1527), far past one agent turn; the same suite with -n 14 took ~70m.

[2026-12-16T04:00:28Z · sase-1yx.2.1.5] VERIFIED: just check ToolRun 7f287f1966cfb813e265a9d3dd7b1527 — every lint/docs/validation stage green; test (scoped) escalated to the full suite (6158 files) and failed only 3: tests/test_contract_manifest.py (mine: new files carried the contract marker; markers dropped, manifest back to 90, now passing), tests/test_tmp_env_leak_guard.py::test_guard_wiring_fails_a_leaking_test_but_not_a_monkeypatched_one (60s pytester timeout under load; tracked by sase-15k; passes in isolation), tests/tool/test_admission.py::test_admitted_run_executes_its_child_once (triaged FLAKY, sase-1xh; passes in isolation). Post-fix targeted run f0da4cfea42568c43b8b2261aa184bc4 (contract manifest, leak guard, admission, new tool + Justfile tests, justfile_sase_core_dir, justfile_lint_setup, dev_update swap harness) all green. No --epic-symbol entries.

[2026-12-16T04:00:49Z · sase-1yx.2.1.5] core-freshness done. tools/ensure_sase_core_checkout + Justfile wiring (_setup, _install-venv, strict rust-install gate, checkout-local core precedence, stamp-aware _core-overrides-arg) guarantee the venv sase_core_rs is built from a sase-core checkout containing sase-core-revision.txt, refreshing/falling back/cloning, else failing loudly; SASE_CORE_WHEEL and SASE_ALLOW_STALE_CORE=1 unchanged. Repro: agent-opened layout silently installed published 0.44.2 (19 missing bindings; binding subset 67 failed). After: same layout cloned core at pin 97430698, installed 0.46.6, subset 167/167 passed. Tests: 16 tool tests (real git fixtures) + Justfile wiring/integration tests; just check lint stages green, full-suite escalation failed only the contract manifest (fixed) and two tracked flakes (sase-15k, sase-1xh) that pass in isolation. Docs: contribute/development.md, contribute/rust-backend.md. DEV-CLOSE dev-6 recorded on sase-1yx.2.

## Dependencies

- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md) | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`d98be1f`](https://github.com/sase-org/sase/commit/d98be1fec150afda421672431226ae2df99a1d3d) | fix(install-venv): build sase\_core\_rs from a core at or past sase-core-revision.txt | [sase-1yx.2.1.5](sase-1yx.2.1.5.md) | 2026-12-15 23:02:27 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.5][2] | Need the phase scope and design file | 2 |
| read-by | [agent:sase-1yx.2.1.land][3] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->

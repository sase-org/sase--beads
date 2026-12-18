# Bead: sase-1yx.8.1.8.1 — Bob delegation exit proofs for research, plans and private life areas

[Bead Pages](../README.md) / [sase-1yx.8.1.8](sase-1yx.8.1.8.md) / sase-1yx.8.1.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.md) · **Assignee:** `sase-1yx.8.1.8.1.land`
**Created:** 2026-12-17 21:58:12 EST · **Closed:** 2026-12-18 11:27:33 EST
**Plan:** [202612/bob\_real\_mix\_exit\_proofs.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_real_mix_exit_proofs.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md

<!-- sase:links:end -->

## Description

Prove all five real-mix contracts with debug Bob and source SASE in isolated fixtures, including zero private markers on public or shared outputs.

## Notes

[2026-12-18T13:34:18Z · sase-1yx.8.1.8.1.land--1] Follow-up triage (step 3) and land audit before proposing completion tale: (1) All 6 child phases (sase-1yx.8.1.8.1.1-.6) closed done with zero NO COMMIT notes and zero --epic-symbol entries on sase-1yx.8.1.8.1 or sase-1yx.8.1.8; full 63-test sase-bob just e2e passed on integrated heads (sase@f3c0e1ad89, sase-core@8203e7cd / pin 1185cadc, sase-bob@b07d145, bob-cli@e4fcad51, sase-research-artifacts@b9aecfc, chezmoi@33012325, bob-plugins@7e6e494b); chezmoi@33012325 verified read-only with zero drift; post-start drift across sase and bob-cli has no conflicts. (2) PROPOSED FOLLOW-UP triage via /sase_new_task: all 6 child phases proposed the same clean-base sase-bob failure (8 failures in tests/test_harvest.py:177 Harness.claim_plan AttributeError on Request.size + 87.94% coverage < 90%, tool run 1fee911dd3754a547dad2f01bd5576d4) introduced by sibling phase sase-1yx.8.1.5 commit 85289a9; no duplicate task bead exists, so attached as DISCOVERED ISSUE on active parent epic sase-1yx.8.1 (no standalone task bead created). (3) Remaining in-scope proof gaps found during source audit will be finished and landed by a single tier: tale plan: wire bob-plugins scripts/test-ledger-tools-agents-dash.cjs into package.json test:unit so proof-4 npm test actually executes DASH1-DASH7; extend real_sase_routes.py preview parity to assert allowed/visibility/refusal and dispatch-verify all 3 modes x 2 projects plus strict refusal-code matching and unknown-store dispatch refusal; extend real_sase_privacy.py to populate and scan approved_launch.sqlite, draft and verify redo generation-2 FEEDBACK_MARKER isolation, exercise private plan/research return+harvest, assert per-surface coverage, use leak controls on real captured copies, and remove dead _run_legacy_single_project_privacy_proofs; then complete epic sase-1yx.8.1.8.1 and parent phase sase-1yx.8.1.8 closeout.

[2026-12-18T16:24:58Z · sase-1yx.8.1.8.1.land--1] PROPOSED FOLLOW-UP: Fix the clean-base test_entry_points schema failure: tests/test_entry_points.py::test_installed_sase_composes_and_uses_the_plugin_config_schema rejects installed bob_sase with property bob_sase is not allowed. Guarded run 633d0aef9e4c6e594ef1397a629bb2f0 had this plus the eight existing test_harvest failures and 87.94% coverage. The entry-point test, sase-bob schema, and SASE source were unchanged at HEAD. No new task bead per the approved plan.

[2026-12-18T16:27:33Z · sase-1yx.8.1.8.1.land--1] All five exit proofs pass: research default/linker delivery and canonical research-highlights capture; plan tale/epic lifecycle; preview and dispatch parity for direct, plan, and research across both projects with strict refusals; private direct/plan/research return and harvest plus approved_launch and generation-2 redo; full public/shared scans and copy leak controls with zero marker hits. Source-backed just e2e: 63 passed, 883 deselected. bob-plugins npm test: 12,888 unit and 53 perf cases passed; docs:check: 449 passed, 1 skipped. Guarded sase-bob run 633d0aef9e4c6e594ef1397a629bb2f0: ruff, format, mypy passed; pytest 874 passed, 63 skipped, 9 failed, coverage 87.94%. Eight test_harvest failures are already triaged on sase-1yx.8.1; the clean-base test_entry_points schema mismatch is recorded as PROPOSED FOLLOW-UP here; no bead created. Heads: sase f3c0e1ad89, core 8203e7cd, sase-bob 52fbc7b, bob-plugins 7e6e494b, bob-cli e4fcad51, research artifacts b9aecfc, chezmoi 33012325 (no drift). Symvision passed; child and parent phase have zero epic symbols.

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.8.1.land.md) | [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@05c5048`](https://github.com/bobs-org/sase-bob/commit/05c504844ac90e343191c2fb39a4596862e200b0) | test(sase-bob): strengthen real SASE exit proofs | [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) | 2026-12-18 11:30:29 EST |
| sase--plans | [`sase--plans@4adc2b6`](https://github.com/sase-org/sase--plans/commit/4adc2b620ca23b76570979bc5543abce8c2ab358) | docs(plans): mark Bob exit proof plan done | [sase-1yx.8.1.8.1](sase-1yx.8.1.8.1.md) | 2026-12-18 11:36:26 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1yx.8.1.8.1.1][1] | Need parent epic scope and design | 1 |
| read-by | [agent:sase-1yx.8.1.8.1.2][2] | Verify epic DECISIONS compliance before closing child phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.2/README.md

<!-- sase:referenced-by:end -->

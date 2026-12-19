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

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_real_mix_exit_proofs.md

<!-- sase:links:end -->

## Description

Prove all five real-mix contracts with debug Bob and source SASE in isolated fixtures, including zero private markers on public or shared outputs.

## Notes

[2026-12-18T13:34:18Z · sase-1yx.8.1.8.1.land--1] Follow-up triage (step 3) and land audit before proposing completion tale: (1) All 6 child phases (sase-1yx.8.1.8.1.1-.6) closed done with zero NO COMMIT notes and zero --epic-symbol entries on sase-1yx.8.1.8.1 or sase-1yx.8.1.8; full 63-test sase-bob just e2e passed on integrated heads (sase@f3c0e1ad89, sase-core@8203e7cd / pin 1185cadc, sase-bob@b07d145, bob-cli@e4fcad51, sase-research-artifacts@b9aecfc, chezmoi@33012325, bob-plugins@7e6e494b); chezmoi@33012325 verified read-only with zero drift; post-start drift across sase and bob-cli has no conflicts. (2) PROPOSED FOLLOW-UP triage via /sase_new_task: all 6 child phases proposed the same clean-base sase-bob failure (8 failures in tests/test_harvest.py:177 Harness.claim_plan AttributeError on Request.size + 87.94% coverage < 90%, tool run 1fee911dd3754a547dad2f01bd5576d4) introduced by sibling phase sase-1yx.8.1.5 commit 85289a9; no duplicate task bead exists, so attached as DISCOVERED ISSUE on active parent epic sase-1yx.8.1 (no standalone task bead created). (3) Remaining in-scope proof gaps found during source audit will be finished and landed by a single tier: tale plan: wire bob-plugins scripts/test-ledger-tools-agents-dash.cjs into package.json test:unit so proof-4 npm test actually executes DASH1-DASH7; extend real_sase_routes.py preview parity to assert allowed/visibility/refusal and dispatch-verify all 3 modes x 2 projects plus strict refusal-code matching and unknown-store dispatch refusal; extend real_sase_privacy.py to populate and scan approved_launch.sqlite, draft and verify redo generation-2 FEEDBACK_MARKER isolation, exercise private plan/research return+harvest, assert per-surface coverage, use leak controls on real captured copies, and remove dead _run_legacy_single_project_privacy_proofs; then complete epic sase-1yx.8.1.8.1 and parent phase sase-1yx.8.1.8 closeout.

[2026-12-18T16:24:58Z · sase-1yx.8.1.8.1.land--1] PROPOSED FOLLOW-UP: Fix the clean-base test_entry_points schema failure: tests/test_entry_points.py::test_installed_sase_composes_and_uses_the_plugin_config_schema rejects installed bob_sase with property bob_sase is not allowed. Guarded run 633d0aef9e4c6e594ef1397a629bb2f0 had this plus the eight existing test_harvest failures and 87.94% coverage. The entry-point test, sase-bob schema, and SASE source were unchanged at HEAD. No new task bead per the approved plan.

[2026-12-18T16:27:33Z · sase-1yx.8.1.8.1.land--1] All five exit proofs pass: research default/linker delivery and canonical research-highlights capture; plan tale/epic lifecycle; preview and dispatch parity for direct, plan, and research across both projects with strict refusals; private direct/plan/research return and harvest plus approved_launch and generation-2 redo; full public/shared scans and copy leak controls with zero marker hits. Source-backed just e2e: 63 passed, 883 deselected. bob-plugins npm test: 12,888 unit and 53 perf cases passed; docs:check: 449 passed, 1 skipped. Guarded sase-bob run 633d0aef9e4c6e594ef1397a629bb2f0: ruff, format, mypy passed; pytest 874 passed, 63 skipped, 9 failed, coverage 87.94%. Eight test_harvest failures are already triaged on sase-1yx.8.1; the clean-base test_entry_points schema mismatch is recorded as PROPOSED FOLLOW-UP here; no bead created. Heads: sase f3c0e1ad89, core 8203e7cd, sase-bob 52fbc7b, bob-plugins 7e6e494b, bob-cli e4fcad51, research artifacts b9aecfc, chezmoi 33012325 (no drift). Symvision passed; child and parent phase have zero epic symbols.

[2026-12-18T22:00:38Z · 1oe--4] Verification evidence (1oe--4). Closed `done` resolution preserved; ancestors, plan, and rollout untouched.

Revisions (integrated sources at this verification):
- sase-bob `f683b1e1182761a4c1ec89d366525ba47c550595` (`test(e2e): allow consumed-tag snapshots in mixed-store privacy proofs`) on `2f592fa` (`fix(e2e): distinguish missing BOB_E2E_BIN from a cargo-target miss`). Working tree clean; both already on origin/main.
- sase `3bc853335b` (`fix(monitor): pin suffixed session callers to in-process successors`)
- sase-core linked `1a74b02ce2`; CI pin `1185cadcd98db09adf8b8440192869423dfce309`
- sase-research-artifacts `b9aecfc0f9`
- chezmoi `a4467a9c2a`
- bob-cli `e4fcad51d3`
- bob-plugins `0ff2cc93d5`

Proof matcher landed in `f683b1e`: consumed-tag snapshots (null mode + unique title on the same residence after digest change), image embeds on `notes[1]`, bulk warning planted as a one-element list, leak-control scans merge `worker_allowances`, unit isolation in `test_bob_request_warning_leak_control_keeps_worker_allowances`.

Counts:
- Focused `just e2e tests/e2e/test_real_sase_privacy.py -k bob_request`: 3 passed (prior turn).
- Full privacy file: 4 passed in 106s (prior turn, source runtime env).
- Full `just e2e -v`: 66 passed, 895 deselected in 1202.25s.
- `env -u BOB_E2E_BIN sase tool run check`: ruff passed; ruff format 105 files already formatted; mypy success on 37 source files; pytest 895 passed, 66 skipped (e2e), 40 ResourceWarning, 77.96s.

Coverage: TOTAL 89.65% (7902 stmts, 674 miss, 2470 branches, 306 partial) vs `fail_under = 90` in pyproject.toml. coverage.py printed `FAIL Required test coverage of 90.0% not reached`. Check still exited 0 (`just check` = lint + `pytest --cov` without `--cov-fail-under`). Proof edits touch only tests/e2e, Justfile, and conftest; they do not change `src/bob_sase`. Shortfall is in existing src (handoff 62%, harvest 83%, commands 79%) and is unrelated to this proof matcher.

Run IDs:
- monitor `41fd2bybv1nv` (full e2e then check; exit 0; 21m 44s)
- wrapper ToolRun `5c32a9a234623ffda9e9ce4ef4e00834` (ad-hoc `/tmp/bob-privacy-proof-verify-full-e2e.sh`)
- check ToolRun `62805adfc6ff59eb2cd9a4635318948f` (STATE succeeded, TRIAGE pass, 1m 36s)
- prior failed privacy monitor `5w7qgyebf54q` (27 snapshot hits, then leak-control `bob_request_warning` missing its surface; fixed in `f683b1e`)

Leak-control identities (live proof asserted the complete set; Bob surfaces are `shared.bob_cli[*]`):
- `public_store` — captured public working-copy prefix `public.sase.primary.working[`
- `approved_launch_sqlite` — `shared.approved_launch.sqlite.raw`
- `shared_sase_cli` — `shared.sase_cli[`
- `generation2_feedback_fence` — `bead.generation2.description/requested-changes`
- `bob_request_warning` — `shared.bob_cli[bulk].response.warnings[0]` (planted one-element list)
- `bob_request_unrelated_field` — `shared.bob_cli[bulk].response.unrelated_metadata`
- `bob_public_request_row` — `shared.bob_cli[bulk].response.requests[public].snapshot.title`
- `bob_request_stderr` — `shared.bob_cli[bulk].stderr`

Grant/reservation check (live `test_real_privacy_sentinels_cover_return_redo_grants_and_logs` passed):
- `finish_status` closed, `return_outcome` done; plan and research harvest ticks ≥ 2
- `generation2_grant_state` in `{granted, admitted}`; `generation2_reservation_state` nonempty; `generation2_worker_names` nonempty
- private-source refusal `private_source`; observation refused; matching request count 0; public stores unchanged; `no_submit` / `no_new_grants` / `no_new_reservations` true; grant and reservation identity counts > 0
- all scan stages 0 private-marker hits; `negative_controls_detected` true

Failure disposition:
- Historical `tests/test_harvest.py` plus `test_installed_sase_composes_and_uses_the_plugin_config_schema` passed on this check run (full harvest file green; entry-points 8 passed). Prior `--no-cov` reproduction on these integrated sources: 78 passed. Not red.
- Coverage 89.65% < 90% remains a floor miss and is not counted green. It is not an in-scope proof-code failure and did not fail the check ToolRun.
- No remaining uncommitted sase-bob proof edits.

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
| read-by | [agent:1oe--2][1] | Re-read closed privacy proof bead before diagnosing verification failure and appending evidence | 1 |
| read-by | [agent:1oe--3][1] | Re-read closed bead before appending verification evidence | 2 |
| read-by | [agent:1oe--code][1] | Confirm current proof bead status and requirements before implementing the approved plan | 1 |
| read-by | [agent:sase-1yx.8.1.8.1.1][2] | Need parent epic scope and design | 1 |
| read-by | [agent:sase-1yx.8.1.8.1.2][3] | Verify epic DECISIONS compliance before closing child phase | 2 |
| read-by | [agent:sase-1yx.8.1.land][4] | Confirm unexplained planning turn delivered the exit proofs and inspect all delegated notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1oe.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.1/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.8.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md

<!-- sase:referenced-by:end -->

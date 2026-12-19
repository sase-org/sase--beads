# Bead: sase-1yx.8.1 — Bob loop epic 4 · real mix: research and plan modes, Delegate, Agents dash, and life-area opt-in

[Bead Pages](../README.md) / [sase-1yx.8](sase-1yx.8.md) / sase-1yx.8.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.md) · **Assignee:** `sase-1yx.8.1.land`
**Created:** 2026-12-17 15:30:14 EST · **Closed:** 2026-12-19 00:28:17 EST
**Plan:** [202612/bob\_loop\_epic4\_real\_mix.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/bob_loop_epic4_real_mix.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 11 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_epic4_real_mix.md

<!-- sase:links:end -->

## Description

Land #agent_research (lead-only binding, canonical file:explicit registration into the research-highlights / #ref flow), #agent_plan (plan gate as Needs you, child epic as Epic · k/n, opt-in delegated parent close for bob tasks only), Task Card Delegate with route and visibility preview, the Agents dash grouped by delegation, and multi-store private life-area verification — all inert behind default-off switches until rollout-4.

## Notes

[2026-12-18T13:34:11Z · sase-1yx.8.1.8.1.land--1] DISCOVERED ISSUE: Clean-base sase-bob guarded check (env -u BOB_E2E_BIN sase tool run check, tool run 1fee911dd3754a547dad2f01bd5576d4; also reproduced on clean base across child phases sase-1yx.8.1.8.1.1 through sase-1yx.8.1.8.1.6, e.g. 58d7efea5523e99e7addbf9775cbefd1 and 9790877d3d8b1a53a7e5f54488649ef1) fails 8 tests in sase-bob/tests/test_harvest.py and drops unit coverage to 87.94% (below the 90% gate; ruff check/format and mypy pass). Root cause: phase sase-1yx.8.1.5 commit 85289a9 added Harness.claim_plan asserting request.size == 'large' at tests/test_harvest.py:177, but bob_sase.ledger.rows.Request has no size attribute (size lives on the drafted bead/note). Phase sase-1yx.8.1.5 missed the failures because its pytest env had released SASE 0.18.1 lacking sase.bead.approved_launch. Proposed by sase-1yx.8.1.8.1.1-.6 and routed here via /sase_new_task because sase-1yx.8.1 directly introduced the defect and its land agent requires sase-bob check >= 90% coverage.

[2026-12-18T16:57:41Z · sase-1yx.8.1.land] LANDING AUDIT & STEP-3 FOLLOW-UP TRIAGE (sase-1yx.8.1.land):

Verified all 8 phases (sase-1yx.8.1.1..sase-1yx.8.1.8, including child epic sase-1yx.8.1.8.1) closed done, audited post-start drift across sase-core, bob-cli, sase, sase-bob, bob-plugins, and read-only chezmoi (zero live flips, zero sase/memory/ edits), and audited NO COMMIT notes (sase-1yx.8.1.8 note #1 came from sase-1yx.8.1.8--plan spawning child epic sase-1yx.8.1.8.1, which landed all e2e proofs).

Symvision retirement (committed by this land turn): replaced all four sase-1yx.8.1 --epic-symbol rows in sase Justfile with # symvision: https://github.com/bobs-org/sase-bob.git URI pragmas on ResearchReportRecord, ResearchClanStatus, lookup_research_report, and lookup_research_clan in src/sase/agent/host_completion.py (all four actively consumed by sase-bob).

Follow-up triage outcomes (/sase_new_task):
- sase-1yx.8.1.1 #1 (sase-core identical_revalidate_is_cheaper_than_cold_decode timing flake): corroborated via sase bead +1 sase-1vv (+3 independent reports).
- sase-1yx.8.1.2 #1 (bob-cli settled_day_survives_production_reconcile_twice ambient config flake): declined — already fixed in bob-cli@e4fcad51 (bob-cli-109.land).
- sase-1yx.8.1.3 #1 ([memory] sase/memory/sase_beads.md delegated parent close): forwarded verbatim onto sase-1yx.8 (note #3) per Epic 4 rule 6 / umbrella rule 12 and filed ready task(memory) bead sase-20a (size small); zero sase/memory/ edits.
- sase-1yx.8.1.3 #2 (sase GIT_EDITOR=false rebase test failures + sase-1xu): corroborated via sase bead +1 sase-200 (+1 independent report); declined duplicate +1 on sase-1xu (already KNOWN-labeled in ToolRun 2322004bc939a7f14a75dbde1951ed76).
- sase-1yx.8.1.5 #1 (Repair SASE-Bob check environment / SASE 0.18.1): declined — resolved against source SASE 0.19.0 + sase-core-rs 0.46.9 (verified in sase-bob ToolRun e876525a1ba01c04e54bd420701e087a: ruff/mypy clean, 895 passed / 63 skipped / 0 failed).
- sase-1yx.8.1.8.1 #2 (sase-bob test_entry_points.py schema mismatch on pre-6107cd517b sase): declined — resolved by sase@6107cd517b plugin config schema composition (all 8 test_entry_points.py tests pass in ToolRun e876525a1ba01c04e54bd420701e087a).
- sase-1yx.8.1 #1 (DISCOVERED ISSUE: test_harvest.py:177 Request.size & coverage < 90%): test failures resolved by sase-bob@e581c1a (895 passed / 0 failed in ToolRun e876525a1ba01c04e54bd420701e087a), raising coverage from 87.94% to 89.65% (pytest-cov rounds 89.65%->90% for exit 0, while coverage still prints FAIL < 90.0%); pushing strictly >= 90.0% is folded into the landing tale.

Remaining Epic 4 defects handed to landing tale (tier: tale, size: medium):
1. bob-plugins/package.json: wire scripts/test-ledger-tools-agents-dash.cjs (DASH1..DASH7) into scripts.test:unit so npm test runs Agents dash tests.
2. bob-cli/src/native/agents/requests.rs + requests_tests.rs + dispatch_tests.rs: check symlink escape and live_notes(root) membership before fs::read_to_string in request_for_note_line, and add missing Phase-2 unit coverage for request_for_note_line, progress, and report_artifact.
3. sase-bob/src/bob_sase/harvest.py (_map_plan) + tests/test_harvest.py: fix open-epic waiting/failed-phase precedence so a failed phase with a waiting/missing land agent surfaces Failed instead of Running/Checking while preserving Running (Epic · n/n) during the all-phases-done waiting-land window, add unit tests, and bring total coverage strictly >= 90.0%.
The tale finishes all five repo checks + e2e proofs, records ROLLOUT MANIFEST on sase-1yx.8, closes sase-1yx.8.1, runs just symvision, marks plan:202612/bob_loop_epic4_real_mix.md status: done, and closes parent phase sase-1yx.8 inert.

[2026-12-18T17:11:28Z · sase-1yx.8.1.land] LANDING AUDIT ADDENDUM (sase-20b): Plain 'sase tool run check' (ToolRun def02449ec0675c91a9d82e249b237db) passed all 16 pre-symvision stages then failed lint (symvision) because Athena's ~/.cache/symvision/external-repos/git-github.com-bobs-org-sase-bob-* shallow clone stayed frozen at add85a7 (Dec 17 10:00, pre-Epic 4) and symvision 0.1.0 never refreshes cached external repos. Filed task(bug) sase-20b (size small, related to sase-1bj) via /sase_new_task and added a one-shot fresh-cache retry in Justfile:_lint-symvision (only when an external-repo pragma error occurs and SYMVISION_EXTERNAL_REPO_PATHS/CACHE are unset) so stale host caches do not break sase agents on Athena after Epic 4's URI pragmas land.

[2026-12-18T17:58:36Z · research.9p.cdx] DISCOVERED ISSUE: Both research delivery examples added by phase .3 in d8901c9dba supply two refs after one -e. On sase 93822a2202, I generated the non-linker lead and linker delivery instructions from src/sase/bead/work_research.py, extracted each backticked return command, and passed the shlex-split arguments after "sase bead" to an isolated argparse parser with register_bead_return_parser. Both exit 2 with unrecognized arguments: research:<YYYYMM>/<name>/<name>.md. With a second -e before research: both parsed into two evidence values. A worker following the example cannot record its return, so enforced Review may fail despite a registered report. Emit -e for each ref in both paths and parse both rendered examples in tests/test_bead/test_cli_work_research_task.py.

[2026-12-19T00:54:29Z · sase-1yx.8.1.land] LANDING RECHECK — follow-up dispositions for sase-1yx.8.1 (supersedes the pending-work list in notes 2–3). Audited all eight closed/done phases and nested sase-1yx.8.1.8.1 plus six closed/done proof phases. The “NO COMMIT (unexplained)” on .8 is the planner delegating to .8.1, evidenced by the child plan, the real-SASE proof modules and history 9fddcfb..05c5048 in sase-bob, 0ff2cc93 in bob-plugins and the supporting SASE fixes. The parent phase sase-1yx.8 likewise produced this approved plan in the plans store (e4a6fd81c, 7efe7cde8). Neither planner needed a source commit.

Rechecked /sase_new_task searches, recent tasks, active epics and the actual prior reports. No new independent occurrences to count twice.
• sase-1yx.8.1.1 #1 — query-cache timing inversion already corroborated by this lander on sase-1vv. Keep that +1.
• sase-1yx.8.1.2 #1 — decline a new took test flake. bob-cli e4fcad51 isolates the state, config and cache in that test.
• sase-1yx.8.1.3 #1 — forwarded on sase-1yx.8 #3 and filed as ready memory task sase-20a, no memory edits. #2 — rebase under GIT_EDITOR=false already corroborated by this lander on sase-200. The separate native swap flake is tracked as sase-1xu and was KNOWN, no new +1.
• sase-1yx.8.1.5 #1 — decline a new environment ticket. Source SASE 0.19.0 with core 0.46.9 resolves the old 0.18.1 adapter and import failures. sase-1yx.8.1.8.1 #2 — similarly resolved by SASE 6107cd517b composing plugin schemas. Both verified in the integrated run 62805adfc6ff59eb2cd9a4635318948f recorded on that proof epic.
• sase-1yx.8.1.8.1.1 through .6 #1 (all six) — one epic-caused Request.size and coverage report, already attached here as #1. sase-bob e581c1a asserts size on the drafted bead, 895 unit tests passed, but 89.65% is below the required 90%. Restore actual coverage in the landing work. No separate task.
• Cache freshness stays with ready bug sase-20b. The prior note’s workaround and local pragma edits are absent at SASE 3916f0cf32. I removed all four local exemptions and pointed the definitions at their verified external consumer in sase-bob/src/bob_sase/sase_api.py. Default cached validation reproduced the four misses, SYMVISION_EXTERNAL_REPO_PATHS set to the opened sase-bob checkout passed just symvision. Only origin/master still lists the rows before host finalization.
• Epic note #4 resolved by sase-20d.1 in 3916f0cf32, both repeated -e parser regressions pass. The dashboard suite is already in test:unit at 0ff2cc93, so omit duplicate wiring. No live rollout, memory, or chezmoi edits.

[2026-12-19T00:56:54Z · sase-1yx.8.1.land] REMAINING EPIC WORK (all synthetic, no deployment). Audited builds and post-start changes through SASE 3916f0cf32 (pin 941b4303 contains 5ad7af5a), core c362cb16, bob-cli 7ad6be7d, sase-bob f683b1e, bob-plugins 6564c6bc and read-only chezmoi e292fce4. No rollout-4 switches enabled. Active sase-20d.1 fixed #4 and its new turn binding coexists with launch-time .final binding. Preserve the developing claim adapters, schema composition, public-output redaction, legend launch changes and Task Card Type stage. Verified 79 focused SASE tests and 167 focused source bridge tests including entry points. Plugin build:check, 198 card/chip/navigation cases and DASH1–7 passed. Additional probes found the following epic-caused issues. All stay in this landing, no standalone tasks.

1. bob-cli src/native/agents/requests.rs reads before checking canonical containment, ignores canonicalization errors, and omits live inventory membership. Add the phase .2 note/line and sparse-field regressions.
2. sase-bob Harness w

… and 6544 more characters

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md) | [sase-1yx.8.1](sase-1yx.8.1.md) | 3 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`85f9a31`](https://github.com/sase-org/sase/commit/85f9a315996ef906c9306fd1c99120d664dff548) | chore(symvision): replace Bob research exemptions with sase-bob consumer references | [sase-1yx.8.1](sase-1yx.8.1.md) | 2026-12-18 20:27:52 EST |
| sase-bob | [`sase-bob@5928072`](https://github.com/bobs-org/sase-bob/commit/592807265ceefd4f9405b025896e43c780a44ac2) | feat(bob-sase): gate plan and research delegation | [sase-1yx.8.1](sase-1yx.8.1.md) | 2026-12-19 00:36:37 EST |
| sase--plans | [`sase--plans@1d44e99`](https://github.com/sase-org/sase--plans/commit/1d44e997a40f06f00bde4850eab2a44327026d10) | docs(plans): mark Bob real-mix plans done | [sase-1yx.8.1](sase-1yx.8.1.md) | 2026-12-19 00:49:43 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.9p.cdx][1] | Identify owning child for invalid generated -e arguments in research work | 1 |
| read-by | [agent:sase-1yx.10.1.4][2] | Need DISCOVERED ISSUE about clean-base sase-bob guarded check failures | 1 |
| read-by | [agent:sase-1yx.8.1.2][3] | Need parent epic scope and decisions | 1 |
| read-by | [agent:sase-1yx.8.1.3][4] | Need parent epic details and decisions | 2 |
| read-by | [agent:sase-1yx.8.1.4][5] | Check parent epic DECISIONS and notes | 1 |
| read-by | [agent:sase-1yx.8.1.5][6] | Need parent epic decisions and acceptance context for this phase | 1 |
| read-by | [agent:sase-1yx.8.1.6][7] | Need parent epic context and DECISIONS | 1 |
| read-by | [agent:sase-1yx.8.1.7][8] | Need parent epic scope and DECISIONS for phase sase-1yx.8.1.7 | 1 |
| read-by | [agent:sase-1yx.8.1.land][9] | Verify the note numbers and current follow-up outcomes for the tale's closeout | 3 |
| read-by | [agent:sase-1yx.8.1.land--code][9] | Recheck landing follow-up dispositions and newest notes before closing the completed epic. | 9 |
| read-by | [agent:sase-1zz.6.4.1][10] | Check if concurrent agents touch target test files | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.9p.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.10.1.4/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.2/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.3/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.4/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.5/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.6/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.7/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.8.1.land.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zz.6.4.1/README.md

<!-- sase:referenced-by:end -->

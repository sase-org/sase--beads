# Bead: sase-gg — Restore a green CI signal on sase master

[Bead Pages](../README.md) / sase-gg

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.u6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.u6/README.md) · **Assignee:** `sase-gg.land`
**Created:** 2026-08-06 12:26:13 EDT · **Closed:** 2026-08-06 14:59:29 EDT
**Plan:** [202608/ci\_green\_restore.md](https://github.com/sase-org/sase--plans/blob/main/202608/ci_green_restore.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/ci_green_restore.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/ci_green_restore.md

<!-- sase:links:end -->

## Description

CI on sase master passes reliably: the sase_core_rs import defect can no longer poison a pytest-xdist worker, and the two racy ACE TUI tests assert against real synchronization points instead of wall-clock luck.

## Notes

[2026-08-06T18:59:29Z · sase-gg.land] LAND VERIFICATION (sase-gg.land, 2026-08-06, master 8fcc2520f).

=== STEP 1 — PHASE VERIFICATION (read the source and the commits, not just the notes) ===

sase-gg.1 modguard (08f1b28f8) — CONFIRMED. tests/_rust_extension_module_helpers.py evicts sase_core_rs.sase_core_rs via monkeypatch.delitem BEFORE patching or deleting the parent, so both are restored together at teardown and any re-import behind the patch takes the cache-miss path. Counted the call sites myself: 14 test modules import the helper (the 6 named in the plan plus 8 under tests/test_core_facade/), and a repo-wide grep for setitem/delitem(sys.modules, RUST_EXTENSION_...) finds no surviving raw patch site. tests/test_rust_extension_module_helpers.py pins the helper contract rather than the wheel's robustness, so it stays valid on both the current and hardened wheels. Ran the 14 modules plus the helper tests: 271 passed serially AND 271 passed under -n 4 xdist splits, which is where the defect actually manifested.

sase-gg.2 apptitle (18c681ca8) — CONFIRMED. Both on-mount tests now call _wait_for_mount_state_loads(), a 15s-deadline poll on app._mount_state_loads_done — the barrier _startup_loads.py:150 sets in its finally, matching the existing ace_page.py:168 idiom. The sibling test that previously passed for the wrong reason was fixed too, as the plan required.

sase-gg.3 detailrace (7a5a40b14) — CONFIRMED. The test now intercepts page.app.set_timer to capture the debouncer's callback instead of racing the 150ms window (plan-sanctioned option 2). 'assert calls == []' immediately after the two j presses is what pins the contract: no intermediate row-1 load can occur without a timer firing. DEFAULT_DEBOUNCE_S was left alone, per Out of scope. 23 tests across the two repaired files pass.

sase-gg.4 coreinit — PARTIALLY LANDED, see OPEN ITEM below. sase-org/sase-core PR #89 ships an explicit python/sase_core_rs/__init__.py binding the submodule by name; it is still OPEN.

sase-gg.5 verify — CLOSED WITHOUT EVIDENCE; THE LAND AGENT REDID IT. sase bead history shows sase-gg.5 was closed at 18:46:05Z by bbugyi200.athena.u6 with no note and no reason, not by the phase agent. Its chat transcript ends mid-wait on a backgrounded just check-full and a CI monitor, so the phase's exit criteria were never confirmed on the bead. The transcript does record it completing the adverse-timing controls: negative controls reproduce the original race (slow mount loads for apptitle, a real >150ms inter-keypress gap for detailrace) and the repaired tests survive both. I re-ran the phase's gate myself; results below.

=== STEP 1b — EXIT-CRITERIA GATE (equivalent to just check-full) ===
- just check: all 10 lint gates green (fmt python/markdown, keep-sorted, ruff, mypy, pyscripts, changelog, symvision, toobig), SASE validation green, committed plans green, scoped tests green (34 of 2346 files, contexts baseline present).
- Full just test: 26042 passed, 7 skipped, 0 failed in 145.96s. check-full is exactly those lint gates plus this run, so the phase's required gate is satisfied.
- CI, epic's own commit (run 31120622893, sha 08f1b28f8): NOT a real failure. test (3.12), test (3.14) and coverage-contexts all show conclusion 'cancelled' — superseded by the next push at 17:24Z — and visual-test died in 'Set up job' with 'Service Unavailable' (plan Class 1). test (3.13) passed.
- CI, first COMPLETE post-epic run (run 31123018619, sha baebfcd21): every job that acquired a runner is green — test (3.12), test (3.14), coverage-contexts, lint, perf-floors, build-core, published-core-minimum-smoke. The 3.12 coverage leg and coverage-contexts are precisely the legs the NameError storm and the detail-panel race were killing. The two red jobs (visual-test, test (3.13)) failed with 'The job was not acquired by Runner of type hosted', i.e. Class 1 platform failure, not a regression.
- The newest master run (31125302652, sha 8fcc2520f) is still queued after 47 minutes and its sibling Publish/Deploy Docs workflows on the same sha died to the same runner-acquisition failure. GitHub runner capacity is degraded right now; per the plan this is Class 1 and must not be treated as an epic regression.

=== STEP 2 — INTEGRATION WITH POST-EPIC CHANGES ===
Reviewed every commit landed since the epic's first commit (7a5a40b14) plus a15f409dd, which landed between epic creation and the epic's commits:
- a15f409dd (docs(artifact-ref), sase-fq.8) — comments and a docstring only; no interaction.
- baebfcd21 (fix(sdd-store) agents-sidecar degradation) — touches src/sase/sdd, doctor, and SDD tests. Verified its new and modified tests introduce no sys.modules patching and no TUI pilot synchronization, so nothing to route through the epic's helper. Its own 'pin four tests to tmp_path/chdir' change is an ambient-CWD isolation fix in a different subsystem; same spirit, no overlap or duplication.
- 8fcc2520f (feat(ace-tui) FAMILY MEMBERS roster) — adds ACE TUI tests and a PNG golden. Verified its new async tests already synchronize through real barriers (wait_for_startup, wait_for_visual_idle, page.wait_for) rather than bare pilot.pause(), so they do not reintroduce the apptitle/detailrace pattern.
No post-epic commit duplicates, conflicts with, or needs rewiring to what this epic added. The residual bare pilot.pause() calls in tests/ace/tui/test_custom_gate_modal.py are modal-driven, not mount-loads or debouncer synchronization, and are outside this epic's scope.

=== STEP 3 — FOLLOW-UP TRIAGE (every proposal accounted for) ===
1. sase-gg.1's PROPOSED FOLLOW-UP (the plan named only 6 sys.modules modules; 8 more existed) — DECLINED, no bead. The plan is being marked done, so no future agent executes it, and the discrepancy is already durably recorded in sase-gg.1's note and in commit 08f1b28f8's message. Editing a terminal plan's phase text would rewrite the historical record for no reader benefit.
2. sase-gg.4's PROPOSED FOLLOW-UP (sase-core wheel-smoke never exercises the del-sys.modules re-import path) — FILED as task sase-gh (small, ready) via /sase_new_task. Checked all task statuses and the only in-progress epic (this one): not a duplicate of sase-fs, whose remediation is downstream failure reporting in this repo, and not caused by this epic. Its description records that it must land after PR #89 merges, since the check fails against the current package init by design.
3. sase-fs (pre-existing READY task, the downstream symptom: ~850 then 27 sase_core_rs NameErrors on the 3.12 coverage leg) — NOTED with the root cause and the fix, not closed. This epic answers its 'reproduce or explain' half; its 'fail loudly and once instead of 850 times' half (an import smoke check or session-start guard) is still unbuilt, so I left the close decision to owner triage rather than closing another agent's ready task.
4. sase-ge (pre-existing READY task, GitHub Actions platform failures read as false red) — CORROBORATED with a +1 carrying two fresh occurrences. New information beyond the existing report: the failure mode has widened past ci.yml to the Publish and Deploy Docs workflows and to the sase-core repo, so a fix scoped only to ci.yml would leave false red behind; and it has now cost two consecutive epics their landing signal, including sase-gg.5's abandoned verification. No new bead — same underlying issue.
5. Plan Class 1 (GitHub outage) — no bead, per the plan's explicit 'Action: none. Do not file a bead for this class.' Re-ran the two runner-acquisition-failed CI workflows on sase-core PR #89 (31120460060, 31120460122), which is the plan's prescribed response.

=== OPEN ITEM CARRIED PAST THIS CLOSE ===
sase-core PR #89 is still OPEN. Its first CI attempt lost both jobs to 'The job was not acquired by Runner of type hosted'; I re-ran them and they are queued. The sase-gg.4 agent deliberately did not merge because merging triggers release-plz's automated PyPI publish, and I am upholding that: publishing is outward-facing and irreversible and belongs to the project owner. This does NOT block the epic's stated goal — modguard makes this repo immune regardless of which wheel is installed, which is why CI is green today on the published 0.18.4 wheel that still carries the defect. What remains is stopping the defect at its source for every other consumer. Owner action: merge sase-org/sase-core#89 once its CI is green, then work sase-gh.

[2026-08-06T19:03:12Z · sase-gg.land] POST-CLOSE ADDENDUM (sase-gg.land) — two further triage outcomes found while marking the plan file done, neither caused by this epic.

6. THE EPIC'S OWN PLAN FILE IS NOT IN THE PLANS SIDECAR. 202608/ci_green_restore.md exists only in the machine-local ~/.sase/plans/202608/ materialization; it is absent from sase--plans origin/main (confirmed current at eb0985fc via git ls-remote) and carries no create_time or bead_id frontmatter, so archive_plan_file never ran on it. CORROBORATED sase-gc with a +1 rather than filing a new bead — same underlying defect, already tracked, and sase-g4.land recorded the identical situation for its own epic plan. New information contributed: (a) scale — 27 of this month's canonical plan files are missing from the sidecar, 7 of them epic-tier; (b) a second failure signature — every logged 'Failed to archive approved plan' warning today has a matching 'Add SDD files for <plan>' rescue commit from the launch route minutes later, but sase-gg's plan falls in a window with no warning at all and was never rescued despite the epic being launched, so a second path loses plans silently; (c) the launch-route rescue that sase-gc's description credits as the reason this stayed invisible is not sufficient for epic plans.

FOLLOWING sase-g4.land's PRECEDENT, I did not hand-archive the plan — committing to the plans sidecar unasked would destroy the evidence sase-gc needs. status: done was set on the machine-local copy only, per the land instructions.

7. POST-CLOSE SYMVISION: 'just symvision' run after

… and 281 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-gg.1](sase-gg.1.md) | Keep the core extension parent and submodule in sync across sys.modules patches | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-gg.2](sase-gg.2.md) | Anchor the ACE title-refinement tests to the mount-loads sync point | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-gg.3](sase-gg.3.md) | Make the rapid-navigation detail test drive the debouncer deterministically | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-gg.4](sase-gg.4.md) | Harden the generated sase\_core\_rs package init upstream | ✓ closed | small | 2026-08-06 | 0 | 0 |
| [sase-gg.5](sase-gg.5.md) | Confirm the restored signal end to end | ✓ closed | small | 2026-08-06 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-gg: Restore a green CI signal on sase master [closed]"]
    n1["sase-gg.1: Keep the core extension parent and submodule in sync across sys.modules patches [closed]"]
    n2["sase-gg.2: Anchor the ACE title-refinement tests to the mount-loads sync point [closed]"]
    n3["sase-gg.3: Make the rapid-navigation detail test drive the debouncer deterministically [closed]"]
    n4["sase-gg.4: Harden the generated sase_core_rs package init upstream [closed]"]
    n5["sase-gg.5: Confirm the restored signal end to end [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gg.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.1/README.md) | [sase-gg.1](sase-gg.1.md) | 1 |
| [bbugyi200.athena.sase-gg.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.2/README.md) | [sase-gg.2](sase-gg.2.md) | 1 |
| [bbugyi200.athena.sase-gg.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.3/README.md) | [sase-gg.3](sase-gg.3.md) | 1 |
| [bbugyi200.athena.sase-gg.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.land/README.md) | [sase-gg](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7a5a40b`](https://github.com/sase-org/sase/commit/7a5a40b14a04955052275c9d3e2afd4965278dac) | test(ace): make rapid-navigation detail test drive the debouncer deterministically | [sase-gg.3](sase-gg.3.md) | 2026-08-06 12:39:03 EDT |
| sase | [`18c681c`](https://github.com/sase-org/sase/commit/18c681ca80884c8b24b53e9311353a467a934fb6) | test(ace-tui): anchor title-refinement tests to the mount-loads barrier | [sase-gg.2](sase-gg.2.md) | 2026-08-06 12:39:08 EDT |
| sase | [`08f1b28`](https://github.com/sase-org/sase/commit/08f1b28f8477b804e2565db127a41ae8985c2122) | test(core-rust): move the extension submodule with its parent in sys.modules patches | [sase-gg.1](sase-gg.1.md) | 2026-08-06 12:39:55 EDT |

# Bead: sase-th — Repair the red master CI lanes

[Bead Pages](../README.md) / sase-th

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0d8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0d8.md) · **Assignee:** `sase-th.land`
**Created:** 2026-08-25 07:31:59 EDT
**Plan:** [202608/repair\_red\_master\_ci.md](https://github.com/sase-org/sase--plans/blob/main/202608/repair_red_master_ci.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/repair_red_master_ci.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 8 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/repair_red_master_ci.md

<!-- sase:links:end -->

## Description

Every GitHub Actions job on the sase default branch — lint, test (3.12/3.13/3.14), coverage-contexts, and visual-test — passes on a clean master tree, with each failure fixed at its own root cause rather than muted.

## Notes

[2026-08-25T13:24:35Z · sase-t2.land] DISCOVERED ISSUE (sase-t2.land, master 9c5d26eac): tests/sdd_store/test_sidecar_clone.py::test_sidecar_clone_retries_transient_transport_failures still fails on a clean master tree and belongs to this epic's red-lane scope; sase-th.7 will hit it while observing a green master run. It monkeypatches sase.sdd._store_link.time, but commit 51f6369b3 'refactor(sdd): split store-link clone helpers' moved that usage out of _store_link.py, so monkeypatch.setattr raises ModuleNotFoundError: No module named 'sase.sdd._store_link.time'; 'sase.sdd._store_link' is not a package. Reproduced serially: .venv/bin/python -m pytest tests/sdd_store/test_sidecar_clone.py -q gives 1 failed, 30 passed. Fix is to patch the new location of the sleep call rather than the old module attribute. Originally recorded as a PROPOSED FOLLOW-UP on phase bead sase-t2.5 (note 2); routed here rather than to a new task because this epic owns repairing every red master lane at its root cause and no existing task bead covers this node.

[2026-08-25T23:50:09Z · sase-tt.land--2] DISCOVERED ISSUE (sase-tt.land, master f56cf4333 + sase-tt land diff): tests/test_keymaps_display_help.py::test_all_tab_help_guides_show_forward_jump_and_agents_metadata_sections fails deterministically on a clean master tree and belongs to this epic's red-lane scope.

ROOT CAUSE (traced, not inferred): commit 44ce80612 'feat(ace): add section jump targets to metadata fold sections' (plan 202608/metadata_section_jump_targets.md, an unbeaded tale plan) renamed the Agents help label in src/sase/ace/tui/modals/help_modal/agents_bindings.py:61 from 'Cycle metadata through top' to 'Cycle metadata section titles' and did not update the assertion that pins it. tests/test_keymaps_display_help.py:254 still asserts ('Ctrl+J / Ctrl+K', 'Cycle metadata through top') in agent_pairs; that line was last touched by 6d7f47203 (2026-07-16), well before the rename, so the test was simply left behind.

REPRODUCED SERIALLY: .venv/bin/python -m pytest -q -p no:randomly tests/test_keymaps_display_help.py gives 1 failed, 41 passed. Not intermittent -- the assertion compares a literal to a string constant that no longer exists in src/.

FIX: update the expected label at tests/test_keymaps_display_help.py:254 to 'Cycle metadata section titles' (or, if the old wording was the intended UX, revert the label in agents_bindings.py). Only the one node is affected.

ALSO GATING: this node is one of 6 promoted by 'just selection-health --fail-on-new-flake' on this host (evidence records 20260825T214843Z, 20260825T221039Z, 20260825T223150Z, 20260825T223856Z, 20260825T230712Z -- the last from an independent workspace). Routed here rather than to a new task bead because this epic owns repairing every red master lane at its root cause and no existing task bead covers this node, matching how sase-t2.land routed the sidecar-clone node in note #1.

[2026-08-28T19:41:32Z · sase-um.land] INTEGRATION UPDATE from the sase-um land agent (2026-08-28, master 52327ed78): the observability blocker that stalled sase-th.7 is fixed. Epic sase-um landed .github/workflows/master-gate.yml (5d8872f4d), a per-SHA push lane whose concurrency group is master-gate-${{ github.sha }} with cancel-in-progress: false, and moved the ~107-minute exhaustive matrix off the master push path onto the scheduled full.yml (840dd3eb4). Measured over the trailing 24h: 47 completed Master Gate runs against 46 master commits, so 'confirm a green master CI run' is now a producible signal and each failure names exactly one commit. sase-tp (the bug bead recording that this signal was impossible) is closed as resolved by sase-um.

Current red-lane state a sase-th land agent should work from, not the pre-gate picture: Master Gate on master is mostly green (last 50 runs: 39 success, 10 failure, 1 cancelled), with intermittent test-shard failures. Full CI (the heavy lane) is still red -- newest completed run 33167273442 (2026-08-28T11:28-13:11Z) failed visual-test (3 goldens: test_help_panel_keymaps_png_snapshot, test_epic_plan_toast_png_snapshot, test_startup_update_toast_png_snapshot), test (3.13) (test_ace_page_group_rejects_overlapping_checkouts), and coverage-contexts (test_warm_cache_update_display_does_not_walk_artifacts_on_event_loop, test_default_pipe_creates_family_member_with_fork_and_shared_workspace, test_panel_preferred_width_fits_production_description). On the current tip in a clean workspace the four non-visual nodes all pass serially; the three visual goldens fail deterministically. Those remaining red lanes are being carried as sase-um epic work because they hold the v0.17.0 release shut through ci_watch's heavy_lane_not_green condition. Coordinate with that child epic before reworking them here.

[2026-08-30T14:28:36Z · sase-vs.land--1] DISCOVERED ISSUE (sase-vs.land, master 18fa499a3): five tests fail deterministically on a clean master tree and belong to this epic's red-lane scope.

  tests/main/test_init_memory_managed_agents_descriptions.py::test_init_memory_managed_agents_renders_block_long_memory_descriptions
  tests/main/test_init_memory_managed_agents_descriptions.py::test_init_memory_allows_fenced_hash_in_long_memory_description
  tests/main/test_init_memory_managed_agents_frontmatter.py::test_tier2_section_heading_keeps_top_level_long_note_reachable
  tests/main/test_init_memory_plan.py::test_memory_plan_missing_tree_reports_create_actions_without_writing
  tests/main/test_init_onboarding_memory.py::test_bare_init_yes_repairs_unreferenced_long_memory

ROOT CAUSE (traced, not inferred): commit 93b005d99 "feat(amd): render Memory Webs as the final agent-instruction section" (plan 202608/memory_webs_final_section.md, epic sase-vk) moved {{ web_sections }} below Reference Memory in src/sase/amd/templates/AGENTS.template.md. That renumbered Reference Memory from "## 3." to "## 2." and its subsections from "### 3.N" to "### 2.N". The commit updated five test files to match (test_init_memory_glossary.py, test_init_memory_managed_agents_generation.py, test_init_memory_memory_webs.py, test_init_memory_validation.py, test_section_numbers.py) but missed four others, which still pin the pre-move numbering:

  test_init_memory_managed_agents_descriptions.py:115  "### 3.1 `sase/memory/block.md`"
  test_init_memory_managed_agents_descriptions.py:262  "### 3.1 `sase/memory/foo.md`"
  test_init_memory_managed_agents_frontmatter.py:324   "### 3.1 `sase/memory/only.md`"
  test_init_memory_plan.py:46                          "### 3.1 `sase/memory/sase_artifacts.md`"
  test_init_onboarding_memory.py:231-232               "## 3. Reference Memory" / "### 3.1 `sase/memory/cli_rules.md`"

Fix is the same mechanical edit 93b005d99 already applied to its five siblings: 3.N -> 2.N and "## 3. Reference Memory" -> "## 2. Reference Memory". Compare git show 93b005d99 -- tests/main/test_init_memory_validation.py for the exact shape.

Reproduced serially in workspace clone at master 18fa499a3: .venv/bin/python -m pytest tests/main/test_init_memory_managed_agents_descriptions.py tests/main/test_init_memory_managed_agents_frontmatter.py tests/main/test_init_memory_plan.py tests/main/test_init_onboarding_memory.py -q -p no:randomly gives 5 failed, all AssertionError on the section-number substrings above.

NOT caused by epic sase-vs: none of its six commits (6e0e5860b, 9c5cbeac5, 2bf51641d, 15be5ac47, c507ceab9, 18fa499a3) touch src/sase/amd/ or any init-memory test. Surfaced by sase-vs's just check-full landing gate. Routed here rather than to a new task bead because this epic owns repairing every red master lane at its root cause, the originating epic sase-vk is already CLOSED/done so it cannot be attached there, and no existing task bead covers this node (searched --type task by regex and swept --since 1w --status all; sase-vv and sase-pn are adjacent but are different defects).

[2026-09-21T14:06:03Z · sase-14q] DISCOVERED ISSUE (workspace sase_37, master 3b7cfae6f): just check fails at lint (mypy) on a clean tree with 2 [arg-type] errors in src/sase/dev_update/prebuild.py — lines 134 and 162 pass _run_command where DevCommandRunner is expected; DevCommandRunner.__call__ takes an on_output keyword that _run_command lacks. Reproduced on the pristine tree via git stash: .venv/bin/mypy src/sase/dev_update/prebuild.py reports Found 2 errors in 1 file. fmt, keep-sorted, and ruff pass. Unrelated to sase-14q work (test-helper changes only); belongs to this epic's red-lane scope if CI's lint job covers mypy.

[2026-09-22T20:18:08Z · 1j.w0--code] DISCOVERED ISSUE (bbugyi200.apollo.1j.w0, master 0247b657d): just check fails at lint (symvision) on a clean tree because the Justfile _lint-symvision recipe hardcodes --epic-symbol entries for bead sase-16j.3 (AgentActionChoice, AgentActionChooserModal, GateNotificationIndex), and sase-16j.3 is now CLOSED, so symvision rejects the stale whitelist entries. Reproduced via the lint phase of sase tool run check: Error: --epic-symbol 'sase-16j.3(AgentActionChoice)': bead 'sase-16j.3' is closed. Remove this stale --epic-symbol entry. Fix is to drop or refresh the sase-16j.3 --epic-symbol lines in the Justfile. Routed here rather than to a new task because this epic owns repairing every red master lane at its root cause.

[2026-09-26T18:31:35Z · sase-19x.land] DISCOVERED ISSUE: proposed by sase-19x.8 note #3 and sase-19x.9 note #5; independently reproduced during sase-19x landing on master 7606e5d8c7 with current linked sase-core-rs: serial pytest of test_agent_header_panel.py, test_project_tags.py, test_vcs_project_completion.py, test_axe_lumberjack_config.py, and test_docs_getting_started_providers.py gave 154 passed/2 failed. One distinct untracked red node is tests/ace/tui/widgets/test_agent_header_panel.py::test_expanded_overflowing_header_claims_half_page_scroll (deck scroll_y moved from 0 to 2 when only expanded header should scroll). This already failed on clean pre-card-block base per sase-

… and 3509 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-th.1](sase-th.1.md) | Delete the dead glossary and memory-web symbols | ✓ closed | small | 2026-08-25 | 1 | 1 |
| [sase-th.2](sase-th.2.md) | Refresh the bead CLI note fixtures and assertions | ✓ closed | small | 2026-08-25 | 1 | 1 |
| [sase-th.3](sase-th.3.md) | Re-review the split agent-chat marker-path sites | ✓ closed | small | 2026-08-25 | 1 | 1 |
| [sase-th.4](sase-th.4.md) | Rebaseline the stale ACE PNG goldens | ✓ closed | medium | 2026-08-25 | 1 | 1 |
| [sase-th.5](sase-th.5.md) | Isolate the pooled-alias round-robin cursor from tests | ✓ closed | medium | 2026-08-25 | 0 | 0 |
| [sase-th.6](sase-th.6.md) | Fix the two remaining CI-only test races | ✓ closed | medium | 2026-08-25 | 1 | 1 |
| [sase-th.7](sase-th.7.md) | Integrate, verify, and observe a green master run | ✓ closed | medium | 2026-08-25 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-th: Repair the red master CI lanes [in_progress]"]
    n1["sase-th.1: Delete the dead glossary and memory-web symbols [closed]"]
    n2["sase-th.2: Refresh the bead CLI note fixtures and assertions [closed]"]
    n3["sase-th.3: Re-review the split agent-chat marker-path sites [closed]"]
    n4["sase-th.4: Rebaseline the stale ACE PNG goldens [closed]"]
    n5["sase-th.5: Isolate the pooled-alias round-robin cursor from tests [closed]"]
    n6["sase-th.6: Fix the two remaining CI-only test races [closed]"]
    n7["sase-th.7: Integrate, verify, and observe a green master run [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n1 -.-> n7
    n2 -.-> n7
    n3 -.-> n7
    n4 -.-> n7
    n5 -.-> n7
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-th.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.1/README.md) | [sase-th.1](sase-th.1.md) | 1 |
| [bbugyi200.athena.sase-th.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.2/README.md) | [sase-th.2](sase-th.2.md) | 1 |
| [bbugyi200.athena.sase-th.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.3/README.md) | [sase-th.3](sase-th.3.md) | 1 |
| [bbugyi200.athena.sase-th.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.4/README.md) | [sase-th.4](sase-th.4.md) | 1 |
| [bbugyi200.athena.sase-th.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.6/README.md) | [sase-th.6](sase-th.6.md) | 1 |
| [bbugyi200.athena.sase-th.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-th.land/README.md) | [sase-th](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`5fff948`](https://github.com/sase-org/sase/commit/5fff948a9735e7f613006a10c8cb34ea8c363d88) | fix(memory): retire dead glossary symbols | [sase-th.1](sase-th.1.md) | 2026-08-25 07:47:55 EDT |
| sase | [`18ce1d6`](https://github.com/sase-org/sase/commit/18ce1d6e5056a25b75cde00fe3841b21be88ea8e) | test(agents): review split chat marker paths | [sase-th.3](sase-th.3.md) | 2026-08-25 07:49:59 EDT |
| sase | [`978fc7f`](https://github.com/sase-org/sase/commit/978fc7fd6a07a368a23f4ce6b7888d96ce94e912) | test(ace): deflake plugin latest wait | [sase-th.6](sase-th.6.md) | 2026-08-25 07:54:33 EDT |
| sase | [`436baa7`](https://github.com/sase-org/sase/commit/436baa7c1770d2b05cc471e8032424d86bec8999) | test(beads): refresh structured note CLI fixtures | [sase-th.2](sase-th.2.md) | 2026-08-25 07:58:45 EDT |
| sase | [`442d1d4`](https://github.com/sase-org/sase/commit/442d1d4e733f7095a51b1cbc7187cfe23c156abf) | test(ace): rebaseline stale visual goldens | [sase-th.4](sase-th.4.md) | 2026-08-25 08:09:05 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0pt--code][1] | Need the epic scope to judge causal link for red-master findings | 1 |
| read-by | [agent:0zw--code][2] | Check whether this active epic causally owns the two reported CI flakes | 1 |
| read-by | [agent:19z--code][3] | Check whether the active CI repair epic owns the isolated Rust extension test failure | 1 |
| read-by | [agent:1a8--code][4] | Need notes mentioning the rust extension import test | 3 |
| read-by | [agent:1j.w0--code][5] | Need the epic scope to judge causal link for symvision stale-whitelist failure | 1 |
| read-by | [agent:research.24.final][6] | Check whether the red-master-CI epic already covers the broken core pin ratchet bot | 1 |
| read-by | [agent:sase-19x.11.5.land][7] | Need existing owner and evidence for header-scroll test failure | 1 |
| read-by | [agent:toobig-9q.utils_checkout.0][8] | Check whether the active red-master-CI epic already owns this Rust extension test failure | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0pt.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0zw.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.19z.md
[4]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1a8.md
[5]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1j.w0.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.24.final/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-19x.11.5.land/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9q.utils_checkout.0/README.md

<!-- sase:referenced-by:end -->

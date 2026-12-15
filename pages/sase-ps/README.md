# Bead: sase-ps — Count monitors and post-handoff family shells against max\_running\_agents

[Bead Pages](../README.md) / sase-ps

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.063](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.063.md) · **Assignee:** `sase-ps.land`
**Created:** 2026-08-18 10:20:04 EDT · **Closed:** 2026-08-18 15:30:17 EDT
**Plan:** [202608/monitor\_runner\_slots.md](https://github.com/sase-org/sase--plans/blob/main/202608/monitor_runner_slots.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/monitor_runner_slots.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/monitor_runner_slots.md

<!-- sase:links:end -->

## Description

A running sase agent holds exactly one runner slot for as long as any of its shells is alive — including its monitor proc shells and every agent shell launched after a monitor handoff — so max_running_agents is the real ceiling on concurrent agents on this host, and every surface that reports occupancy agrees with the admission gate.

## Notes

[2026-08-18T19:30:17Z · sase-ps.land] LANDED. All four phases verified against the source and their commits, integration checked, follow-ups routed.

VERIFICATION (step 1). Read every child note and confirmed each against the code and the epic's four commits (63accbfc9 sase-ps.1, 746c80705 sase-ps.3, f9a1afae7 sase-ps.2, 5bb381f4a sase-ps.4).
- count: src/sase/core/runner_slots/_admission.py has the split exactly as planned. is_runner_slot_user_agent_record is documented as admission-only and unchanged; is_runner_slot_occupying_record ignores lineage and is monitor-aware ("started" is a recorded pid when agent_meta.monitor_id is set, otherwise run_started_at); runner_slot_family_key groups by (project_name, agent_family-or-timestamp); running_agent_slot_count charges one slot per family with any occupying serial member plus one per live parallel member. run_agent_wait_slots.py:235 sources running_count from it and the serial-family early return is untouched. running_root_agent_count has no remaining reference anywhere in src/, tests/, docs/, or the Rust crate -- the rename left no second definition of "how many slots are in use", as the plan required.
- display: agent_runner_slots.py reuses the Agents-tab lane projection (sase_agent_status_counts) rather than a third predicate, with a documented narrow supplement for a sequential container whose display status mirrors a terminal child. running_listing._runner_slot_holder_dirs credits one representative shell per serial family and each parallel member, and _is_visible_runner_slot_child now follows occupancy so a post-handoff shell is never missing from sase agent list. The Statistics methodology row and runners legend state the new rule.
- stats: the Rust half is committed on sase-core master as 769b9bc ("fix(agent_stats): count family shells in historical runner occupancy"), not left uncommitted as the phase note warned. agent_runtime.rs carries is_runner_slot_occupying_record, running_agent_slot_count, merge_family_occupancy_intervals, and occupancy_member_start; both crate changelogs list it under [Unreleased]. The sase-core-rs pin stays >=0.27.18,<0.28.0 on purpose: Justfile:112 documents that dev and CI installs build from the checkout and tools/ratchet_core_window moves the published window on the release branch.
- docs: no "serial family follow-ups do not consume slots" claim survives anywhere in docs/ or src/. configuration.md#max_running_agents, ace.md, xprompt.md, llms.md, getting_started.md, troubleshooting/runner-slots.md, monitors.md ("Runner slots"), and default_config.yml all state the occupancy rule and keep holding-a-slot separate from waiting-for-one. The remaining "do not consume" sentences are the correct ones (dependency/time/fork waiters, and a shell parked at QUESTION).
- No feature flag was added, as the plan directed.

LIVE CROSS-SURFACE CHECK. On a busy host: gate running_agent_slot_count = 10; sase agent list -j runner_slots_in_use = 10 across 31 rows, with 10 distinct runner_slot_holders including the monitor sase-pq.land--mon-0 and a post-handoff shell. The gate and the listing agree exactly, which is the property the epic existed to create.

INTEGRATION (step 2). Reviewed every non-epic commit from 63accbfc9 to a2357e214. The two monitor-rendering commits (9102c9efb amber MONITOR phase label, 845253505 settled-monitor gear count) both landed before the display phase and are rendering-only, so they neither duplicate nor conflict with occupancy. Nothing else touches runner slots. Confirmed no surface still computes occupancy independently: integrations/agent_list_entries.py sums the holds_runner_slot flag that running_listing sets from the shared per-family dedup, and axe/chop_policy.py's agent_runners inhibit provider reads that same flag through list_running_agents(), so both inherit the new rule automatically -- which is what makes configuration.md's claim that agent_runners counts "the same population" true rather than aspirational. Every lineage check left in src/ (naming, editor-helper rosters, child summaries, done-row adaptation) is a family lookup, not an occupancy count.

EPIC WORK FINISHED DURING LANDING. just test-visual is excluded from just test, test-cost, check, and check-full, so no phase ever ran it and phase sase-ps.2's plan item to refresh any moved capacity/statistics golden went undone. It had in fact moved: sase-ps.2 rewrote the runners view "Runner" legend from one line to two, making the Statistics pane taller and shrinking its scrollbar thumb, and config_center_statistics_runners_120x40 failed on a 150-pixel diff confined to that thumb. Confirmed the frame was otherwise identical, regenerated the golden, and committed it as da8be0ea9. tests/ace/tui/visual/test_ace_png_snapshots_config_center_statistics.py now passes 16/16.

VERIFICATION RESULTS on master a2357e214 (+ da8be0ea9), after just install: all 105 runner-slot tests pass (test_runner_slots, test_run_agent_runner_slot_capacity, test_run_agent_runner_slots, test_agent_list_runner_slots, ace/tui/test_agent_runner_slots, stats/test_runner_occupancy_parity, fakey/test_runner_slots_e2e, test_running_agents_snapshot, test_agent_list_entries). Full just test: 33525 passed, 13 skipped, 3 failed -- all three owned by in-progress epic sase-pv, see below. Every lint gate passes except symvision, whose only finding is owned by in-progress epic sase-q0, see below. An earlier full run on 88d2a1582 -- a tree carrying all four epic commits and nothing else pending -- was completely clean at 33435 passed, 0 failed.

FOLLOW-UP DISPOSITION. Every PROPOSED FOLLOW-UP from the child beads, plus what landing surfaced:
1. sase-ps.1's stale Justfile --epic-symbol "sase-pq.3(gate_chip_from_action_data)" and the newly-unused symbol behind it: RESOLVED upstream, no bead needed. No sase-pq entry remains in the Justfile and gate_chip_from_action_data now has four non-test callers.
2. sase-ps.3's uncommitted sase-core split: RESOLVED. Committed as sase-core 769b9bc; the pin decision is the documented convention, not an omission.
3. sase-ps.4's mypy red at src/sase/glossary/render.py:74: CORROBORATED on task sase-px with an independent reproduction (+1, now +2 reporters), then FIXED upstream in 959d205ca. mypy is clean at 3455 files.
4. sase-ps.4's symvision red: monitor_row_is_settled was privatized in 54083ca47; project_accent/project_accent_map were CORROBORATED as a DISCOVERED ISSUE on the epic that caused them (sase-pw) and are now resolved there via the sase-pw.8 whitelist entry.
5. NEW task sase-q1 (ready, small, ci): two ACE monitor PNG goldens are mutually stale because 9102c9efb and 845253505 each regenerated only its own new golden against a tree lacking the other's change. Not caused by this epic; neither commit belongs to an active epic, so it is a standalone task.
6. NEW task sase-q2 (ready, medium, bug): the pytest suite gate bounds waiters (SASE_TEST_GATE_TIMEOUT, 45m) but never bounds holders -- reclamation is only flock-on-process-death, so a live-but-wedged run holds its grant forever. Found because one such run (pid 1172645, workspace sase_12) has held 14 of the host's 32 tokens for over 27 hours, stalling this landing's own test runs. Not caused by this epic.
7. tests/ace/tui/visual/test_ace_png_snapshots_axe.py::test_axe_chop_overrun_narrow_png_snapshot, the fourth visual failure: DECLINED as a new task, already owned. In-progress epic sase-jx carries a DISCOVERED ISSUE note for this exact node at the exact same magnitude (38412/809216 changed pixels), caused by its phase sase-jx.4. Cross-referenced from sase-q1 so a golden-regeneration pass knows it is spoken for.
8. The three remaining test failures (tests/feature_flags/test_integrity.py::test_kind_mismatch_when_default_disagrees_with_kind and both tests/completion/test_snapshot.py drift nodes): DECLINED as new tasks, recorded as a DISCOVERED ISSUE on in-progress epic sase-pv, which caused them in 98b27e849/c5a0dcf4a. They fail deterministically in a 2.6s serial run, so they are true failures and not the full-parallel-lane flake task sase-pr describes; I structurally diffed the completion snapshot against the live argparse tree and every difference is under sase flag new.
9. The remaining symvision finding (ledger_path, read_ledger_records in src/sase/logs/workspace_claim_ledger.py): DECLINED as a new task, recorded as a DISCOVERED ISSUE on in-progress epic sase-q0, whose phase sase-q0.1 landed both symbols in 725cdb11d with no consumer and no whitelist entry.

sase bead epic-symbols sase-ps reports no entries, for the epic or any phase.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-ps.1](sase-ps.1.md) | Occupancy rule and live admission gate | ✓ closed | medium | 2026-08-18 | 1 | 1 |
| [sase-ps.2](sase-ps.2.md) | Occupancy parity across ACE and agent listings | ✓ closed | medium | 2026-08-18 | 1 | 1 |
| [sase-ps.3](sase-ps.3.md) | Rust core parity for historical runner occupancy | ✓ closed | medium | 2026-08-18 | 1 | 2 |
| [sase-ps.4](sase-ps.4.md) | Documentation sweep and cross-surface consistency check | ✓ closed | small | 2026-08-18 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-ps: Count monitors and post-handoff family shells against max_running_agents [closed]"]
    n1["sase-ps.1: Occupancy rule and live admission gate [closed]"]
    n2["sase-ps.2: Occupancy parity across ACE and agent listings [closed]"]
    n3["sase-ps.3: Rust core parity for historical runner occupancy [closed]"]
    n4["sase-ps.4: Documentation sweep and cross-surface consistency check [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n1 -.-> n2
    n1 -.-> n3
    n1 -.-> n4
    n2 -.-> n4
    n3 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-ps.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ps.1/README.md) | [sase-ps.1](sase-ps.1.md) | 1 |
| [bbugyi200.athena.sase-ps.2](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-ps.2.md) | [sase-ps.2](sase-ps.2.md) | 1 |
| [bbugyi200.athena.sase-ps.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ps.3/README.md) | [sase-ps.3](sase-ps.3.md) | 2 |
| [bbugyi200.athena.sase-ps.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ps.4/README.md) | [sase-ps.4](sase-ps.4.md) | 1 |
| [bbugyi200.athena.sase-ps.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-ps.land/README.md) | [sase-ps](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`63accbf`](https://github.com/sase-org/sase/commit/63accbfc9979f46e1ee39204f3786a269de8c624) | fix(runner-slots): count monitors and post-handoff shells against max\_running\_agents | [sase-ps.1](sase-ps.1.md) | 2026-08-18 11:02:26 EDT |
| sase-core | [`sase-core@769b9bc`](https://github.com/sase-org/sase-core/commit/769b9bc8fb2195e8deb91a67044f98e937e7448c) | fix(agent\_stats): count family shells in historical runner occupancy | [sase-ps.3](sase-ps.3.md) | 2026-08-18 12:00:26 EDT |
| sase | [`746c807`](https://github.com/sase-org/sase/commit/746c807051fc11b107bec62c475cd738d8716296) | test(stats): assert Rust historical occupancy matches Python slot count | [sase-ps.3](sase-ps.3.md) | 2026-08-18 12:03:38 EDT |
| sase | [`f9a1afa`](https://github.com/sase-org/sase/commit/f9a1afae747f49021ca96a203ca76a8ace3a08e9) | fix(agent): count runner-slot occupancy the same way in ACE and agent listing | [sase-ps.2](sase-ps.2.md) | 2026-08-18 12:07:08 EDT |
| sase | [`5bb381f`](https://github.com/sase-org/sase/commit/5bb381f4a22eb2943a13e4eefcaaae5c34cfd86e) | docs(runner-slots): document serial-family occupancy including monitors | [sase-ps.4](sase-ps.4.md) | 2026-08-18 12:44:05 EDT |
| sase | [`da8be0e`](https://github.com/sase-org/sase/commit/da8be0ea95115c10257fe6e4b9af6f65ba6e744b) | test(visual): rebaseline the Statistics runners golden for the new legend | [sase-ps](README.md) | 2026-08-18 14:44:34 EDT |

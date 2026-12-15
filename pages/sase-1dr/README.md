# Bead: sase-1dr — Memory history: a time axis for SASE memory and agent instruction files

[Bead Pages](../README.md) / sase-1dr

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.3o` · **Assignee:** `sase-1dr.land`
**Created:** 2026-09-30 19:09:13 EDT · **Closed:** 2026-10-01 16:26:29 EDT
**Plan:** [202609/memory\_history.md](https://github.com/sase-org/sase--plans/blob/main/202609/memory_history.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202609/memory_history.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 12 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202609/memory_history.md

<!-- sase:links:end -->

## Description

Every committed version of every SASE memory note, web, strand, and agent instruction file (AGENTS.md plus its provider shims, project and home) can be browsed quickly and understood at a glance. The pager is the single place where history is read, and it can be reached from the Memory panel, a cross-file changes feed, and `sase memory history` (which also has JSON output for agents). Git remains the only store. A disposable, incremental metadata index in sase-core provides the speed. Tracking gaps and dirty states are always visible, never hidden.

## Notes

[2026-10-01T10:24:25Z · sase-1dq.land] DISCOVERED ISSUE (from sase-1dq land verification on clean master 0abe894140; first proposed by sase-1dq.8--1): six check failures trace to this epic. (1) tests/completion/test_kind_coverage.py::test_every_value_slot_is_kinded_choiced_or_hinted: uncaptioned value slot memory/history:at. (2) tests/completion/test_snapshot.py (no_drift + structural_view): the only drifted node is the new sase/memory/history subcommand; regenerate cli_spec.json. (3) tests/main/test_memory_log.py::test_memory_log_json_id_outputs_raw_event: raw event now carries blob_oid and included_blob_oids (as-seen evidence capture). (4) tests/main/test_parser_command_help.py::test_memory_help_marks_primary_command_and_init_alias: memory help now lists history. (5) tests/test_axe_run_agent_runner_started_at.py::TestRunStartedAtRecording::test_home_mode_running_marker_cleanup_updates_artifact_index: setup index update called 4 times, expected 3, after 297faf1d38 (sase-1dr.1) added write_agent_meta in run_agent_runner_launch. (6) just symvision now errors because the Justfile --epic-symbol 'sase-1dr.6(is_hidden_by_default)' and 'sase-1dr.6(label_for)' entries are keyed to closed sase-1dr.6; re-key them to an open sase-1dr phase that consumes them, or resolve the symbols.

[2026-10-01T17:28:30Z · 0uw] green_master_ci_repair: this commit updated the four sase-1dr test pins (items 4-7): memory/history:at completion caption plus cli_spec.json refresh, memory help subcommand list, memory-log JSON blob fields, and fourth artifact-index write.

[2026-10-01T19:36:34Z · sase-1dr.land] LAND TRIAGE (sase-1dr.land, verified on master f28d171585). Every child PROPOSED FOLLOW-UP note and both epic notes have an outcome below.

NEW TASKS
- sase-1dr.12 notes #1-#7 (plan section 18) became: sase-1e5 (memory as seen by agent), sase-1e6 (feed review watermark), sase-1e7 (restore as unpublished draft), sase-1e8 (age lens), sase-1e9 (plain git-file history provider), sase-1ea (path@rev, side-by-side diffs, per-host home history), sase-1eb (commit-graph/Git doctor advice), sase-1ec (memory: decisions strand that the history index is a disposable git-derived cache), sase-1ed (memory: sase_memory_read skill points at sase memory history -f json).
- sase-1dr.5 #3 and sase-1dr.12 #8 (perf budgets) are SPLIT. The Python CLI import overhead is epic-caused and stays as remaining epic work (below). The sase-core per-query cost went to new bug sase-1ee (medium): GIT_TRACE shows 9 git spawns per warm timeline() call, giving sync p50 45.7ms and timeline 75-89ms against the 30ms fresh-check budget. The interactive budget is met: warm version step p95 5.88ms (sase-1dr.6 notes #3 and #5).
- sase-1dr.12 #13 (test_shift_tab_round_trip_preserves_trigger flake) became new flake sase-1e4.

CORROBORATED
- sase-1dr.10 #2 (order-dependent force_reuse launch-seam flake): +1 on sase-1du.
- sase-1dr.12 #13 (busy_cluster flake): +1 on sase-1ak.
- sase-1dr.2 #1, sase-1dr.3 #1, sase-1dr.5 #4 (sase-core clippy-1.95) duplicate ready sase-1an, which sase-1dr.4.1.land already corroborated. No new +1: not independently reproduced this turn.

DECLINED / ALREADY RESOLVED
- Symvision unused-public notes (sase-1dr.1 #1, sase-1dr.5 #6, sase-1dr.6 #2, sase-1dr.8 #1, sase-1dr.9 #1, sase-1dr.11 #1) were resolved by sase-1dn (closed) and a176e70328; just symvision is clean at f28d171585.
- sase-1dr.5 #2 (runner deadlock fix) has landed as sase-core 62788b4, and the sase-core-revision.txt pin 6a341a9 is past it.
- Check-failure notes (sase-1dr.6 #6, sase-1dr.7 #1/#2, sase-1dr.10 #1, sase-1dr.12 #9/#10) and epic note #1 items 1-5 were fixed by a176e70328 (0uw) and sase-1dh. Reran green at HEAD: kind_coverage, cli_spec snapshot, memory_log, parser help, axe started_at, show_images, force_reuse seam, artifact audit, contract_manifest, agent_header_panel, config_schema_repositories, partial_launch_cleanup.
- Epic note #1 item 6 (sase-1dr.6 epic-symbol entries): no sase-1dr entries remain in the Justfile, and sase bead epic-symbols sase-1dr is empty.
- sase-1dr.12 #9 (26 history/time-band goldens drift environmentally): declined. CI visual-test, which uses exact pixel equality, passed every history golden in Full CI 36868405555 at 3819d254b3; its only visual failure was the unrelated agents_tab_strip_empty golden.
- sase-1dr.12 #11 is not a follow-up: its registry-test fix already shipped in f28d171585.
- Master Gate red at a176e70328 and 36df0770f0 (rule 7, closed flag bead sase-1dv vs a surviving memory_history definition) was transient: sase-1dv closed before the unflag commit landed. check_feature_flags exits 0 at f28d171585.
- Minor, no task: the sase-core file_history wire doc says lineage paths have "no duplicates", but record_alias only collapses consecutive repeats (A->B->A yields [A,B,A]). That behavior is correct because the last entry is the current path; only the doc wording is off.

[2026-10-01T20:26:29Z · 41] LAND VERIFICATION: all 12 phases closed done (plus nested sase-1dr.4.1, closed by its own land agent); every child note reviewed and verified against the code. sase-core: prose_diff 3b27df5, file_history a031ee4, memory_history 26ffc55/1c49a65/f15f538/11f29c3, runner deadlock fix 62788b4; pin 6a341a9 is past all of them. sase: capture 297faf1d38, history-cli ebf070e16a, pager-axis 92c6337de8, diff-view 7884ffe854, time-band 3819d254b3, changes-feed 429d6577de, memory-panel eb2e02dbb8, timeline-picker 994d5fe9f9, launch f28d171585; the memory_history flag and registry entry are removed and flag bead sase-1dv is closed; docs/memory_history.md is linked from memory.md and pager.md; H/C are wired in default_config.yml, keymaps, and the schema; sase memory history -h meets the CLI rules. Integration: post-start commits a176e70328 (CI pins for this epic), 510252272c/a35f3e4162/90be0cff56 (file splits of epic modules) are consistent; the rest are unrelated. Landing fixes in this tale: (1) slimmed sase.memory.history __init__ so the CLI text/JSON path no longer imports the pager/TUI stack (~4.1s to ~1.7s end to end) with a fresh-interpreter import-cost regression test; symvision orphans resolved by privatizing FeedSubject/FeedFold/FeedDocumentResult/build_feed_section/feed_subject_target/MemoryHistoryProvider/tombstone_banner and deleting dead is_feed_section; (2) instruction subjects no longer get a false 'is now' notice and other subjects derive the current path from the newest non-diverged version row; (3) pager past versions use the version row's own path for title and link base and the tombstone banner now reads 'deleted <Mon D YYYY> by <agent> · last content shown' via a shared date helper, with provider tests and 4 regenerated tombstone goldens; (4) docs/memory_history.md added to mkdocs nav, sase memory history row added to the CLI reference, Performance section rewritten as targets with current measurements. Verified: 298 focused tests pass (tests/memory, pager history lanes, memory-panel history), targeted visual check converges, sase tool run check ffe941b08e422507d870d1799f523219 verdict pass. Follow-up triage is recorded in the LAND TRIAGE epic note (new: sase-1e4..sase-1ee; +1: sase-1du, sase-1ak; dup: sase-1an).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1dr.1](sase-1dr.1.md) | Tracking guarantees and as-seen evidence capture | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.10](sase-1dr.10.md) | Cross-file memory changes feed | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.11](sase-1dr.11.md) | Memory panel entry points and History row | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.12](sase-1dr.12.md) | Unflag, document, and verify end to end | ✓ closed | small | 2026-09-30 | 1 | 1 |
| [sase-1dr.2](sase-1dr.2.md) | Prose-aware comparison engine in sase-core | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.3](sase-1dr.3.md) | Generic git file-history index in sase-core | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.4](sase-1dr.4.md) | Memory history semantics, cache, and query bindings in sase-core | ✓ closed | large | 2026-09-30 | 0 | 0 |
| [sase-1dr.5](sase-1dr.5.md) | Python history service and the sase memory history CLI | ✓ closed | medium | 2026-09-30 | 1 | 2 |
| [sase-1dr.6](sase-1dr.6.md) | Pager time axis and read view | ✓ closed | large | 2026-09-30 | 1 | 1 |
| [sase-1dr.7](sase-1dr.7.md) | Time band chrome, sparkline, and honest states | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.8](sase-1dr.8.md) | Word-diff view and change navigation | ✓ closed | medium | 2026-09-30 | 1 | 1 |
| [sase-1dr.9](sase-1dr.9.md) | Timeline picker with two-point compare | ✓ closed | medium | 2026-09-30 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1dr: Memory history: a time axis for SASE memory and agent instruction files [closed]"]
    n1["sase-1dr.1: Tracking guarantees and as-seen evidence capture [closed]"]
    n2["sase-1dr.10: Cross-file memory changes feed [closed]"]
    n3["sase-1dr.11: Memory panel entry points and History row [closed]"]
    n4["sase-1dr.12: Unflag, document, and verify end to end [closed]"]
    n5["sase-1dr.2: Prose-aware comparison engine in sase-core [closed]"]
    n6["sase-1dr.3: Generic git file-history index in sase-core [closed]"]
    n7["sase-1dr.4: Memory history semantics, cache, and query bindings in sase-core [closed]"]
    n8["sase-1dr.4.1: Memory history semantics, cache, and query bindings in sase-core [closed]"]
    n9["sase-1dr.4.1.1: Subject identity, shim aliasing, and the fixture corpus [closed]"]
    n10["sase-1dr.4.1.2: Version classes, summaries, and commit provenance [closed]"]
    n11["sase-1dr.4.1.3: Instruction causes, changesets, and the merged feed [closed]"]
    n12["sase-1dr.4.1.4: Snapshot cache, upstream marker, and query bindings [closed]"]
    n13["sase-1dr.5: Python history service and the sase memory history CLI [closed]"]
    n14["sase-1dr.6: Pager time axis and read view [closed]"]
    n15["sase-1dr.7: Time band chrome, sparkline, and honest states [closed]"]
    n16["sase-1dr.8: Word-diff view and change navigation [closed]"]
    n17["sase-1dr.9: Timeline picker with two-point compare [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n0 --> n6
    n0 --> n7
    n7 --> n8
    n8 --> n9
    n8 --> n10
    n8 --> n11
    n8 --> n12
    n0 --> n13
    n0 --> n14
    n0 --> n15
    n0 --> n16
    n0 --> n17
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n4
    n5 -.-> n7
    n6 -.-> n7
    n7 -.-> n13
    n9 -.-> n10
    n10 -.-> n11
    n11 -.-> n12
    n13 -.-> n14
    n14 -.-> n15
    n14 -.-> n16
    n15 -.-> n3
    n15 -.-> n4
    n16 -.-> n2
    n16 -.-> n17
    n17 -.-> n4
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-1dr.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.1.md) | [sase-1dr.1](sase-1dr.1.md) | 1 |
| [bbugyi200.apollo.sase-1dr.10](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.10.md) | [sase-1dr.10](sase-1dr.10.md) | 1 |
| [bbugyi200.apollo.sase-1dr.11](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.11.md) | [sase-1dr.11](sase-1dr.11.md) | 1 |
| [bbugyi200.apollo.sase-1dr.12](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.12.md) | [sase-1dr.12](sase-1dr.12.md) | 1 |
| [bbugyi200.apollo.sase-1dr.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.2/README.md) | [sase-1dr.2](sase-1dr.2.md) | 1 |
| [bbugyi200.apollo.sase-1dr.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.3/README.md) | [sase-1dr.3](sase-1dr.3.md) | 1 |
| [bbugyi200.apollo.sase-1dr.4.1.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.4.1.1/README.md) | [sase-1dr.4.1.1](sase-1dr.4.1.1.md) | 1 |
| [bbugyi200.apollo.sase-1dr.4.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.4.1.2/README.md) | [sase-1dr.4.1.2](sase-1dr.4.1.2.md) | 1 |
| [bbugyi200.apollo.sase-1dr.4.1.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.4.1.3/README.md) | [sase-1dr.4.1.3](sase-1dr.4.1.3.md) | 1 |
| [bbugyi200.apollo.sase-1dr.4.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.4.1.4/README.md) | [sase-1dr.4.1.4](sase-1dr.4.1.4.md) | 1 |
| [bbugyi200.apollo.sase-1dr.4.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.4.1.land/README.md) | [sase-1dr.4.1](sase-1dr.4.1.md) | 1 |
| [bbugyi200.apollo.sase-1dr.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.5.md) | [sase-1dr.5](sase-1dr.5.md) | 2 |
| [bbugyi200.apollo.sase-1dr.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.6.md) | [sase-1dr.6](sase-1dr.6.md) | 1 |
| [bbugyi200.apollo.sase-1dr.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.sase-1dr.7.md) | [sase-1dr.7](sase-1dr.7.md) | 1 |
| [bbugyi200.apollo.sase-1dr.8](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.8/README.md) | [sase-1dr.8](sase-1dr.8.md) | 1 |
| [bbugyi200.apollo.sase-1dr.9](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-1dr.9/README.md) | [sase-1dr.9](sase-1dr.9.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@3b27df5`](https://github.com/sase-org/sase-core/commit/3b27df51a78b33be41429b0adb7ed869c05eb1fe) | feat(prose-diff): add pure sase-core prose\_diff module and Python binding | [sase-1dr.2](sase-1dr.2.md) | 2026-09-30 20:11:23 EDT |
| sase-core | [`sase-core@a031ee4`](https://github.com/sase-org/sase-core/commit/a031ee4fe9e887a4563f2a6748b4b277ce5a21ed) | feat(file-history): generic git file-history index in sase-core | [sase-1dr.3](sase-1dr.3.md) | 2026-09-30 20:20:42 EDT |
| sase-core | [`sase-core@26ffc55`](https://github.com/sase-org/sase-core/commit/26ffc55d33c3c25a8a0806834cc51e9e6349ed7e) | feat(memory-history): subject identity, shim aliasing, and fixture corpus | [sase-1dr.4.1.1](sase-1dr.4.1.1.md) | 2026-09-30 21:26:16 EDT |
| sase-core | [`sase-core@1c49a65`](https://github.com/sase-org/sase-core/commit/1c49a650c66f5ad05e3c860549abecffe1bc6789) | feat(memory-history): add subject classifier with priority list and summary | [sase-1dr.4.1.2](sase-1dr.4.1.2.md) | 2026-09-30 22:04:25 EDT |
| sase-core | [`sase-core@f15f538`](https://github.com/sase-org/sase-core/commit/f15f5385b1c14fcf165714d931be2b056db0c358) | feat(memory-history): attribute instruction causes and build merged feed | [sase-1dr.4.1.3](sase-1dr.4.1.3.md) | 2026-09-30 22:42:14 EDT |
| sase | [`297faf1`](https://github.com/sase-org/sase/commit/297faf1d381032a7bacbc2594ff2a793e05ba995) | feat(memory): tracking guarantees and as-seen evidence capture | [sase-1dr.1](sase-1dr.1.md) | 2026-09-30 22:44:48 EDT |
| sase-core | [`sase-core@11f29c3`](https://github.com/sase-org/sase-core/commit/11f29c3385acfd4d2e2f165192b796b8b954d731) | feat(memory-history): add cache-backed query layer with python bindings | [sase-1dr.4.1.4](sase-1dr.4.1.4.md) | 2026-09-30 23:38:21 EDT |
| sase--plans | [`sase--plans@7d55fe6`](https://github.com/sase-org/sase--plans/commit/7d55fe66d5b58923ddbcb3fb169c48bf2f8a3072) | docs(plan): mark the memory history core epic done | [sase-1dr.4.1](sase-1dr.4.1.md) | 2026-10-01 00:29:43 EDT |
| sase-core | [`sase-core@62788b4`](https://github.com/sase-org/sase-core/commit/62788b4004039c1e119e7dcee61b29309bfd2505) | feat(sase-1dr.5): file history runner support in sase-core | [sase-1dr.5](sase-1dr.5.md) | 2026-10-01 02:21:24 EDT |
| sase | [`ebf070e`](https://github.com/sase-org/sase/commit/ebf070e16ae0b24bf889d582c574d01752bb6d54) | fix(sase-1dr.5): resolve phase-owned symvision failures in memory history | [sase-1dr.5](sase-1dr.5.md) | 2026-10-01 02:52:07 EDT |
| sase | [`92c6337`](https://github.com/sase-org/sase/commit/92c6337de85b89f42b15a481a474f84091139aeb) | feat(sase-1dr.6): pager time axis and read view with memory provider, plus completion snapshot sync | [sase-1dr.6](sase-1dr.6.md) | 2026-10-01 06:46:04 EDT |
| sase | [`7884ffe`](https://github.com/sase-org/sase/commit/7884ffe854e52e7ff7d39d56eb3cfb8e82197dd3) | feat(sase-1dr.8): word-diff view and change navigation | [sase-1dr.8](sase-1dr.8.md) | 2026-10-01 08:18:03 EDT |
| sase | [`3819d25`](https://github.com/sase-org/sase/commit/3819d254b3fe669eb2afcf7b4f64d04d1e94a248) | feat(sase-1dr.7): pager time band with sparkline, honest states, and PNG goldens | [sase-1dr.7](sase-1dr.7.md) | 2026-10-01 09:02:52 EDT |
| sase | [`429d657`](https://github.com/sase-org/sase/commit/429d6577de09805c95c5cd7509e0ecb4691ba8c7) | feat(sase-1dr.10): cross-file memory changes feed with day sections, folded consequences and PNG goldens | [sase-1dr.10](sase-1dr.10.md) | 2026-10-01 09:55:04 EDT |
| sase | [`eb2e02d`](https://github.com/sase-org/sase/commit/eb2e02dbb87104c832360674133acb9234b60088) | feat(sase-1dr.11): memory panel history entry points and History row | [sase-1dr.11](sase-1dr.11.md) | 2026-10-01 10:56:28 EDT |
| sase | [`994d5fe`](https://github.com/sase-org/sase/commit/994d5fe9f9016c213044a7ff074859b6ff395ee3) | feat(pager): add @ timeline picker modal with jump, compare, filter | [sase-1dr.9](sase-1dr.9.md) | 2026-10-01 11:05:29 EDT |
| sase | [`f28d171`](https://github.com/sase-org/sase/commit/f28d1715850c56025ad0137352af2c0a2bfbef50) | feat(memory-history): launch unflag, user guide, and verified goldens | [sase-1dr.12](sase-1dr.12.md) | 2026-10-01 14:57:28 EDT |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:41][1] | Need the epic plan path for closeout | 1 |
| read-by | [agent:research.34.grk][2] | Need memory-history epic and remaining green-CI phases that currently keep master red | 2 |
| read-by | [agent:research.3c.cdx][3] | Understand the implemented memory file history epic before recommending TUI support | 1 |
| read-by | [agent:research.3c.cld][4] | Research context for TUI memory history support design | 1 |
| read-by | [agent:research.3c.final][5] | Check status/scope of memory-history follow-ups to sequence the TUI design | 1 |
| read-by | [agent:research.3c.gem][6] | Researching memory file history context for TUI support | 1 |
| read-by | [agent:research.3c.grk][7] | Need the sase-1dr epic for memory file history TUI design context | 1 |
| read-by | [agent:research.3c.mus][8] | Need epic context for memory file history TUI design research | 1 |
| read-by | [agent:sase-1dq.land][9] | Check status of sase-1dr epic whose stale epic-symbol entries break symvision | 3 |
| read-by | [agent:sase-1dr.3][10] | Need epic children status for phase ordering | 1 |
| read-by | [agent:sase-1dr.4.1.land][11] | Need whether the containing epic is still open for its land agent | 1 |
| read-by | [agent:sase-1dr.8][12] | Need epic context for diff-view phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.41/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.34.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cdx/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.cld/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.final/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.gem/README.md
[7]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.grk/README.md
[8]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3c.mus/README.md
[9]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dq.land/README.md
[10]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dr.3/README.md
[11]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dr.4.1.land/README.md
[12]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1dr.8/README.md

<!-- sase:referenced-by:end -->

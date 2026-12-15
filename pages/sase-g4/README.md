# Bead: sase-g4 — Reject a malformed plan-header block at validation time instead of mid-launch

[Bead Pages](../README.md) / sase-g4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.ty](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.ty/README.md) · **Assignee:** `sase-g4.land`
**Created:** 2026-08-06 09:05:13 EDT · **Closed:** 2026-08-06 11:21:02 EDT
**Plan:** [202608/plan\_header\_validation.md](https://github.com/sase-org/sase--plans/blob/main/202608/plan_header_validation.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/plan_header_validation.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/plan_header_validation.md

<!-- sase:links:end -->

## Description

A plan whose provenance header block is malformed is rejected the first time anything validates it — `sase plan validate`, `sase plan propose`, and the tale/epic approval gate — with a diagnostic that names the offending section and its line, so an approved epic can never reach `sase bead work` and abort at its archive step; and if the archive boundary is ever reached with a malformed document anyway, it fails with that same actionable diagnostic instead of a bare `validation:` exception from the Rust binding.

## Notes

[2026-08-06T15:21:02Z · sase-g4.land] LAND VERIFICATION (sase-g4.land, 2026-08-06, master be25ef5b4): the epic is complete and its goal is met. All five phases closed; every child note read and confirmed against source, commits, and live behaviour.

VERIFIED IN SOURCE AND AT RUNTIME
- sase-g4.1 (core-diagnostic): crates/sase_core/src/plan/validate.rs:483 validate_header_block() pushes one error diagnostic, code 'header-invalid', empty field_path, line from the offending bullet, message = parser reason + HEADER_BLOCK_REMEDY (validate.rs:20-22). It is called at validate.rs:381 inside the same pass as the frontmatter checks, so it does not short-circuit them. Landed as 508d5d9 on sase-core master, released as 0.18.4 by 34da143. Wire untouched.
- sase-g4.2 (links-parity): src/sase/sdd/_link_validation.py:85-97 emits an error issue with code 'header-invalid' and the parser's reason on an INVALID disposition, then skips the parent-target check. This matches plan_links_refresh.py:217-223, so the two commands now agree. Commit fa8fc69e4.
- sase-g4.3 (core-adopt): pyproject.toml:46 is 'sase-core-rs>=0.18.4,<0.19.0'; 'just install' builds and installs 0.18.4 clean. PLAN_HEADER_BLOCK_NOTE (src/sase/main/plan_explain.py:6-13) now states the rule ('a validation error, not a style choice') and restates the canonical link-shaped and list-shaped forms, matching the Rust message. Commit d9c13549f.
- sase-g4.4 (archive-guard): src/sase/sdd/plan_archive.py:118-134 calls validate_plan_for_commit(content, path=source) BEFORE project_plan_header_sections(), with a comment recording why the reorder is sound. Nothing is written on the failing path. Commit b08862001.
- All seven tests the phase notes name exist and pass. Ran the epic's targeted files together (test_plan_links_validate_handler.py, test_plan_gates.py, test_bead/test_cli_work_from_plan.py, sdd/test_plan_archive.py, test_plan_validate.py, test_plan_display.py, test_sase_core_rs_telemetry_smoke_tool.py): 115 passed.

LIVE END-TO-END on a fresh malformed plan (trailing text after the PARENT link): 'sase plan validate' exits 1 and prints '<path>:7: error [header-invalid] plan header block is invalid: unexpected trailing text in PARENT plan header section. SASE owns the plan header block: ...' -- path, line, code, reason, and remedy, which is exactly what the original failure lacked. 'sase bead work <plan> --dry-run' now fails at up-front validation instead of printing a green archive preview, which is the specific regression that produced this epic.

CORPUS RESCAN at be25ef5b4: sase/repos/plans is 3456 files -> 3138 canonical / 318 missing / 0 INVALID; ~/.sase/plans is 1199 files -> 41 canonical / 1158 missing / 0 INVALID. The new hard error fails nothing that exists today. The originally blocked plan, ~/.sase/plans/202608/selection_soundness.md, was repaired in sase-g4.3.

INTEGRATION (step 2). Eight non-epic commits landed since the epic's first commit fa8fc69e4: 2ef98cb3e, da6105b51, 4651ed199, 48a34b4a1, 9a366e0d6, b4c4c182e, 8b8acb433, 625b5cac4, acd1f2e31, be25ef5b4. A grep over their combined added lines for plan_header / header-invalid / PlanHeaderDisposition / validate_plan / plan_archive / archive_plan_file / validate_plan_for_commit / PLAN_HEADER_BLOCK_NOTE / sase-core-rs returns nothing: none of them touches this epic's surface, so there was no integration work to do and nothing to un-duplicate. Confirmed the epic's own files are byte-identical between b08862001 and HEAD, i.e. the PR #278 squash merge (be25ef5b4) did not drop or revert any of them. Separately audited every consumer of the header disposition -- plan_links_refresh.py:217, _link_validation.py:87, agents_sync/prompt_archive/validation.py:278 -- and all three now surface an INVALID header as an error; no silent-skip site remains.

VERIFICATION RUN: 'just check-full' at be25ef5b4 passed every lint gate (symvision included, it is check-full's own step) and ran the full suite at 26004 passed / 7 skipped / 1 failed. The single failure is tests/ace/tui/util/test_stall_watchdog.py::test_watchdog_records_compact_pump_hitch_and_recovery, which passed in isolation immediately after (whole file 17 passed in 2.80s, the node itself in 0.08s), under unusually high load -- a second 'just check-full' from the sase-g3 land agent was running concurrently on the same host. It is the known ACE TUI parallel-suite flake class and is unrelated to this epic, which touched no TUI code. Corroborated on umbrella task sase-ct (+17) rather than refiled.

FOLLOW-UP DISPOSITION -- five PROPOSED FOLLOW-UP notes collected from the child beads, all triaged through /sase_new_task. No semantic duplicate and no causally linked in-progress epic was found for any of them (checked every task status and all six in-progress epics: sase-fq, sase-fq.8, sase-fr, sase-fr.9, sase-g3, sase-g4). None was declined. All five are now ready task beads:
- sase-g8 (small, from sase-g4.1): flaky sase-core Rust test commit_inventory_skips_sidecars_before_reporting_the_row_cap, 'git commit failed: fatal: could not parse HEAD' from the module's own commit_at() fixture in CI run 31099595038, passing on re-run. Distinct root cause from sase-fq.8's scratch-file/TMPDIR failure despite both living in editor/completion.rs.
- sase-ga (small, from sase-g4.1): a leading unknown plan-header key is silently ignored. Reproduced at HEAD -- the same '- **NOPE:** [x](x.md)' bullet gives disposition MISSING when it leads the block and INVALID when it follows a known key, because first_header_candidate() requires the block to start with a known key. It is the one hand-authored shape this epic's new rule still does not catch.
- sase-gb (small, from sase-g4.4): src/sase/sdd/_write.py:write_sdd_files projects at line 85 before validating at line 95 -- the identical ordering sase-g4.4 fixed in plan_archive.py. Live caller run_agent_exec_plan_accept.py:461. Defence in depth now that the approval gate rejects malformed plans earlier, but it is the last known instance of the shape.
- sase-gc (medium, from sase-g4.5, and named in the plan's own follow-up section): approval-time plan archive silently failing since 2026-07-31. Re-confirmed today -- 62 'Failed to archive approved plan' warnings and 124 lines of the underlying 'No workspace plugin detected a workflow type for /home/bryan/.sase/projects/.sase' ValueError in ~/.sase/logs/tui.log, latest 09:45:22. The path is missing its ProjectSpec key, so the real bug is the project-directory resolution, not the plugin lookup; both call sites swallow it.
- sase-gd (small, from sase-g4.5, and named in the plan's own follow-up section): 'sase bead work --dry-run' prints a green Archived line rendered from plan_archive_destination() without ever calling archive_plan_file(). This epic made the specific failure it papered over impossible, but the line still overclaims for any other archive-time failure.

Nothing remains that this epic caused.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-g4.1](sase-g4.1.md) | A header-block validity rule in the Rust plan validator | ✓ closed | medium | 2026-08-06 | 1 | 1 |
| [sase-g4.2](sase-g4.2.md) | Report an invalid header block from \`sase plan links validate\` | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-g4.3](sase-g4.3.md) | Adopt the release and pin the rule at every Python validation surface | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-g4.4](sase-g4.4.md) | An actionable failure at the archive boundary | ✓ closed | small | 2026-08-06 | 1 | 1 |
| [sase-g4.5](sase-g4.5.md) | Land the plan-header validation epic | ✓ closed | small | 2026-08-06 | 0 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-g4: Reject a malformed plan-header block at validation time instead of mid-launch [closed]"]
    n1["sase-g4.1: A header-block validity rule in the Rust plan validator [closed]"]
    n2["sase-g4.2: Report an invalid header block from `sase plan links validate` [closed]"]
    n3["sase-g4.3: Adopt the release and pin the rule at every Python validation surface [closed]"]
    n4["sase-g4.4: An actionable failure at the archive boundary [closed]"]
    n5["sase-g4.5: Land the plan-header validation epic [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n3
    n1 -.-> n5
    n2 -.-> n5
    n3 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-g4.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.1/README.md) | [sase-g4.1](sase-g4.1.md) | 1 |
| [bbugyi200.athena.sase-g4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.2/README.md) | [sase-g4.2](sase-g4.2.md) | 1 |
| [bbugyi200.athena.sase-g4.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.3/README.md) | [sase-g4.3](sase-g4.3.md) | 1 |
| [bbugyi200.athena.sase-g4.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-g4.4/README.md) | [sase-g4.4](sase-g4.4.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-core | [`sase-core@508d5d9`](https://github.com/sase-org/sase-core/commit/508d5d99f4ba81ef405a2421662fef6ad9d4a9e1) | feat(plan): reject a malformed plan header block during validation | [sase-g4.1](sase-g4.1.md) | 2026-08-06 09:23:14 EDT |
| sase | [`fa8fc69`](https://github.com/sase-org/sase/commit/fa8fc69e46c49bc3367ea274584d7fa928aa1dc9) | fix(sdd): report header-invalid from plan links validate | [sase-g4.2](sase-g4.2.md) | 2026-08-06 09:27:10 EDT |
| sase | [`d9c1354`](https://github.com/sase-org/sase/commit/d9c13549f9809f2ba8d695027dc7bf76440e7844) | feat(sdd): adopt header-invalid diagnostic and pin it at every validation surface | [sase-g4.3](sase-g4.3.md) | 2026-08-06 10:31:32 EDT |
| sase | [`b088620`](https://github.com/sase-org/sase/commit/b08862001860814452c89553f10cc6a52c88d87e) | fix(sdd): validate plan header before projection at the archive boundary | [sase-g4.4](sase-g4.4.md) | 2026-08-06 10:50:01 EDT |

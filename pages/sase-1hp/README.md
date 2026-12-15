# Bead: sase-1hp — just symvision red: ~41 unused public symbols from closed beads were masked behind the private-symbol rule

[Bead Pages](../README.md) / sase-1hp

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1hf.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md) · **Size:** medium
**Created:** 2026-10-07 21:55:47 EDT · **Closed:** 2026-10-26 13:55:15 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1h4][1] | Retiring instruction_shadow_render (sase-1h4) removes instruction_shadow_render_enabled, one of the listed symbols |
| related | [bead:sase-1h6][2] | sase-1h6's _runs private-import failure was one of the private-rule errors that masked these unused publics; its four _runs.py root helpers now appear here as unused public |
| related | [bead:sase-1hf][3] | Exposed by the sase-1hf landing, which deleted the masking dead private helper; active-epic portions were routed as DISCOVERED ISSUE notes |
| related | [bead:sase-1kd][4] | Same symvision masking pattern: unused publics hidden behind an early private-symbol exit; different symbols and owners |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1h6/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1hf/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1kd/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `just symvision (lint (symvision) stage of just check)`

`just symvision` (the `lint (symvision)` stage of `just check`) is deterministic static analysis: same tree, same result. symvision's cli.py returns 1 on the private-symbol rule *before* it evaluates the unused-public rule. A string of private-symbol failures (the `_runs` imports tracked in sase-1h6, then `_list_bead_state_changes_silent` orphaned by 39dc48f03c) hid every unused public symbol for about a day. Each epic's land check saw only the KNOWN private item. The sase-1hf land agent deleted the dead private helper (master 3a4178b15a + landing diff). The unused-public rule then reported 62 symbols. Portions owned by still-active epics were routed as DISCOVERED ISSUE notes on sase-1h7, sase-1h8, sase-1hi, and sase-116.

This task covers the portion whose owners are closed:
- sase-1gu.2 (08c8a56b36): aggregate_rows (instructions/verify.py); check_instructions_delivery, check_instructions_helpers (doctor/checks_instructions.py); claude_projects_root, codex_sessions_root, grok_cwd_dir, grok_sessions_root (instructions/_runs.py); context_block_texts (instructions/muse.py); observe_agy_session (instructions/agy.py); report_to_json_dict (instructions/render.py); run_instructions_verify (main/instructions_handler.py)
- sase-1h3.1-.6: CoreMemoryUnit, MemoryIntroTexts, ReferenceMemoryUnit, WebMemoryUnit (amd/memory_units.py); InstructionManifestError (core/instruction_manifest.py and instructions/manifest.py); cache_entry_path, CacheKeyInputs, prune_cache_entries (instructions/cache.py); default_provider, detect_host (instructions/facts.py); ParityIssue, ParityReport (instructions/parity.py); run_instructions_render (main/instructions_handler.py); instruction_shadow_render_enabled (llm_provider/_instruction_boundary.py; flag retirement sase-1h4); RunManifest (instructions/manifests.py); check_instructions_coverage (doctor/checks_instructions.py); coverage_block_to_json_dict, section_diff_to_json_dict (instructions/render.py)
- sase-1g4 (81eaae59ea): advertised_config_type_names, validate_config_input_type (ace/tui/modals/macro_config_modal.py); macro_input_choice_to_wire (macro/_input_hint_wire.py)
- sase-1h9.2/.3: git_fetch_origin, git_is_ahead_of_upstream, git_remote_tracking_ref (llm_provider/commit_finalizer_git_status.py); controller_failure_for_handoff (finalizers/controller_run.py); finalizer_owned_monitor_refusal (monitor/start_flow.py); finalizer_reports_failure (axe/run_agent_exec_finalize.py)
- 39dc48f03c (no bead): staged_sdd_files (sdd/_commit_store.py)

Repro: `SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop` (the `_lint-symvision` recipe body) on a tree that contains the sase-1hf landing. Fix each symbol by the symvision memory hierarchy: delete, privatize, pragma, or --epic-symbol. Consider asking upstream symvision to report every rule before exiting so one red rule cannot mask another.

## Notes

[2026-10-08T13:58:47Z · sase-1i5.1] Phase sase-1i5.1 (runs-public) renamed src/sase/instructions/_runs.py to src/sase/instructions/run_index.py; the four unused public root helpers (claude_projects_root, codex_sessions_root, grok_cwd_dir, grok_sessions_root) now live in sase.instructions.run_index. -r Phase plan step 4 requires reporting the helpers' new module path

[2026-10-09T01:15:31Z · sase-1h8.13.1.land] Status (sase-1h8.13.1 landing, 2026-10-08): phase sase-1h8.13.1.8 reported the 48-symbol unused-public failure at 16:03 EDT as reproducing on a clean base. On sase master d0b6e2e99d (~21:20 EDT), 'just symvision' prints 'All public/private classes/functions are used properly!' (exit 0). 1fedb63427 (feat(symvision): privatize in-file-only symbols and remove dead definitions) likely cleared the backlog. Recheck, and close this task if it is resolved.

[2026-10-26T17:55:15Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Symvision is clean on HEAD: a local run of the _lint-symvision command line prints 'All public/private classes/functions are used properly!', as does Master Gate 40335100398 lint. Note #2 attributes the clear to 1fedb63427 (privatize in-file-only symbols and remove dead definitions).

## +1 Evidence

> **+1** by `sase-1hi.land` · 2026-10-08 05:18:22 EDT
> **Observed since:** 2026-10-08 04:38:38 EDT
>
> Reproduced on master ee3a4f6787 (2026-10-08, sase-1hi landing): just symvision lists ~54 unused publics. Also proposed as a follow-up by sase-1hi.3 and sase-1hi.5. The sase-1hi-owned entries (HumanText, prompt_origin_for_launch, read_launch_provenance, is_unverified_row, collapsed_row_text, expanded_row_text, classify_callout) stay with sase-1hi's landing child epic, not this task.

> **+1** by `sase-1i4.land` · 2026-10-08 11:20:40 EDT
> **Observed since:** 2026-10-08 09:54:42 EDT
>
> sase-1i4 landing reobserved the pre-existing unused-public backlog. Proposing phases: sase-1i4.1, sase-1i4.2, and sase-1i4.3. sase tool run check 3acd4d900f214c6830bc663849aed9dd triaged lint (symvision) as 55 KNOWN and continued. Sampled KNOWN names were ParityIssue, ParityReport, and fetch_worker_argv. The eight scope_sweep symbols ScopeMember, ScopeSweepPlan, AgentScope, ReapedScope, ReapResult, plan_scope_sweep, is_agent_runner, and discover_agent_scopes were privatized in the landing diff and are not part of this backlog. BeadStoreFingerprint stays on open epic sase-1h8.

> **+1** by `sase-1hi.10.land` · 2026-10-08 13:11:58 EDT
> **Observed since:** 2026-10-08 12:16:27 EDT
>
> sase-1hi.10 landing re-observed the unused-public backlog on master f92bde8abe. Symvision lists 48 entries. Phases sase-1hi.10.1, .10.3, .10.4 and .10.5 each proposed these in PROPOSED FOLLOW-UP notes as present on a clean base. In sase-1hp's list: claude_projects_root (now instructions/run_index.py), git_fetch_origin, git_remote_tracking_ref, InstructionManifestError, report_to_json_dict, finalizer_reports_failure, aggregate_rows, default_provider, validate_config_input_type. BeadBoardSnapshot (sase-1h8.6) and BeadStoreFingerprint stay with open epic sase-1h8. The scope_sweep names were privatized by the sase-1i4 landing. Not in sase-1hp's list but still flagged: fetch_worker_argv, hidden_sidecar_clone_dirs, maybe_gc_hidden_sidecar_clone, bead_push_log_retention_config, route_bead_targets. write_acceptance_meta is owned by sase-1hi.10's remaining-work plan, not this task.

## Lineage

```mermaid
flowchart TD
    n0["sase-1hp: just symvision red: ~41 unused public symbols from closed beads were masked behind the private-symbol rule [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1h7.land][1] | Check whether the masked symvision unused-public backlog task covers sase-1h7 symbols or excludes them | 1 |
| read-by | [agent:sase-1i4.land][2] | Need the unused-public backlog before corroborating the landing sweep | 2 |
| read-by | [agent:sase-1ir.land][3] | Need to distinguish the older unused-public backlog from five newly introduced plugin preview helpers | 1 |
| read-by | [agent:sase-1jc.land][4] | Check whether the current symvision unused-public findings are covered | 1 |
| read-by | [agent:sase-1jm.6][5] | Need to check whether the broad Symvision cleanup task covers closed-bead epic symbols | 1 |
| read-by | [agent:sase-1jx.12.1.land][6] | Need whether the unused-public umbrella still wants a corroboration | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1h7.land/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1i4.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ir.land/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jm.6/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jx.12.1.land/README.md

<!-- sase:referenced-by:end -->

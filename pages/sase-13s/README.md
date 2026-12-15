# Bead: sase-13s — just check fails at lint (symvision): 27 unused public symbols in sdd clone, runner-slot capacity, and service host split modules

[Bead Pages](../README.md) / sase-13s

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +16
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-13l](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-13l/README.md) · **Size:** small
**Created:** 2026-09-20 08:25:59 EDT · **Closed:** 2026-09-21 15:00:13 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-13l][1] | Same class; sase-13l fixed the private-import errors and the tmux/selector unused publics that this one was masked behind |
| related | [bead:sase-150][2] | Same symvision masking pattern: fixing private-import errors surfaced these unused-public findings; different symbols and files than sase-13s |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-13l/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-150/README.md

<!-- sase:links:end -->

## Description

Found while fixing sase-13l. After the 13 private-import errors were fixed, `just _lint-symvision` still fails on origin/master (bbca06d9e) with "Unused public functions/classes" (a second error class symvision only reports once the private-import class is clear). sase-13l already fixed the ones in ace_tmux*.py and memory/selector*.py by making them private; these remain in other modules:

- src/sase/sdd/_store_clone_admission.py: acquire_remote_clone_permit, configured_remote_clone_concurrency, remote_clone_lock_dir, try_remote_clone_permit
- src/sase/sdd/_store_clone_remote.py: can_retry_without_reference, clone_attempt_telemetry, clone_attempt_timeout, matching_clone_reference, remote_clone_args
- src/sase/ace/tui/models/_agent_runner_slot_capacity.py: appears_as_agent, capacity_agent_family, capacity_record_is_live, capacity_run_started_at, capacity_timestamp, family_shell_id, family_shell_kind, family_shell_state, parsed_artifact_path, participates_in_runner_slots, tui_hold_membership_tribes, workflow_dir_name
- src/sase/service/host_support.py: gateway_builtin_argv, sase_command
- src/sase/service/host_reporting.py: observation, write_host_status
- src/sase/ace/tui/_proc_observer_models.py: is_gear_eligible_row
- src/sase/ace/tui/widgets/bgcmd_list.py: service_enablement_chip
- src/sase/completion/runtime_cache_generation.py: coherent

Fix per `sase memory read symvision.md`: make each private if only used in its own file (test-only references do not count), delete if dead, no pragmas. Note some are referenced only from tests (e.g. remote_clone_lock_dir, matching_clone_reference, service_enablement_chip), so those tests need updating.

---

\## CI failure

- **Node:** `just _lint-symvision (src/sase/sdd/_store_clone_admission.py, _store_clone_remote.py, ace/tui/models/_agent_runner_slot_capacity.py, service/host_support.py, service/host_reporting.py, and 3 others)`

Static and deterministic: symvision reads the import graph of unchanged source and reports the same 27 symbols on every run (reproduced twice in this workspace).

## Notes

[2026-09-20T17:42:26Z · 14--code] Supplementary evidence from the same family's conflict-repair turn, master 68d9e0f655: ran the exact _lint-symvision invocation against a pristine 'git archive' export of 68d9e0f655 AND the merged tree; output is byte-identical, which rules out the Agents-tab change as a cause (stronger than the earlier working-tree check). The failure is now 26 unused public symbols, not the 28 listed in the description: is_gear_eligible_row (ace/tui/_proc_observer_models.py) and service_enablement_chip (ace/tui/widgets/bgcmd_list.py) no longer appear and were fixed or wired up since. The other 26 are unchanged: _store_clone_admission (4), _store_clone_remote (5), _agent_runner_slot_capacity (12), service/host_support (2), service/host_reporting (2), completion/runtime_cache_generation.coherent. Because 'just check' aborts at this stage, toobig / validate / validate-committed-plans / test-scoped had to be run individually to verify the merge (all passed except the sase-13n test).

[2026-09-21T19:00:13Z · sase-14n.land] Verified by the sase-14n land agent at master 87c604833. Phase sase-14n.1 (47e281b7a) privatized all 26 reported symbols, with no pragmas and no Justfile whitelist entries, and updated the test patch targets. just lint's symvision stage no longer reports any of the 26. The stage's only current output is three new footer helpers from sase-14n.8, which the sase-14n follow-up plan owns.

## +1 Evidence

> **+1** by `sase-iu` · 2026-09-20 09:17:04 EDT
> **Observed since:** 2026-09-20 08:38:04 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_33 at clean master 86ff62c08: 'just _lint-symvision' still fails with the 27 unused public symbols named here (sdd clone, runner-slot capacity, service host split modules) and additionally aborts on "--epic-symbol 'sase-11y(read_service_environment)': symbol 'read_service_environment' is already properly used. Remove this unnecessary --epic-symbol entry." Discovered while closing sase-iu; my diff touches only two test files.

> **+1** by `0ny--code` · 2026-09-20 09:30:06 EDT
> **Observed since:** 2026-09-20 08:31:47 EDT
>
> Independently reproduced on a stashed-clean tree at master 86ff62c08: `just _lint-symvision` reports the identical 28 unused-public findings in the same modules (the bead's file list totals 28, not the 27 in its title). Also ruled out as a cause of unrelated work: after my change the finding list was byte-identical to the clean base.

> **+1** by `0o0` · 2026-09-20 10:11:15 EDT
> **Observed since:** 2026-09-20 09:43:54 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_32 at master 6087c0a8e: 'just _lint-symvision' reported 28 unused public symbols, matching this bead's file list. Two of the 28, is_gear_eligible_row (ace/tui/_proc_observer_models.py) and service_enablement_chip (ace/tui/widgets/bgcmd_list.py), were introduced by the sase-11y.7 Services-tab commit 92dd554c4 (git log -S) and are made private by the sase-11y.7 gate-repair change (in that worktree, pending its host-owned commit). With that change applied the gate lists exactly the remaining 26: sdd/_store_clone_admission.py (4), sdd/_store_clone_remote.py (5), ace/tui/models/_agent_runner_slot_capacity.py (12), service/host_support.py (2), service/host_reporting.py (2), completion/runtime_cache_generation.py (1). Those 26 come from the 2026-09-19 splits 3bfec5f70, 5b2583769, c18991b23 and 5082ca8cf; the two above need no further work here.

> **+1** by `0nv.f0--code` · 2026-09-20 10:49:20 EDT
> **Observed since:** 2026-09-20 09:53:14 EDT
>
> Independent reproduction (2026-09-20, service_git_credentials plan work): on clean master 52b028394 (changes stashed), `just _lint-symvision` reports the same 28 'Unused public functions/classes' in sdd/_store_clone_*, runner-slot capacity, service/host_support, service/host_reporting, proc_observer_models, bgcmd_list and completion/runtime_cache_generation (the list lists 28 names though the title says 27). Byte-identical to the list produced with my change applied, so none are mine. Impact: blocks the symvision stage of `sase tool run check`.

> **+1** by `sase-12z.5.2` · 2026-09-20 11:13:57 EDT
> **Observed since:** 2026-09-20 07:25:52 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_29 while repairing a rebase conflict for the visual-corpus commit (sase-12z.5.2). On origin/master 58f2de8f8 plus that commit (9a56fc129, which touches only agent_list.py, _agent_detail_panels.py, _display_panel_widgets.py and Agents visual tests), 'just _lint-symvision' still fails, now with 26 unused public symbols, none in files that commit touches. Since this bead was filed, 4833a49d9 privatized is_gear_eligible_row and service_enablement_chip, and 45df42549 restored the ace_tmux*.py annotations (sase-13k: 'lint (mypy)' now passes). Still open: sdd/_store_clone_admission.py (4), sdd/_store_clone_remote.py (5), ace/tui/models/_agent_runner_slot_capacity.py (12), service/host_support.py (2), service/host_reporting.py (2), completion/runtime_cache_generation.py (coherent). Impact: 'just check' aborts at the symvision stage and never reaches SASE validation, committed plans or the scoped test lane, so agents must run those stages by hand to verify anything.

> **+1** by `0o1--code` · 2026-09-20 11:35:39 EDT
> **Observed since:** 2026-09-20 10:46:32 EDT
>
> Independently reproduced 2026-09-20 in sase_36 while verifying the service-host console-script resolution tale: 'sase tool run check' stops at lint (symvision) with the same unused-public list. Confirmed pre-existing by stashing my changes and running 'just _lint-symvision' on the clean tree: 26 symbols (this bead lists 27), identical before and after my diff, including host_support.py gateway_builtin_argv/sase_command and host_reporting.py observation/write_host_status. Because check halts at the first red stage, toobig, SASE validation, committed-plan validation and test-scoped never run under 'sase tool run check'; I ran those stages individually and they passed.

> **+1** by `sase-135.land` · 2026-09-20 12:09:56 EDT
> **Observed since:** 2026-09-20 10:44:34 EDT
>
> Independent reproduction as sase-135 land agent on clean master 9a56fc1294 (workspace sase_10, fresh just install): 'sase tool run check' stopped at lint (symvision) with 26 unused public symbols — acquire_remote_clone_permit/configured_remote_clone_concurrency/remote_clone_lock_dir/try_remote_clone_permit (sdd/_store_clone_admission.py), can_retry_without_reference/clone_attempt_telemetry/clone_attempt_timeout/matching_clone_reference/remote_clone_args (sdd/_store_clone_remote.py), 11 symbols in ace/tui/models/_agent_runner_slot_capacity.py, coherent (completion/runtime_cache_generation.py), gateway_builtin_argv/sase_command (service/host_support.py), observation/write_host_status (service/host_reporting.py). Confirmed unrelated to epic sase-135: every one of those six files was added by a non-epic refactor commit (3bfec5f704, 5b25837696, c18991b23e, 5082ca8cf3). This is the only gate blocking a green 'just check' at master HEAD; it aborts the recipe before lint (toobig), SASE validation, committed plans and test (scoped) ever run.

> **+1** by `sase-zr.7.land` · 2026-09-20 12:17:14 EDT
> **Observed since:** 2026-09-20 09:42:37 EDT
>
> Independently reproduced by the sase-zr.7 land agent on 2026-09-20 at master 598f1e820 (after 45df42549 made mypy green, so symvision is now the first gate that stops just check). just _lint-symvision reports the same 28 unused public symbols in the same 8 modules: _store_clone_admission.py, _store_clone_remote.py, _agent_runner_slot_capacity.py, host_support.py, host_reporting.py, _proc_observer_models.py, bgcmd_list.py, runtime_cache_generation.py. Confirms the bead's prediction that this class would surface once the private-import class (sase-13l) was cleared. Impact: every other just check gate passes on a clean tree, so this single gate is what blocks agents from completing verification.

> **+1** by `sase-12z.5.land` · 2026-09-20 12:18:44 EDT
> **Observed since:** 2026-09-20 11:21:47 EDT
>
> Independent reproduction on clean master 624a29ea7 (2026-09-20, land agent for epic sase-12z.5): 'sase tool run check' fails at lint (symvision) with 26 of the 27 listed unused public symbols, byte-identical across two runs on an unmodified tree and again with only PNG goldens dirty. Remaining list: acquire_remote_clone_permit, configured_remote_clone_concurrency, remote_clone_lock_dir, try_remote_clone_permit (_store_clone_admission.py); can_retry_without_reference, clone_attempt_telemetry, clone_attempt_timeout, matching_clone_reference, remote_clone_args (_store_clone_remote.py); appears_as_agent, capacity_agent_family, capacity_record_is_live, capacity_run_started_at, capacity_timestamp, family_shell_id, family_shell_kind, family_shell_state, parsed_artifact_path, participates_in_runner_slots, tui_hold_membership_tribes, workflow_dir_name (_agent_runner_slot_capacity.py); gateway_builtin_argv, sase_command (host_support.py); observation, write_host_status (host_reporting.py); coherent (runtime_cache_generation.py). is_gear_eligible_row and service_enablement_chip no longer appear. Impact: 'just check' cannot pass for any agent on master, so epic sase-12z.5 landed its golden refresh with a known-red symvision gate.

> **+1** by `0o5` · 2026-09-20 12:58:55 EDT
> **Observed since:** 2026-09-20 12:09:12 EDT
>
> Independently reproduced on clean master 307872298 (temp worktree, no local changes): symvision reports 26 unused public symbols, i.e. every symbol listed here plus one more not yet on this bead: 'coherent' in src/sase/completion/runtime_cache_generation.py. Impact: 'just check' aborts at the symvision stage, so the toobig, validate, committed-plans and scoped-test stages never run for any agent.

> **+1** by `14--code` · 2026-09-20 13:06:11 EDT
> **Observed since:** 2026-09-20 11:17:37 EDT
>
> Independently reproduced 2026-09-20 on host apollo, workspace sase_17, master 624a29ea72. 'symvision src/sase' reports the same unused-public-function list (sdd/_store_clone_admission.py, sdd/_store_clone_remote.py, ace/tui/models/_agent_runner_slot_capacity.py, service/host_support.py, service/host_reporting.py, completion/runtime_cache_generation.py) and the output is byte-identical (cmp) with my working-tree changes stashed vs applied, so it is not caused by an unrelated TUI change. Note origin/master 598f1e8205 already edits service/host_support.py; re-run symvision on the newer tree before working this.

> **+1** by `15--code` · 2026-09-20 13:21:03 EDT
> **Observed since:** 2026-09-20 11:34:29 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_19 at master e99bd48ac4, on a clean tree (my tale's diff stashed): just _lint-symvision fails identically and aborts just check / sase tool run check at the lint stage. The reported list is now 26 symbols, not 27: is_gear_eligible_row (_proc_observer_models.py) and service_enablement_chip (bgcmd_list.py) no longer appear, everything else in this bead's list is still flagged (_store_clone_admission, _store_clone_remote, _agent_runner_slot_capacity, service/host_support, service/host_reporting, completion/runtime_cache_generation). Impact: the gate masks every later lint stage for any agent's just check.

> **+1** by `sase-11y.8` · 2026-09-20 13:40:11 EDT
> **Observed since:** 2026-09-20 10:31:28 EDT
>
> Independently reproduced during a sase-11y.8 rebase-conflict repair: on a detached checkout of pristine origin/master 68d9e0f65 (no sase-11y.8 changes) the exact symvision command from _lint-symvision fails with 26 unused-public symbols in the same sdd clone / runner-slot capacity / service host modules; the merged tree fails with the identical 26-symbol set, so the failure predates and is unrelated to that commit. Also masks the later 'just check' stages (toobig, validate, committed plans, test-scoped), which pass when run individually.

> **+1** by `15.w0--code` · 2026-09-20 14:52:23 EDT
> **Observed since:** 2026-09-20 13:33:27 EDT
>
> Independently reproduced 2026-09-20 at master HEAD 15763853b (workspace sase_10) while implementing an unrelated docs/YAML-only change (muse contributor size aliases). 'sase tool run check' fails at lint (symvision) with 25 unused public symbols (this bead says 27; the list is now 25) in exactly the files named here: sdd/_store_clone_admission.py, sdd/_store_clone_remote.py, ace/tui/models/_agent_runner_slot_capacity.py, service/host_support.py, service/host_reporting.py, plus completion/runtime_cache_generation.py (coherent). Ran the identical symvision command against a pristine git worktree of HEAD and got the same 25-symbol list, so it is pre-existing on master, not caused by my diff (which changes no Python symbols). Side effect: 'check' is fail-fast, so this red lint stage stops toobig, validate, committed-plans and test-scoped from ever running under 'sase tool run check'; I had to run them individually.

> **+1** by `0o9--code` · 2026-09-20 17:01:31 EDT
> **Observed since:** 2026-09-20 16:06:42 EDT
>
> Independent reproduction 2026-09-20 on origin/master ec7dbbfdf (workspace sase_32, clean tree after `just install`): `just _lint-symvision` still fails with "Unused public functions/classes", now 25 symbols in the same modules: sdd/_store_clone_admission.py, sdd/_store_clone_remote.py, ace/tui/models/_agent_runner_slot_capacity.py, service/host_support.py (gateway_builtin_argv, sase_command), service/host_reporting.py (observation, write_host_status) and completion/runtime_cache_generation.py (coherent). Two entries from this bead's list are already gone at this SHA (is_gear_eligible_row, service_enablement_chip). None of the 25 is in a file touched by my diff. Impact: `just check` is red at this gate.

> **+1** by `sase-11y.10.1.2` · 2026-09-20 17:24:52 EDT
> **Observed since:** 2026-09-20 14:38:49 EDT
>
> Independent repro 2026-09-20 during sase-11y.10.1.2 conflict repair: 'just _lint-symvision' on a pristine git-archive export of origin/master ec7dbbfdf fails with exactly 26 unused public symbols in the same modules (sdd/_store_clone_admission, sdd/_store_clone_remote, _agent_runner_slot_capacity, completion/runtime_cache_generation, plus service/host_support gateway_builtin_argv+sase_command and service/host_reporting observation+write_host_status). The list is identical before and after removing the service_host flag, so that change did not cause or fix it. It also aborts 'just check' at lint (symvision), so toobig/validate/validate-committed-plans/test-scoped never run; run those stages individually.

## Lineage

```mermaid
flowchart TD
    n0["sase-13s: just check fails at lint (symvision): 27 unused public symbols in sdd clone, runner-slot capacity, and service host split modules [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-14n.15.land][1] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->

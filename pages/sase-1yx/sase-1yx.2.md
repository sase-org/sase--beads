# Bead: sase-1yx.2 — Rails · survive reboots and failed gates for a multi-week run

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.2

**Status:** ◐ in_progress · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.2` · **Size:** large
**Created:** 2026-12-15 15:40:20 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

rails: re-arm dead WAITING epic runners after a reboot, fix dev-f (killed rows and swallowed failed branches), dev-6 (stale sase_core_rs), dev-e (install-dev rewrites plugins), and the cross-project bead-wait docs.

## Notes

[2026-12-16T00:29:27Z · sase-1yx.2.1.6] DEV-CLOSE: dev-e · fixed by phase sase-1yx.2.1.6 (plugin-sources): tools/_sase_install_plan.py dev-mode planning now keeps a plugin's explicit git, URL, or non-editable path source as CHANGE_KEEP "kept source" (target kind "other") instead of retargeting it to a sibling checkout or rewriting it to a bare PyPI requirement; a missing or ephemeral local path resolves durably with a warning. Evidence: tests/sase_install/test_plugin_policy.py::test_dev_keeps_git_url_and_path_plugin_sources, ::test_dev_keeps_other_sources_without_siblings, ::test_dev_missing_path_plugin_resolves_durable, ::test_dev_ephemeral_path_plugin_resolves_sibling (all failed before, pass after), ::test_pypi_mode_still_moves_other_sources_to_pypi (PyPI mode unchanged), tests/sase_install/test_run_dev_agreement.py::test_mixed_mode_with_kept_git_plugin_passes_dev_verify. sase update already preserves these sources (receipt.reconstruct). Landed SHA: the sase-1yx.2.1.6 commit on sase master.

[2026-12-16T04:00:04Z · sase-1yx.2.1.5] DEV-CLOSE: dev-6 · fixed by phase sase-1yx.2.1.5 (core-freshness). New tools/ensure_sase_core_checkout gates _setup, _install-venv (and rust-install, strict) on a sase-core checkout whose HEAD contains sase-core-revision.txt: it fetches/fast-forwards a stale clean checkout, falls back to the next candidate (checkout-local sase/repos/linked/sase-core, primary env dirs, ../sase-core), clones into the checkout-local path when none qualifies, else fails loudly (install-venv also fails without cargo); never installs the published sase-core-rs wheel silently. SASE_CORE_WHEEL and SASE_ALLOW_STALE_CORE=1 unchanged. Justfile precedence now prefers the checkout-local core over primary env dirs, so an agent-opened checkout stays on its own clone. Evidence: repro clone laid out as <host>/sase/repos/external/projects/sase installed published 0.44.2 silently (19 missing bindings, ~3.7k suite failures; binding subset 67 failed); after the fix the same layout cloned sase-core at pin 97430698, installed 0.46.6, binding subset 167 passed / 0 failed. Details on sase-1yx.2.1.5.

[2026-12-16T12:46:50Z · sase-1yx.2.1.4.1.3] DEV-CLOSE: dev-f · half a (gate-kill-guard): tests/gate_turn/test_kill_guard_exit.py (14 tests: CLI kill by agent name and session name; TUI focused, focused-folded-root, marked, group, clan, panel, tribe, custom, kill-all; pending sibling cancel via CLI and TUI; explicit gate-member kill) plus process-guard tests/test_agent_gate_kill_guard.py and tests/test_kill_named_agent_gate.py and row-guard tests/ace/tui/test_agent_gate_row_guard.py · check run bf68bd64482349a0378cf16913152513 · half b (gate-failed-branch): tests/gate_turn/test_failed_branch.py and gate_conformance/test_gate_turn_conformance.py::test_failed_shell_gate_takes_its_failed_branch_on_every_surface · check run 6e4a8ad75f322b8b2986ab8244c759a2

[2026-12-16T14:53:13Z · sase-1yx.2.1.4.1.land] REPAIR CLOSE: dev-f half a (gate_kill_guard), completed under phase sase-1yx.2.1.4. Immediate and durable termination now protect same-PGID gate siblings and markerless decision identities with live identity revalidation; turn-backed sudo finalizers carry the guard marker. TUI protected skips preserve the row, claim, artifacts, and notifications; focused and bulk selection, kill-and-edit, last-launch, kill-all, and preview paths recheck live gate state. Updated cancellation and agent-session docs and added mixed kill-all screenshot coverage. Verification: focused kill, TUI, sudo, and all gate_kill_guard_exit tests: 162 passed. Required sase tool run check passed, ToolRun eed0c89f938a14afe1bd4e5a6f0b83da. Visual snapshot update passed, report 02325a7b4be0416dae0699d7c98b18ba. Prior DEV-CLOSE evidence remains intact.

## Dependencies

- **Blocks:** [sase-1yx.6](sase-1yx.6.md) ◐ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) | [sase-1yx.2](sase-1yx.2.md) | 0 |

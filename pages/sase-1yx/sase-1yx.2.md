# Bead: sase-1yx.2 — Rails · survive reboots and failed gates for a multi-week run

[Bead Pages](../README.md) / [sase-1yx](README.md) / sase-1yx.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1n5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1n5.md) · **Assignee:** `sase-1yx.2` · **Size:** large
**Created:** 2026-12-15 15:40:20 EST · **Closed:** 2026-12-16 10:25:08 EST
**Plan:** [202612/bob\_loop\_umbrella.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_loop_umbrella.md)

## Description

rails: re-arm dead WAITING epic runners after a reboot, fix dev-f (killed rows and swallowed failed branches), dev-6 (stale sase_core_rs), dev-e (install-dev rewrites plugins), and the cross-project bead-wait docs.

## Notes

[2026-12-16T00:29:27Z · sase-1yx.2.1.6] DEV-CLOSE: dev-e · fixed by phase sase-1yx.2.1.6 (plugin-sources): tools/_sase_install_plan.py dev-mode planning now keeps a plugin's explicit git, URL, or non-editable path source as CHANGE_KEEP "kept source" (target kind "other") instead of retargeting it to a sibling checkout or rewriting it to a bare PyPI requirement; a missing or ephemeral local path resolves durably with a warning. Evidence: tests/sase_install/test_plugin_policy.py::test_dev_keeps_git_url_and_path_plugin_sources, ::test_dev_keeps_other_sources_without_siblings, ::test_dev_missing_path_plugin_resolves_durable, ::test_dev_ephemeral_path_plugin_resolves_sibling (all failed before, pass after), ::test_pypi_mode_still_moves_other_sources_to_pypi (PyPI mode unchanged), tests/sase_install/test_run_dev_agreement.py::test_mixed_mode_with_kept_git_plugin_passes_dev_verify. sase update already preserves these sources (receipt.reconstruct). Landed SHA: the sase-1yx.2.1.6 commit on sase master.

[2026-12-16T04:00:04Z · sase-1yx.2.1.5] DEV-CLOSE: dev-6 · fixed by phase sase-1yx.2.1.5 (core-freshness). New tools/ensure_sase_core_checkout gates _setup, _install-venv (and rust-install, strict) on a sase-core checkout whose HEAD contains sase-core-revision.txt: it fetches/fast-forwards a stale clean checkout, falls back to the next candidate (checkout-local sase/repos/linked/sase-core, primary env dirs, ../sase-core), clones into the checkout-local path when none qualifies, else fails loudly (install-venv also fails without cargo); never installs the published sase-core-rs wheel silently. SASE_CORE_WHEEL and SASE_ALLOW_STALE_CORE=1 unchanged. Justfile precedence now prefers the checkout-local core over primary env dirs, so an agent-opened checkout stays on its own clone. Evidence: repro clone laid out as <host>/sase/repos/external/projects/sase installed published 0.44.2 silently (19 missing bindings, ~3.7k suite failures; binding subset 67 failed); after the fix the same layout cloned sase-core at pin 97430698, installed 0.46.6, binding subset 167 passed / 0 failed. Details on sase-1yx.2.1.5.

[2026-12-16T12:46:50Z · sase-1yx.2.1.4.1.3] DEV-CLOSE: dev-f · half a (gate-kill-guard): tests/gate_turn/test_kill_guard_exit.py (14 tests: CLI kill by agent name and session name; TUI focused, focused-folded-root, marked, group, clan, panel, tribe, custom, kill-all; pending sibling cancel via CLI and TUI; explicit gate-member kill) plus process-guard tests/test_agent_gate_kill_guard.py and tests/test_kill_named_agent_gate.py and row-guard tests/ace/tui/test_agent_gate_row_guard.py · check run bf68bd64482349a0378cf16913152513 · half b (gate-failed-branch): tests/gate_turn/test_failed_branch.py and gate_conformance/test_gate_turn_conformance.py::test_failed_shell_gate_takes_its_failed_branch_on_every_surface · check run 6e4a8ad75f322b8b2986ab8244c759a2

[2026-12-16T14:53:13Z · sase-1yx.2.1.4.1.land] REPAIR CLOSE: dev-f half a (gate_kill_guard), completed under phase sase-1yx.2.1.4. Immediate and durable termination now protect same-PGID gate siblings and markerless decision identities with live identity revalidation; turn-backed sudo finalizers carry the guard marker. TUI protected skips preserve the row, claim, artifacts, and notifications; focused and bulk selection, kill-and-edit, last-launch, kill-all, and preview paths recheck live gate state. Updated cancellation and agent-session docs and added mixed kill-all screenshot coverage. Verification: focused kill, TUI, sudo, and all gate_kill_guard_exit tests: 162 passed. Required sase tool run check passed, ToolRun eed0c89f938a14afe1bd4e5a6f0b83da. Visual snapshot update passed, report 02325a7b4be0416dae0699d7c98b18ba. Prior DEV-CLOSE evidence remains intact.

[2026-12-16T14:59:19Z · sase-1yx.2.1.8] install-gate recording the rails rollout manifest ROLLOUT MANIFEST · rails · sase with the rails fixes
landed:    sase@9e7f0e43051d5b8e04fc088f0f87750e65650c68 (master HEAD; contains all seven phases below), sase-core pin b2b07fc402b765cb66fa85690080f8b89ca467a0 via in-tree sase-core-revision.txt (moved by 93b59ce877; no sase-core source change)
  rearm sase-1yx.2.1.1:            fa5ebf84b5cb5ada8dd894ddaa77003bf2496378, 62abb2c00a1a9175584232a2310f59cda8e9ee0d, 93b59ce8771d14149e33395492e680f30d15f931 (+38fca4606f, 7de14e31af)
  lost-monitors sase-1yx.2.1.2:    3d92f8a70f15ac6ec603a5c570af81eea26158fa, 9e7f0e43051d5b8e04fc088f0f87750e65650c68
  gate-failed-branch sase-1yx.2.1.3: 5d35c390322f2984fa7b00c50c17362d01457c0a
  gate-kill-guard sase-1yx.2.1.4:  0263557d84395178f03df0084b007047236b9919, 157dfd2a5283975360f0323f1675ac621e794c96, a7bc52cf64b2c12c3c78817da236750d54fda5c3
  core-freshness sase-1yx.2.1.5:   d98be1fec150afda421672431226ae2df99a1d3d
  plugin-sources sase-1yx.2.1.6:   04155e757dd2ede61f68caa4616bb5adfca3d4fb
  bead-wait-docs sase-1yx.2.1.7:   d579004b2c7f5ac5d2c91a8078773d9311c215cd
install:   athena first; apollo; Mac best-effort: the canonical dev global update
           (`sase update -y` with SASE_GLOBAL_INSTALL_BYPASS, from the host's primary
           sase checkout at or past the landed SHA — never a sase_N workspace), then
           `sase service restart` so the scheduler loads the new job
enable:    none beyond the install: the re-arm job ships enabled; off switch
           axe.routines.waits.jobs.epic_rearm.enabled: false
exposure:  none
live test: the re-arm report `sase axe job run epic_rearm -n` prints counts with
           would_submit=0 on a quiet host; `sase axe job list` shows epic_rearm;
           the installed checkout contains the landed SHAs
           (`git merge-base --is-ancestor`); no agent row was killed during install
rollback:  turn the re-arm job off with its config switch, then reinstall the
           previous SHA; harvest and running agents are untouched -r

[2026-12-16T15:24:46Z · sase-1yx.2.1.land] ROLLOUT MANIFEST ADDENDUM · rails (sase-1yx.2.1 land agent): the manifest above names sase@9e7f0e4305 as the landed HEAD. The gate-kill-guard repair sase@b55fc94ea8463207a263183d7eb91c99e04a1ea3 (plan 202612/gate_kill_guard_finish.md, sase-1yx.2.1.4.1) landed at 09:56, before the manifest was written, and belongs to this rollout. The install gate already covered it: 'sase version' on athena reports sase 0.19.0+600.gb55fc94ea with sase-core-rs 0.46.7 (editable from the primary checkout). 'sase axe job list' shows epic_rearm. Report mode 'sase axe job run epic_rearm -n' prints counts with would_submit=0. apollo and Mac are still best-effort per the manifest; this lander did not verify them. Landed set: 5d35c39032 04155e757d d579004b2c 93b59ce877 62abb2c00a 157dfd2a52 d98be1fec1 0263557d84 fa5ebf84b5 3d92f8a70f a7bc52cf64 9e7f0e4305 b55fc94ea8.

[2026-12-16T15:26:40Z · sase-1yx.2.1.land] PHASE VERIFIED by the sase-1yx.2.1 land agent (the cascade closed this phase when sase-1yx.2.1 closed). Every item in this phase's description is done and evidenced: (1) the epic_rearm job re-arms prior-boot-dead epic waiters (sase-1yx.2.1.1, installed, report mode would_submit=0); (2) dev-f is fixed in both halves, with accepted_failed gates taking branches.failed (sase-1yx.2.1.3) and the gate kill guard plus repair (sase-1yx.2.1.4, b55fc94ea8); (3) dev-6 core freshness (sase-1yx.2.1.5); (4) dev-e plugin sources (sase-1yx.2.1.6); (5) cross-project bead-wait docs (sase-1yx.2.1.7). Reboot-lost monitor notices and pure-sleep re-arm also landed (sase-1yx.2.1.2). DEV-CLOSE notes for dev-6, dev-e and dev-f, the ROLLOUT MANIFEST, and its b55fc94ea8 addendum are above. Exit tests: ToolRun c2af164c83ec38b727abca8b497447f3 (1596 passed). The containing epic sase-1yx is left to its own land agent; sase-1yx.6 (enforcement) is unblocked.

## Dependencies

- **Blocks:** [sase-1yx.6](sase-1yx.6.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) | [sase-1yx.2](sase-1yx.2.md) | 0 |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.78.cdx][1] | Verify whether the large support phase produced a child epic and what closed it | 2 |
| read-by | [agent:sase-1yx.2.1.land][2] | Need the parent link and confirm the cascade closed the rails phase | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.78.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->

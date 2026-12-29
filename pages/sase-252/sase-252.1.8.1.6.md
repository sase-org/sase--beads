# Bead: sase-252.1.8.1.6 — Drive the shared reboot operation from a terminal

[Bead Pages](../README.md) / [sase-252.1.8.1](sase-252.1.8.1.md) / sase-252.1.8.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-252.1.8](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.md) · **Assignee:** `sase-252.1.8.1.6` · **Size:** medium
**Created:** 2026-12-28 07:58:09 EST · **Closed:** 2026-12-28 18:32:34 EST
**Plan:** [202612/planned\_reboot.md](https://github.com/sase-org/sase--plans/blob/main/202612/planned_reboot.md)

## Description

cli: wire the bare command, wait and yes flags, progress, terminal cancellation, noninteractive behavior, completion and reference documentation.

## Notes

[2026-12-28T22:19:49Z · sase-252.1.8.1.6] PROPOSED FOLLOW-UP: Set GIT_EDITOR=true when running git rebase --continue in SDD bead conflict repair — src/sase/sdd/_repository_integration_repair.py:173 passes -c core.editor=true, which Git ignores when GIT_EDITOR=false is set in the environment (as in Antigravity agent shells). Observed reproducibly in tests/fakey/test_reboot_e2e.py::test_everybody_comes_back_in_their_place[shutdown] (failed 2/2 with GIT_EDITOR=false on git rebase --continue after semantic conflict resolution; passed 1/1 with GIT_EDITOR=true).

[2026-12-28T22:19:56Z · sase-252.1.8.1.6] Wired bare sase reboot, -w/--wait DURATION (shared parse_cli_duration rejecting invalid and nonfinite values), and -y/--yes through run_reboot with TerminalRebootUI in src/sase/main/_reboot_terminal.py and src/sase/main/reboot_handler.py. Kept status [-j], resume NAME|-a, help, and subcommand completion independent; disabled long-option abbreviation on the reboot action and rejected mixed action flags with status/resume. Implemented /dev/tty-only confirmation (affirmative y only, never consumes piped stdin), exclusive sudo authentication handoff with termios restore on abort/failure, Esc and Ctrl-C cancellation through waits/pauses (ignoring arrow-key escape sequences and post-order SIGINT/SIGHUP), SIGTERM/SIGHUP rollback before order and rebooting preservation after order, interactive exception prompts polling ended(), distinct exit codes (0/1/2/3/130) distinguishing cancellation and partial recovery without leaking private paths, foreground/writes/duration-hint completion policy, regenerated CLI/completion docs, and updated docs/reference/automation/reboot-recovery.md. Removed --epic-symbol 'sase-252.1.8.1.6(run_reboot)' from Justfile. For sase-252.1.8.1.7 (integration): handle_reboot_command(args, store=..., deps=..., tty_path=...) accepts an injected _RebootDeps and store to drive the full CLI and TerminalRebootUI with a harmless pipe helper. Verified: all 21 pre-test stages of just check passed (fmt, ruff, mypy 7351+112 files, symvision with linked sase-bob open, feature flags, pyscripts, test waits, shared utilities, eager annotations, changelog, terminology audit, docs contract, docs build+3310 URLs, sase validate, committed plans, epic-symbol freshness); 777+ reboot/completion/CLI/terminal tests passed (including 36 PTY/signal/subprocess terminal tests, 41 marker/display/terminology/signal audits, 22 zsh smoke, bash smoke, CommandLineGrammar candidates); 16/16 fakey reboot tests passed (15/16 under GIT_EDITOR=false + 1/1 rerun of test_everybody_comes_back_in_their_place[shutdown] with GIT_EDITOR=true). Handing full just check to a prepared-completion verify monitor with bead_action=close.

[2026-12-28T23:27:51Z · sase-252.1.8.1.6--1] PROPOSED FOLLOW-UP: Handle commit conflicts without invoking a provider in no-model host completion — src/sase/finalizers/commit_dispatch.py does not receive mode="no_model" from controller_run/controller_cycle, so when sase stitch create returns EXIT_CODE_CONFLICT during prepared host completion, builtin@commit calls resolve_commit_conflict -> _NoModelProvider.invoke() (RuntimeError: "no-model host completion must not invoke a provider") and leaves an active rebase in the workspace instead of surfacing a typed conflict recovery reason.

[2026-12-28T23:28:26Z · sase-252.1.8.1.6--1] Verified full just check passed on verify monitor kznze7 (ToolRun 47d995a755aad92cb5429a1373fa84d3, exit 0, VERDICT pass, KNOWN 0, FLAKY 0, all 22 stages). Host completion hit a 1-line rebase conflict in generated src/sase/footprint/catalog.jsonl against ca13106c9f on origin/master (and no-model conflict repair aborted); resolved cleanly on top of origin/master (3ac0a510de), regenerated catalog/docs/completion spec via just fix (3890 -> 3892 entries), and re-verified 184 footprint/completion/reboot CLI+terminal tests, ruff, catalog/spec checks, and docs checks.

[2026-12-28T23:32:34Z · sase-252.1.8.1.6--1] Closed by explicit `sase stitch create -B close` after create_commit landed 7767fedfb5 ("feat(reboot): drive the shared reboot operation from a terminal"). The commit author requested bead completion after verifying the bead scope. Reopen with `sase bead open sase-252.1.8.1.6` if more work remains.

## Dependencies

- **Depends on:** [sase-252.1.8.1.5](sase-252.1.8.1.5.md) ✓ · ⧖ 2026-12-28
- **Blocks:** [sase-252.1.8.1.7](sase-252.1.8.1.7.md) ✓ · ⧖ 2026-12-28

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-252.1.8.1.6](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.6.md) | [sase-252.1.8.1.6](sase-252.1.8.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`7767fed`](https://github.com/sase-org/sase/commit/7767fedfb589a00a3bbd3d9ba8121070cf5c28f0) | feat(reboot): drive the shared reboot operation from a terminal | [sase-252.1.8.1.6](sase-252.1.8.1.6.md) | 2026-12-28 18:30:53 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-252.1.8.1.5][1] | Coordinate with sibling phases of the reboot operation | 1 |
| read-by | [agent:sase-252.1.8.1.6--1][2] | Verify bead status, notes, and completion requirements after verify monitor passed | 1 |
| read-by | [agent:sase-252.1.8.1.7][3] | Prior phase notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-252.1.8.1.6.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-252.1.8.1.7/README.md

<!-- sase:referenced-by:end -->

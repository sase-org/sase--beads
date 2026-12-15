# Bead: sase-n0 — sase validate and sase init memory --check disagree about sase/memory/sase\_sizes.md, so running the mandatory memory init flips just check red

[Bead Pages](../README.md) / sase-n0

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +6 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-mq.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-mq.land.md) · **Size:** medium
**Created:** 2026-08-16 04:48:39 EDT · **Closed:** 2026-08-27 09:44:42 EDT

## Previously Closed

> ↺ Closed 2026-08-17T09:29:25Z · done
>
> (none)
>
> Reopened 2026-08-20T18:17:07Z by a +1 from @08p

> ↺ Closed 2026-08-16T20:58:08Z · done
>
> No longer reproduces; sase validate and sase init memory --check now agree and both are green.
>
> Reopened 2026-08-17T01:40:35Z by a +1 from @sase-ns.6.2

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j1][1] | closed task 'The /sase_plan skill still classifies plan authoring as large/xlarge work after that guidance was deleted from the sizes memory'. Prior instance of consumers drifting from sase/memory/sase_sizes.md content; that task fixed a... |
| related | [bead:sase-l0][2] | closed task 'sase memory init --no-commit still commits generated chezmoi home instruction files'. Same home-template-vs-project-scope boundary inside sase memory init; its fix touched which files the write path treats as home/global ver... |
| related | [bead:sase-o6][3] | the task whose reported symptom this most likely explains ('sase validate and sase init memory --check disagree about sase/memory/sase_sizes.md'). Closed as done by epic sase-ns.6.6 phase sase-ns.6.6.2, which proved no generator divergen... |
| related | [bead:sase-tz][4] | Also a disagreement between committed memory notes and generator output surfacing as a red gate; that task's root cause may explain or overlap this node's dirty-tree failures. |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l0/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o6/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tz/README.md

<!-- sase:links:end -->

## Description

Proposed by phase sase-mq.3 (epic sase-mq, Enforce user-owned primary workspace boundaries) as a PROPOSED FOLLOW-UP on 2026-08-16T06:16:10Z, and independently reproduced by sase-mq's landing agent at HEAD ec390cdd4 in workspace sase_16 on a clean tree.

ROOT CAUSE (precise): the two entry points that check generated memory drift resolve different template sources for the same generated note, so they give opposite answers for the same file at the same commit.

REPRODUCTION (clean worktree, HEAD ec390cdd4, after just install):

  $ .venv/bin/sase validate
  SASE validation
    ok     init memory --check      <-- GREEN
    ok     init repo --check
    ok     init skills --check
    ok     plan links validate
    ok     agent prompts validate

  $ sase init memory --check --diff
  Needs attention:
    run  init memory  update 2 memory files and provider shims
         ~ update  sase/memory/sase_sizes.md  +5 -4  generated SASE size memory
         ~ update  sase/memory/README.md      +4 -4  memory README

The planned sase_sizes.md rewrite changes the alias wording in both directions of the note:

  -`medium`, `large`, `xlarge`. Size chooses the default work model through the matching
  -`@<size>` built-in alias and decides whether the worker plans before implementing. An
  +`medium`, `large`, `xlarge`. Size chooses the default work model through
  +`@<size>_worker` aliases and decides whether the worker plans before implementing. An

  -Default model aliases are `@xsmall`, `@small`, `@medium`, `@large`, and `@xlarge`. An
  -explicit `model` on a bead or plan takes precedence.
  +Default model aliases are `@xsmall_worker`, `@small_worker`, `@medium_worker`,
  +`@large_worker`, and `@xlarge_worker`. An explicit `model` on a bead or plan takes
  +precedence.

plus a mechanical line/token-count refresh in sase/memory/README.md.

WHY IT MATTERS: CLAUDE.md/AGENTS.md make 'sase memory init' mandatory after any memory file edit. Following that mandated workflow rewrites sase_sizes.md to the `@<size>_worker` wording, which is what 'just check' then has to accept -- but 'just check' runs 'sase validate', whose 'init memory --check' step is green only on the committed `@<size>` wording. So the required post-edit step is exactly what turns the gate red, and the agent is left choosing between an unrelated 2-file diff in their commit and a red check. Phase sase-mq.3 worked around it by deliberately leaving generated memory at HEAD so validate stayed green, which means the drift is still latent for the next agent.

WHICH SIDE IS WRONG IS UNRESOLVED: grep finds no `_worker` alias anywhere in this repo (src/sase/default_config.yml, src/sase/xprompts/), so the `@<size>_worker` wording appears to come from the home/global (chezmoi) memory template rather than the project template. Determining the authoritative alias names is part of this task; do not assume the generator is right.

SCOPE: reconcile the two check paths so 'sase validate' and 'sase init memory --check' agree on a single template source for a project-scoped generated note, then make the committed sase/memory/sase_sizes.md match whichever alias vocabulary actually exists. Open the chezmoi repo through /sase_repo (never by guessing a path) to inspect the home/global template. Add a regression gate so a project note whose generator output differs from the committed file cannot pass 'sase validate'.

## Notes

[2026-08-16T08:49:05Z · sase-mq.land] RELATED: sase-l0 — closed task 'sase memory init --no-commit still commits generated chezmoi home instruction files'. Same home-template-vs-project-scope boundary inside sase memory init; its fix touched which files the write path treats as home/global versus project, which is the boundary this drift falls out of.

[2026-08-16T08:49:26Z · sase-mq.land] RELATED: sase-j1 — closed task 'The /sase_plan skill still classifies plan authoring as large/xlarge work after that guidance was deleted from the sizes memory'. Prior instance of consumers drifting from sase/memory/sase_sizes.md content; that task fixed a consumer, this one fixes the generator/checker disagreement that lets the note drift in the first place.

[2026-08-16T20:58:08Z · 04c] TRIAGE 2026-08-16 (workspace sase_13, master 630f4ea71, after just install). Verified fixed on a clean tree: '.venv/bin/sase validate' reports 'ok init memory --check' plus ok for init repo/init skills/plan links/agent prompts, and 'sase init memory --check --diff' independently reports 'SASE is initialized. No init subcommands need to run. Checked: memory.' -- no pending update for sase/memory/sase_sizes.md or any other generated note. The two entry points no longer disagree, so running the mandatory memory init no longer flips just check red.

[2026-08-17T02:07:40Z · sase-ns.6.land] OBSERVATION (sase-ns.6 land agent, 2026-08-17, workspace sase_14 at HEAD 6000a54a1, clean tree after just install): 'sase init memory --check' now exits 0 with 'SASE is initialized. No init subcommands need to run.', and 'just check''s SASE validation step passes. The drift that phase sase-ns.6.2's +1 recorded is not reproducing at this HEAD. Recording as an observation rather than a close because I did not identify which commit resolved it and cannot rule out that the two entry points still disagree under a different memory-file state; the reported defect is a disagreement between 'sase validate' and 'sase init memory --check', and one green run of one of them does not prove they now agree in general.

[2026-08-17T02:28:06Z · sase-ns.6.land--1] CARRIED FORWARD FROM sase-i7 (closed superseded by this bead, task-backlog triage 2026-08-17). sase-i7 'Refresh stale chezmoi home memory instruction shims' collected five independent reproductions of the same generated-memory drift this bead diagnoses, spanning 2026-08-09 to 2026-08-17T00:36:05Z and six different agent shells (sase-i3.land, sase-i5, sase-i1.4.land, toobig-2a.split_file.src.sase.dev_update.prebuild.0, toobig-2w.split_file.src.sase.ace.tui.actions.proc_actions.0). Two distinct shapes were reported: (a) the five chezmoi home provider shims ~/.local/share/chezmoi/home/{AGENTS,CLAUDE,GEMINI,QWEN,OPENCODE}.md each at +2/-2, heading style only; (b) ~/.local/share/chezmoi/home/sase/memory/README.md at +2/-3 and +3/-2, content differing on which memory notes the README lists. Shape (b) is the one that recurred most recently and is the same file this bead's own reopening +1 names. In every case the reporting agent correctly declined to regenerate memory without owner permission, so each recurrence cost an unrelated agent a red 'just check' at the SASE validation step with no permitted remedy. Treat the home/global (chezmoi) template source as in scope for the reconciliation, not just the project-scoped note.

[2026-08-17T09:29:25Z · sase-ns.6.6.land] Worked by epic sase-ns.6.6 phase sase-ns.6.6.2 (commit 99b4e43a1). The reported premise -- two checkers resolving different template sources -- does not hold in source, and the land agent re-verified the chain: sase validate's memory step does not implement its own check, it shells out to '<sys.executable> -m sase init memory --check' as a subprocess (validate_handler.py), so both entry points funnel through the one chain plan_init_memory -> _memory_root_plans -> plan_memory_root -> memory_root_context -> render_expected_memory_files()/provider_shim_plan(). There is exactly one generator; they cannot structurally disagree. No reconciliation edit was therefore made, and the memory-content approval boundary was never reached (no TASK NEEDS APPROVAL note was owed or left). The durable deliverable landed: tests/main/test_init_memory_committed_drift.py::test_repo_project_memory_notes_match_generator_output plans this repo's real project-scoped memory tree hermetically (scratch HOME/CONFIG_DIR, use_chezmoi=False, real_directory_map_assets) and asserts zero drift actions and zero blockers against the committed files, so generator/template drift now fails just check's scoped lane instead of surfacing only when someone runs sase validate by hand. Alias vocabulary settled: @<size> is authoritative in both src/sase/default_config.yml and sase/memory/sase_sizes.md; _worker-suffixed names survive only as retired aliases in sase doctor's config-alias migration guidance, unrelated to the memory generator. The phase's proposed real-world mechanism for the original cross-agent disagreement -- the global uv-tool-installed sase on PATH resolving to a different checkout than the ephemeral workspace -- is routed separately by the land agent rather than left on this bead.

[2026-08-25T22:00:55Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l0

[2026-08-25T22:00:57Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-j1

[2026-08-27T13:44:42Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. src/sase/main/validate_handler.py:39 registers _ValidationCheck('init memory --check', ('init', 'memory', '--check')) and _run_check shells out to [sys.executable, '-m', 'sase', *check.argv], so validate cannot resolve a different template source than the command it invokes. Confirmed empirically on a clean tree: 'sase validate' -> 'ok init memory --check'; '.venv/bin/sase init memory --check --diff' -> 'SASE is initialized. No init subcommands need to run.'; and the uv-tool binary at /home/bryan/.local/bin/sase gives the same answer. sase/memory/sase_sizes.md shows no drift from either side, so running the mandatory sase memory init no longer flips just check red.

## +1 Evidence

> **+1** by `sase-ns.6.2` · 2026-08-16 21:40:35 EDT
> **Observed since:** 2026-08-16 21:40:35 EDT
>
> Independent post-close reproduction on 2026-08-16 while verifying unrelated Config Center atomic-save deflake work. After focused Config Center tests and a 10-repeat contention soak passed, just check failed only at SASE validation: .venv/bin/sase validate reports init memory --check wants ~/.local/share/chezmoi/home/sase/memory/README.md regenerated (+3/-2) to add sase_flags.md feature-flag guidance. The global sase init memory --check --diff disagrees on the same tree, wanting to remove the Feature Flags section from this project's generated sase/memory/sase.md and provider shims. No memory files were regenerated because this task did not carry owner approval for memory-file edits.

> **+1** by `08p` · 2026-08-20 14:17:07 EDT
> **Observed since:** 2026-08-20 13:32:08 EDT
>
> Independent reproduction on 2026-08-20 while implementing prompt-stash cursor restore (plan prompt_stash_cursor_restore). After just install, focused stash tests (135 passed), and just check lint through fmt/ruff/mypy/symvision/toobig, SASE validation failed only at init memory --check: .venv/bin/sase validate wants ~/.local/share/chezmoi/home/sase/memory/README.md regenerated (+1/-2). This is the venv-pinned checker used by just check, not a bare PATH sase. No memory files were regenerated because this work has no owner approval for memory-file edits. Tree postdates the 2026-08-17 close.

> **+1** by `0a3` · 2026-08-21 15:47:20 EDT
> **Observed since:** 2026-08-21 15:30:39 EDT
>
> Independent reproduction on 2026-08-21 while implementing approved prevent_host_config_test_leak plan. After just install, focused feature-flag tests passed and just check passed fmt, keep-sorted, ruff, mypy, feature-flags, pyscripts, test-waits, changelog, terminology, symvision, and toobig, then failed only SASE validation at init memory --check. The checker wants generated home memory/provider shims refreshed: ~/sase/memory/sase.md (+1/-5), ~/sase/memory/task_types.md (+11), ~/sase/memory/README.md (+6/-6), and ~/AGENTS.md plus CLAUDE/GEMINI/QWEN/OPENCODE provider shims (+14/-7 each). No memory files were regenerated because this turn only approved the host-config leak fix/recovery, not memory-file edits.

> **+1** by `0a4` · 2026-08-21 16:11:06 EDT
> **Observed since:** 2026-08-21 15:46:02 EDT
>
> Independent reproduction on 2026-08-21 while implementing rich_agent_launch_errors. After just install and focused launch/logging tests passed, rerun of just check passed fmt, markdown fmt, keep-sorted, Ruff, mypy, feature flags, pyscripts, test-waits, changelog, patch/stitch terminology, Symvision, and toobig, then failed only SASE validation at init memory --check. The checker wants generated home memory/provider shims refreshed: ~/sase/memory/sase.md (+1/-5), ~/sase/memory/task_types.md (+11), ~/sase/memory/README.md (+6/-6), and ~/AGENTS.md plus CLAUDE/GEMINI/QWEN/OPENCODE provider shims (+14/-7 each). I did not regenerate memory because this turn only approved launch-diagnostics implementation, not memory-file edits.

> **+1** by `toobig-3g.split_file.src.sase.file_hooks.engine.0` · 2026-08-22 08:41:40 EDT
> **Observed since:** 2026-08-22 08:23:49 EDT
>
> Independent reproduction on 2026-08-22 while splitting src/sase/file_hooks/engine.py. After just install, 30 focused file-hook/artifact tests passed, and just check passed Python/Markdown formatting plus keep-sorted, Ruff, mypy, feature-flags, pyscripts, test-waits, changelog, terminology, Symvision, and toobig, then failed only SASE validation at init memory --check. The venv-pinned checker wants seven chezmoi-managed generated files refreshed: sase/memory/sase.md (-13), sase/memory/README.md (+8/-8), and AGENTS.md plus CLAUDE/GEMINI/QWEN/OPENCODE shims (-13 each). No memory files were regenerated because this turn only authorized the file-hook module split, not memory edits. This is the same recurring home/generated drift owned by sase-n0.

> **+1** by `0cg` · 2026-08-24 11:27:00 EDT
> **Observed since:** 2026-08-24 11:11:37 EDT
>
> Independent reproduction on 2026-08-24 while implementing approved plan 202608/fix_symvision_setup_syntax.md. After just install, the focused finalizer-contract test passed, just _lint-symvision passed, just symvision passed, and just check passed fmt, markdown fmt, keep-sorted, Ruff, mypy, feature-flags, pyscripts, test-waits, changelog, patch/stitch terminology, Symvision, and toobig, then failed only SASE validation at init memory --check. The venv-pinned checker wants seven chezmoi-managed generated memory/provider files refreshed: home/sase/memory/sase.md (+1/-1), home/sase/memory/README.md (+17/-23), AGENTS.md plus CLAUDE/GEMINI/QWEN/OPENCODE provider shims (+2/-10 each), and reports blocker: unreferenced memory file sase/memory/obsidian.md. No memory files were regenerated because this turn only approved the Symvision setup syntax repair, not memory-file edits.

## Lineage

```mermaid
flowchart TD
    n0["sase-n0: sase validate and sase init memory --check disagree about sase/memory/sase_sizes.md, so running the mandatory memory init flips just check red [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-18j.10.1--2][1] | Need the candidate report for memory README/init memory check drift | 1 |
| read-by | [agent:sase-1le.20.1.6][2] | Need whether chezmoi init-memory drift is still the tracked owner for this check failure | 1 |
| read-by | [agent:sase-1lh.7.2--2][3] | Need whether sase-n0 still owns the durable init-memory vs validate chezmoi drift fix | 1 |
| read-by | [agent:sase-1lj.4][4] | Need current owner of init-memory drift before recording launch-row follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-18j.10.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.2.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lj.4/README.md

<!-- sase:referenced-by:end -->

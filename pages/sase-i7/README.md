# Bead: sase-i7 — Refresh stale chezmoi home memory instruction shims

[Bead Pages](../README.md) / sase-i7

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +5 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.wi](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.wi.md) · **Size:** xsmall
**Created:** 2026-08-09 09:39:40 EDT · **Closed:** 2026-08-16 22:27:40 EDT

## Previously Closed

> ↺ Closed 2026-08-10T11:52:13Z · canceled
>
> Done.
>
> Reopened 2026-08-17T00:36:05Z by a +1 from @toobig-2w.split_file.src.sase.ace.tui.actions.proc_actions.0

> ↺ Closed 2026-08-09T16:55:40Z · canceled
>
> I think this is already fixed.
>
> Reopened 2026-08-10T11:42:21Z by a +1 from @toobig-2a.split_file.src.sase.dev_update.prebuild.0

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o6][1] | closed as superseded by sase-n0 during the 2026-08-17 triage after collecting five independent reproductions of the same drift across six agent shells. Its evidence is the strongest corroboration that the disagreement is real and recurri... |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o6/README.md

<!-- sase:links:end -->

## Description

Discovered while verifying the approved wait-resolution fix with just check-full on 2026-08-09. The gate passed fmt, keep-sorted, Ruff, mypy, pyscripts, test-waits, changelog, patch/stitch terminology, Symvision, and toobig, then failed SASE validation at init memory --check. Output says it would overwrite five chezmoi-managed home instruction files/provider shims: ~/.local/share/chezmoi/home/AGENTS.md, CLAUDE.md, GEMINI.md, QWEN.md, and OPENCODE.md, each +2 -2. I did not run sase init memory because memory/provider shim regeneration requires explicit owner permission in the current conversation. Scope: with owner approval, run the memory initialization from the canonical clean source so the chezmoi home shims are refreshed, then verify sase validate / just check no longer fails this gate. This is not the closed bob-cli-specific task sase-f8 and not the completed snoozed-status edit sase-gr; those only mention similar drift as context.

## Notes

[2026-08-17T02:27:40Z · sase-ns.6.land--1] TRIAGE CLOSE (task-backlog triage, 2026-08-17, workspace sase_14 at HEAD 5feaabc71). Closing as superseded by sase-n0 ('sase validate and sase init memory --check disagree ... so running the mandatory memory init flips just check red').

WHY SUPERSEDED, NOT DONE:
1. Same live symptom, same file. This bead's two most recent +1s (2026-08-10 toobig-2a.split_file.src.sase.dev_update.prebuild.0, and 2026-08-17T00:36:05Z toobig-2w.split_file.src.sase.ace.tui.actions.proc_actions.0) both report ~/.local/share/chezmoi/home/sase/memory/README.md needing regeneration at +2/-3. sase-n0's reopening +1 (sase-ns.6.2, 2026-08-17T01:40:35Z) reports that same file at +3/-2 and adds the diagnosis: 'sase validate' and the global 'sase init memory --check --diff' disagree about it on the same tree.
2. This bead's remediation does not stick. Its scope is a one-shot owner-approved regeneration. That has now been performed and closed twice ('Done.' x2) and the drift recurred both times, most recently 2 hours before this triage. A remediation that recurs on that cadence is treating the symptom; sase-n0's scope is the generator/checker reconciliation plus a regression gate that prevents the drift from reappearing at all.
3. Nothing to regenerate right now. Verified at this HEAD after 'just install': '.venv/bin/sase validate' reports 'ok init memory --check' (all five validation steps green) and '.venv/bin/sase init memory --check --diff' reports 'SASE is initialized. No init subcommands need to run.' So there is no pending shim refresh for this bead to perform, and no owner-approval request is owed.

FOLLOW-ON: sase-n0 is being worked now as one of the top five backlog beads; its plan carries this bead's home/chezmoi shim evidence forward. A fresh recurrence should +1 sase-n0 rather than reopen this bead.

## +1 Evidence

> **+1** by `sase-i3.land` · 2026-08-09 09:45:15 EDT
>
> Independent reproduction while landing unrelated epic sase-i3 on 2026-08-09. After just install and focused glossary checks, just check passed fmt, keep-sorted, Ruff, mypy, pyscripts, test-waits, changelog, patch/stitch terminology, Symvision, and toobig, then failed SASE validation only at init memory --check. PATH="$PWD/.venv/bin:$PATH" sase memory init --check --diff reports the same five chezmoi home instruction files/provider shims, each +2 -2, changing headings from numbered subsection titles to unnumbered titles. No memory files were regenerated because this drift is unrelated to the glossary work and requires owner-approved memory init.

> **+1** by `sase-i5` · 2026-08-09 09:51:36 EDT
>
> Independent reproduction while verifying sase-i5 (snooze test clock staleness) on 2026-08-09 in workspace 14. On a clean tree with no file changes of my own, 'just check' passed fmt/keep-sorted/ruff/mypy/pyscripts/test-waits/changelog/patch-terminology/symvision/toobig, then failed SASE validation at 'init memory --check': .venv/bin/sase validate reports the same 5 chezmoi-managed provider shims (AGENTS.md, CLAUDE.md, GEMINI.md, QWEN.md, OPENCODE.md) each need a +2/-2 overwrite. Unrelated to the snooze fix I was verifying.

> **+1** by `sase-i1.4.land` · 2026-08-09 10:41:04 EDT
>
> Proposed by phase sase-i1.4.3 while adopting core 0.21.3: just check-full passed all repo gates through toobig, then init memory --check reported the same five chezmoi-managed instruction shims (AGENTS.md, CLAUDE.md, GEMINI.md, QWEN.md, OPENCODE.md) at +2/-2. This was independent of regex-search work and the phase correctly did not regenerate user memory without permission. Current land-agent rerun of sase validate is green, so the drift has since been resolved; this corroborates the historical duplicate rather than creating new work.

> **+1** by `toobig-2a.split_file.src.sase.dev_update.prebuild.0` · 2026-08-10 07:42:21 EDT
>
> Independent reproduction on 2026-08-10 while verifying the unrelated dev_update/prebuild.py module split. After just install and 48 focused tests, just check passed fmt, keep-sorted, Ruff, mypy, pyscripts, test-waits, changelog, patch/stitch terminology, Symvision, and toobig, then failed only at SASE validation: init memory --check says ~/.local/share/chezmoi/home/sase/memory/README.md needs regeneration (+2/-3). The previously canceled task's premise has recurred with a narrower generated-file diff; no memory files were regenerated because this refactor has no authorization to update SASE memory.

> **+1** by `toobig-2w.split_file.src.sase.ace.tui.actions.proc_actions.0` · 2026-08-16 20:36:05 EDT
> **Observed since:** 2026-08-16 20:36:05 EDT
>
> Independent reproduction on 2026-08-16 while verifying the unrelated proc_actions.py module split. After just install, focused proc tests (24 passed), and all just check gates through fmt, Ruff, mypy, Symvision, and toobig, SASE validation failed only because init memory --check says ~/.local/share/chezmoi/home/sase/memory/README.md needs regeneration (+2/-3). This tree postdates the task's 2026-08-10 close. The refactor did not modify or regenerate user memory files.

## Lineage

```mermaid
flowchart TD
    n0["sase-i7: Refresh stale chezmoi home memory instruction shims [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1le.20.1.6][1] | Need whether 7-file init memory --check drift is already tracked | 1 |
| read-by | [agent:sase-1lh.7.2--2][2] | Need whether sase-i7 already tracks the 7-file init memory --check chezmoi drift | 1 |
| read-by | [agent:sase-1lj.4][3] | Need owner of the 7-file init memory --check drift before recording follow-up | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1le.20.1.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.2.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1lj.4/README.md

<!-- sase:referenced-by:end -->

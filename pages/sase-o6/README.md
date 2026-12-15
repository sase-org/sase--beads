# Bead: sase-o6 — The global 'sase' on PATH is a uv tool install pinned to a separate checkout, so ad hoc 'sase init memory --check' compares a workspace against the wrong templates

[Bead Pages](../README.md) / sase-o6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ns.6.6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ns.6.6.land.md) · **Size:** medium
**Created:** 2026-08-17 05:33:23 EDT · **Closed:** 2026-08-17 13:56:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-i7][1] | closed as superseded by sase-n0 during the 2026-08-17 triage after collecting five independent reproductions of the same drift across six agent shells. Its evidence is the strongest corroboration that the disagreement is real and recurri... |
| related | [bead:sase-n0][2] | the task whose reported symptom this most likely explains ('sase validate and sase init memory --check disagree about sase/memory/sase_sizes.md'). Closed as done by epic sase-ns.6.6 phase sase-ns.6.6.2, which proved no generator divergen... |
| related | [bead:sase-pj][3] | the same class of stale-install trap on the other side (the global 'sase' on PATH is a uv tool install pinned to a separate checkout). A live symptom of that one is visible in this very workspace: every global 'sase bead ...' invocation... |
| related | [bead:sase-vu][4] | Both are about sase memory init reaching for a host-global path instead of the checkout the agent is actually working in: sase-o6 the installed CLI, sase-vu the chezmoi home-root write target. |
| related | [bead:sase-vv][5] | Likely mechanism: the global sase on PATH is a uv tool install pinned to a separate checkout, so a regeneration run there can lag the commits it should carry. Confirm that install is current before running sase memory init. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-i7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n0/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pj/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vu/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vv/README.md

<!-- sase:links:end -->

## Description

ROOT CAUSE (verified in this environment, not inferred): /home/bryan/.local/bin/sase is a uv tool install -- its shebang is /home/bryan/.local/share/uv/tools/sase/bin/python3 -- editable-installed against a separate checkout at ~/projects/github/sase-org/sase. It is versioned independently of any ephemeral sase_<N> workspace. Proof at the time of filing: the global 'sase --help' prints a flat comma-separated subcommand list with no 'flag' entry, while this workspace's own .venv/bin/sase prints the current grouped help and 'sase flag --help' resolves to 'Inspect the code-owned SASE feature-flag registry and scaffold a new flag plus its dedicated removal bead'. Two different builds, both answering to the name 'sase'.

WHY IT MATTERS: memory-drift checking compares a checkout's COMMITTED memory files against the templates and generator carried by whichever sase build runs the check. just check's validate recipe pins {{venv_bin}}/sase, so it always matches the workspace tree and is trustworthy. But an agent that types a bare 'sase init memory --check' or 'sase memory init --check' -- exactly what the mandatory memory-init workflow invites -- runs the global build instead, comparing this workspace's committed files against a different checkout's templates. Whenever the two checkouts sit at different commits, that reports drift that does not exist in the tree under test (or hides drift that does).

WHY THIS IS PROBABLY THE ANSWER TO A LONG-RUNNING PUZZLE: task sase-n0 collected five independent reproductions across six agent shells between 2026-08-09 and 2026-08-17 of 'sase validate says green but sase init memory --check says drift', and sase-i7 was closed as superseded into it. Epic sase-ns.6.6 phase sase-ns.6.6.2 then established structurally that no generator divergence exists in source: sase validate's memory step shells out to '<sys.executable> -m sase init memory --check' as a subprocess, so both entry points funnel through the identical chain plan_init_memory -> _memory_root_plans -> plan_memory_root -> memory_root_context -> render_expected_memory_files()/provider_shim_plan(). Two entry points over one generator cannot disagree -- unless they are two different INSTALLS of that generator, which is precisely what a bare 'sase' versus '{{venv_bin}}/sase' gives you. The reported disagreements also match this shape: they were heading-style and memory-README-listing diffs, i.e. template-version skew rather than logic errors.

DECIDE AND IMPLEMENT ONE OF: (a) keep the global tool install synced with master -- a chezmoi apply hook, a post-merge reinstall, or a staleness warning the CLI prints when its own build predates the workspace it is invoked in; or (b) document that bare 'sase' memory-drift checks are unreliable outside just check, and make the mandatory memory-init workflow name the venv-pinned invocation explicitly wherever it appears in agent instructions. Option (a) is the durable fix; option (b) is cheap and immediate. They are not exclusive.

NOTE ON SCOPE: option (a) may reach the chezmoi repo, which must be opened through /sase_repo rather than by path. Editing generated memory files or agent instruction shims to carry option (b)'s wording requires explicit user permission per CLAUDE.md -- leave a TASK NEEDS APPROVAL note rather than editing them unilaterally.

PROPOSED BY: phase bead sase-ns.6.6.2 of epic sase-ns.6.6, as a PROPOSED FOLLOW-UP note on 2026-08-17T08:20:46Z; routed to a task bead by that epic's land agent, which independently re-verified both installs.

## Notes

[2026-08-17T09:33:43Z · sase-ns.6.6.land] RELATED: sase-n0 — the task whose reported symptom this most likely explains ('sase validate and sase init memory --check disagree about sase/memory/sase_sizes.md'). Closed as done by epic sase-ns.6.6 phase sase-ns.6.6.2, which proved no generator divergence exists in source and landed the regression gate tests/main/test_init_memory_committed_drift.py. This task covers the remaining install-level mechanism, which that structural finding does not address.

[2026-08-17T09:33:57Z · sase-ns.6.6.land] RELATED: sase-i7 — closed as superseded by sase-n0 during the 2026-08-17 triage after collecting five independent reproductions of the same drift across six agent shells. Its evidence is the strongest corroboration that the disagreement is real and recurring even though the generator is single-sourced.

[2026-08-17T17:56:28Z · sase-ns.6.6.6.land] Closed by epic sase-ns.6.6.6 phase sase-ns.6.6.6.5, commit 7f3710e3f, which landed the in-repo half of option (a) -- the part that protects an agent who types the wrong thing.

sase memory init / sase init memory (both --check and apply) now detect when the running Python interpreter differs from the invoked project's own <project_root>/.venv/bin/python while that project also carries its own .venv/bin/sase. When it fires, the check surfaces a Warnings: line naming the foreign interpreter and the exact pinned command to re-run, without failing the check.

LAND-AGENT RE-VERIFICATION on master 5e58fb1c8 (read the source, not just the note): src/sase/main/init_memory/staleness.py::workspace_pinned_sase_mismatch_warning returns None unless both .venv/bin/sase and .venv/bin/python exist and sys.executable resolves to something other than the pinned python -- so it cannot false-positive on a non-workspace checkout or on the golden path. It is genuinely wired, not dead code: init_memory_handler.py:51 imports it and _memory_plan_warnings (line 337) calls it behind an is_project_dir guard, returning it through InitPlan.warnings, which the existing init-onboarding and sase-validate warning plumbing already renders and propagates. Covered by tests/main/test_init_memory_staleness.py (5 tests pinning the message and both the trigger and no-trigger conditions).

The warning is dynamic rather than build-stamped, which is what makes it self-healing: once any future refresh of the global uv-tool build picks up this commit, it starts reporting whenever a workspace has its own pinned build it is not using. No reinstall or instruction rewording is required for the mechanism itself to work.

DEFERRED, and reported to the user rather than actioned, because both fall outside this phase's authority (recorded as a TASK NEEDS APPROVAL note on the phase bead): (1) keeping /home/bryan/.local/bin/sase's uv tool install synced with master, e.g. a chezmoi apply hook or a periodic 'uv tool install --reinstall -e ~/projects/github/sase-org/sase sase' -- that changes the user's machine and the chezmoi repo; (2) option (b), wording agent instructions (CLAUDE.md / AGENTS.md / sase/memory/*.md) to always name the venv-pinned invocation instead of a bare 'sase ...' -- that requires explicit user permission per CLAUDE.md, which a plan file does not confer. Per this bead's own plan, a TASK NEEDS APPROVAL outcome here is expected and successful, not a failure.

[2026-08-25T22:02:13Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-n0

[2026-08-25T22:02:15Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-i7

## Lineage

```mermaid
flowchart TD
    n0["sase-o6: The global 'sase' on PATH is a uv tool install pinned to a separate checkout, so ad hoc 'sase init memory --check' compares a workspace against the wrong templates [closed]"]
```

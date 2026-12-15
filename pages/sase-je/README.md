# Bead: sase-je — ace/restore.py shells out to sase stitch create with an unsupported positional NAME argument

[Bead Pages](../README.md) / sase-je

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.xq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.xq.md) · **Size:** small
**Created:** 2026-08-10 19:46:01 EDT · **Closed:** 2026-08-14 10:47:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jh][1] | proposes fixing ace/restore.py's `sase stitch create` invocation; both touch the `sase stitch` subcommand surface, so the two fixes could collide in src/sase/main/parser_stitch.py and docs/vcs.md. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jh/README.md

<!-- sase:links:end -->

## Description

src/sase/ace/restore.py:220 calls run_workspace_command with ["sase", "stitch", "create", base_name] (was ["sase", "commit", base_name] before the stitch_create_migration plan renamed the CLI), but neither the sase commit legacy alias nor sase stitch create define a positional argument in src/sase/main/parser_commit.py's add_commit_create_options. That call therefore fails with argparse 'unrecognized arguments: <base_name>' and restore_patch reports the failure, breaking sase restore end-to-end. The same invalid form is documented (and now preserved verbatim, per the migration plan's explicit non-goal against opportunistic fixes) in docs/vcs.md as 'SASE_VCS_PROVIDER=git sase stitch create my_feature'. The likely intended fix is to pass the name via -n/--name (add_commit_create_options already defines -n/--name: 'Branch/Patch name (required for create_pull_request)') at both call sites, or to add a positional NAME argument to the parser if that is the intended UX. This is a pre-existing bug (predates the CLI rename), discovered and deliberately left unfixed while implementing sase/repos/plans/202608/stitch_create_migration.md's explicit follow-up-bead instruction.

## Notes

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

## Lineage

```mermaid
flowchart TD
    n0["sase-je: ace/restore.py shells out to sase stitch create with an unsupported positional NAME argument [closed]"]
```

# Bead: sase-jv — sase repo open mis-resolves primary\_dir/workspace for auto\_clone linked repos (sase-core)

[Bead Pages](../README.md) / sase-jv

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.yd](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.yd.md) · **Size:** small
**Created:** 2026-08-12 08:15:49 EDT · **Closed:** 2026-08-14 10:47:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-in][1] | closed bead that fixed the same primary_dir/workspace-dir ambient-env-var confusion for sase-core, but scoped to the Justfile's sase_core_dir recipe variable. Confirms SASE_LINKED_REPO_SASE_CORE_PRIMARY_DIR=/home/bryan/projects/github/sa... |
| related | [bead:sase-jw][2] | sase repo open's primary_dir resolution bug for the sase-core linked repo blocked this task's documented self-service remediation path ('sase repo open sase-core' then update); a worker on this task likely needs to update the checkout di... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-in/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jw/README.md

<!-- sase:links:end -->

## Description

Reproduction (from workspace sase_11, host project gh_sase-org__sase, cwd = the
workspace root):

  $ sase repo open sase-core -r "..."
  Current directory belongs to a different project's workspace; pass -w/--workspace.

cwd IS that project's workspace 11, so this message is wrong on its face.

  $ sase repo open sase-core -r "..." -w 11
  Primary workspace directory does not exist: /home/bryan/projects/git/sase-core

  $ sase repo open sase-core -r "..." -p gh_sase-org__sase -w 11
  Primary workspace directory does not exist: /home/bryan/projects/git/sase-core

But the agent process's own SASE_LINKED_REPOS_JSON env var reports, for the same
linked repo entry (name: sase-core, auto_clone: true):
  primary_dir: /home/bryan/projects/github/sase-org/sase-core
  workspace_dir: /home/bryan/.local/state/sase/workspaces/sase-org/sase/sase_11/sase/repos/linked/sase-core

i.e. github (with the sase-org segment), not git. The CLI's own computed
primary_dir ("/home/bryan/projects/git/sase-core") disagrees with the env-exported
value, and is also missing the org path segment. This matches the resolution
described in the closed bead sase-in, which confirms
SASE_LINKED_REPO_SASE_CORE_PRIMARY_DIR=/home/bryan/projects/github/sase-org/sase-core
is the authoritative primary dir - sase-in's fix was scoped to the Justfile's
sase_core_dir recipe var, not to `sase repo open`'s own resolution, so this
appears to be an unfixed sibling bug in a different code path.

Impact: the auditable `sase repo open` entry point cannot be used for this linked
repo from this workspace at all - every invocation errors before doing anything.
It does not block actual repo access: the workspace_dir
(.../sase_11/sase/repos/linked/sase-core) is already a valid, up-to-date,
auto-cloned checkout on disk (confirmed via `git status` / `git log` inside it),
so an agent can just use that path directly, but that skips the `sase repo log`
audit trail the skill relies on.

Discovered while implementing sase/repos/plans/202608/sase_core_ci_parity_gate.md
in workspace sase_11 on 2026-08-12.

## Notes

[2026-08-12T12:16:10Z · yd] RELATED: sase-in — closed bead that fixed the same primary_dir/workspace-dir ambient-env-var confusion for sase-core, but scoped to the Justfile's sase_core_dir recipe variable. Confirms SASE_LINKED_REPO_SASE_CORE_PRIMARY_DIR=/home/bryan/projects/github/sase-org/sase-core is authoritative; this bead is about sase repo open's own (different) resolution path still getting it wrong.

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

[2026-08-25T21:59:21Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-in

## +1 Evidence

> **+1** by `yc` · 2026-08-12 08:30:38 EDT
> **Observed since:** 2026-08-12 08:09:50 EDT
>
> Independent reproduction in workspace sase_17 (host project gh_sase-org__sase) while implementing sase/repos/plans/202608/xprompt_properties_preview.md: 'sase repo open sase-core -r "..."' failed with 'Current directory belongs to a different project'\''s workspace; pass -w/--workspace.' even though cwd is that workspace, then 'sase repo open sase-core -w 17 -r "..."' failed with the same 'Primary workspace directory does not exist: /home/bryan/projects/git/sase-core' as sase-jv reports. This blocked the documented self-service remediation for a separate, real consequence: this workspace's linked sase-core checkout at sase/repos/linked/sase-core is 8 commits behind origin/master, which I filed separately as its own task since that is a distinct root cause (checkout staleness, not this resolution bug).

## Lineage

```mermaid
flowchart TD
    n0["sase-jv: sase repo open mis-resolves primary_dir/workspace for auto_clone linked repos (sase-core) [closed]"]
```

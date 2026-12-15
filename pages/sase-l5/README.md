# Bead: sase-l5 — Make sase repo list honor the current workspace's repo config

[Bead Pages](../README.md) / sase-l5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l2.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-l2.land.md) · **Size:** medium
**Created:** 2026-08-13 15:16:44 EDT · **Closed:** 2026-08-14 10:47:55 EDT

## Description

Proposed by phase bead sase-l2.2 while verifying the sase-research-artifacts rename before its SASE wiring commit landed. Reproduction: from a numbered workspace with an uncommitted edit to sase/sase.yml repos.linked, running sase repo list --json still renders the linked rows from the registered primary checkout, so it showed the old sase-research row rather than the workspace-local sase-research-artifacts row. Root cause confirmed on current master: src/sase/main/repo_handler_list.py resolves a ProjectContext for cwd, but then calls collect_repo_inventory(project=ctx.project_name); src/sase/repo_inventory.py rebuilds that project's entries from ProjectSpec WORKSPACE_DIR and read_project_local_config(primary), discarding the current checkout path. Impact: the command's documented current-project/current-workspace default cannot validate repo-config changes before they land. Scope the fix to make current-checkout invocation read the current workspace's config while preserving explicit --project/--all behavior, clone-matrix semantics, and repo open/path consistency; add CLI/inventory regression coverage.

## Notes

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

## Lineage

```mermaid
flowchart TD
    n0["sase-l5: Make sase repo list honor the current workspace's repo config [closed]"]
```

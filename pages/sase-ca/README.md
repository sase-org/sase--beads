# Bead: sase-ca — Reconcile sase/memory/generated\_skills.md Uniform Agent Runtimes mismatch

[Bead Pages](../README.md) / sase-ca

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bryanbugyi34@gmail.com`
**Created:** 2026-07-31 10:15:01 EDT · **Closed:** 2026-09-06 15:19:59 EDT

## Previously Closed

> ↺ Closed 2026-08-14T14:47:55Z · canceled
>
> Deprioritized in the 2026-08-14 task-backlog triage: single-surface CLI/doc papercuts with narrow blast radius, closed in favor of cross-agent correctness and gate-blocking work.
>
> Reopened 2026-08-24T01:55:09Z by a +1 from @0c3

> ↺ Closed 2026-07-31T14:19:45Z · canceled
>
> We should remove all references to /sase_hg_commit.
>
> Reopened 2026-08-12T22:13:43Z by a +1 from @research.0c.cdx

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-se][1] | both update generated_skills.md; sase-ca is the Uniform Agent Runtimes / hg-skill table, this bead is the removed sase commit CLI contract |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-se/README.md

<!-- sase:links:end -->

## Description

From land_conventional_commit_gate follow-up: generated_skills.md still describes runtime-specific availability for `sase_hg_commit`, contradicting Tier-1 Uniform Agent Runtimes semantics. Editing the memory note itself requires explicit user approval. Task is to update `sase/memory/generated_skills.md` to remove runtime-specific language and align docs with uniform runtime availability.

## Notes

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

## +1 Evidence

> **+1** by `research.0c.cdx` · 2026-08-12 18:13:43 EDT
> **Observed since:** 2026-08-12 18:13:43 EDT
>
> Verified after the 2026-07-31 close on SASE bb60a0bd1: sase memory read generated_skills.md still contains the 'Commit Skills per Runtime' table claiming /sase_hg_commit is Gemini-only and unavailable to Claude/Codex, directly contradicting the Tier-1 Uniform Agent Runtimes rule. The same table is also no longer an inventory of current provider runtimes (pyproject.toml registers agy, claude, codex, muse, opencode, and qwen). Discovered while evaluating generated-skill deployment for a Grok provider; the desired remediation remains removal of runtime-specific /sase_hg_commit guidance, as the closed task's reason says.

> **+1** by `0c3` · 2026-08-23 21:55:09 EDT
> **Observed since:** 2026-08-23 21:55:09 EDT
>
> Verified after the 2026-08-14 close while implementing approved plan 202608/green_master_ci_for_v0_17_0.md: audited \ still prints the Commit Skills per Runtime table with a /sase_hg_commit row and follow-up prose claiming Gemini-only availability. The source file src/sase/xprompts/skills/sase_hg_commit.md has been removed, so the proposed memory cleanup should drop that row and the two stale follow-up paragraphs; editing memory still requires explicit owner permission plus sase memory init.

## Lineage

```mermaid
flowchart TD
    n0["sase-ca: Reconcile sase/memory/generated_skills.md Uniform Agent Runtimes mismatch [closed]"]
```

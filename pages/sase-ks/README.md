# Bead: sase-ks — Thread authoritative load-balanced alias selections into follow-up metadata

[Bead Pages](../README.md) / sase-ks

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.z7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.z7.md) · **Size:** large
**Created:** 2026-08-13 08:41:19 EDT · **Closed:** 2026-08-14 10:47:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-q3][1] | six deterministic test failures (test_workflow_executor.py TestShouldHitl, test_pooled_alias_single_consumption.py) in the same pooled/size-alias resolution subsystem this task covered, discovered 2026-08-18 during sase-pq's landing. Sym... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-q3/README.md

<!-- sase:links:end -->

## Description

Accepted-plan follow-up metadata can diverge from the model that actually runs when a load-balanced alias cursor moves between preview and launch. Evidence: src/sase/axe/run_agent_exec_plan_accept_models.py::resolve_model_meta resolves a follow-up %model alias with consume=False, _write_followup_model_meta in src/sase/axe/run_agent_exec_plan_accept.py writes that preview result to agent_meta.json, and the authoritative invoke_agent path later resolves the same alias with consume=True from the follow-up prompt. If another launch advances the shared cursor in between, metadata can record a different provider/model/effort than the provider invocation uses. Related display-only surface: src/sase/xprompt/workflow_executor_steps_prompt.py explicitly resolves aliases for TUI display with consume=False. Scope: thread the authoritative consuming selection into follow-up metadata or otherwise make the metadata write happen from the same selection, preserving the one-advance-per-launch invariant and adding a concurrency regression.

## Notes

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

[2026-08-18T19:32:47Z · sase-pq.land--4] RELATED: sase-q3 — six deterministic test failures (test_workflow_executor.py TestShouldHitl, test_pooled_alias_single_consumption.py) in the same pooled/size-alias resolution subsystem this task covered, discovered 2026-08-18 during sase-pq's landing. Symptom differs (deterministic single-threaded wrong-model resolution / missing model_alias_trail key, not the preview-vs-actual race this task described), so filed as a new task rather than a +1, but flagging in case the same underlying regression explains both.

[2026-08-25T21:59:47Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-q3

## Lineage

```mermaid
flowchart TD
    n0["sase-ks: Thread authoritative load-balanced alias selections into follow-up metadata [closed]"]
```

# Bead: sase-lq — Grok Build double-loads CLAUDE.md and AGENTS.md as duplicate project instructions

[Bead Pages](../README.md) / sase-lq

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-l3.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-l3.land/README.md) · **Size:** medium
**Created:** 2026-08-14 07:48:24 EDT · **Closed:** 2026-08-14 10:47:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-l0][1] | 'sase memory init --no-commit still commits generated chezmoi home instruction files' touches the same generated instruction-file deployment path (AGENTS.md/CLAUDE.md/GEMINI.md/OPENCODE.md/QWEN.md); a fix here that changes what CLAUDE.md... |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-l0/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-l3.6 (epic sase-l3, Grok Build LLM provider) and confirmed again by sase-l3.land during epic landing.

ROOT CAUSE: Grok Build reads AGENTS.md natively, so SASE intentionally generates no GROK.md shim (tests/main/test_init_memory_agent_docs.py::test_provider_instruction_shims_do_not_include_grok pins this). But Grok Build 1.0.3 ALSO recognizes SASE's generated CLAUDE.md as project instructions and loads both files, feeding the model the same instruction content twice. Phase sase-l3.6 verified this with a live 'grok inspect' run under a temporary HOME: both AGENTS.md and CLAUDE.md are reported as project instructions. Setting '[compat.claude] agents = false' in Grok's config does NOT suppress the generic CLAUDE.md load.

IMPACT: Every SASE agent run on the grok provider pays double the instruction-token cost for AGENTS.md/CLAUDE.md content and risks the model treating duplicated directives as emphasis. The duplication is currently accepted and documented rather than fixed -- see the 'Instruction double-load' section of docs/agent_providers.md.

SCOPE: Find a narrower mitigation than suppressing CLAUDE.md generation under a Grok provider. Simply not generating CLAUDE.md would break any human running 'claude' in the same tree, which is why sase-l3 declined it. Options worth evaluating: a Grok-side config knob that disables generic-CLAUDE.md discovery (recheck against Grok Build releases newer than 1.0.3), making the Claude shim a symlink/pointer to AGENTS.md so a double load costs nothing, or emitting a short CLAUDE.md that defers to AGENTS.md. Update the docs/agent_providers.md 'Instruction double-load' section with whatever posture is chosen.

REPRODUCE: deploy SASE instruction files into a scratch tree, point HOME at a temp dir with an authenticated Grok Build 1.0.3, and run 'grok inspect'; both AGENTS.md and CLAUDE.md appear as project instructions.

## Notes

[2026-08-14T11:48:48Z · sase-l3.land] RELATED: sase-l0 — 'sase memory init --no-commit still commits generated chezmoi home instruction files' touches the same generated instruction-file deployment path (AGENTS.md/CLAUDE.md/GEMINI.md/OPENCODE.md/QWEN.md); a fix here that changes what CLAUDE.md contains or whether it is generated could collide with that bead's work.

[2026-08-14T14:47:55Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d, workspace sase_13). Verified still live in-tree, and closed on priority rather than on staleness: sase-je (src/sase/ace/restore.py:220 still passes base_name positionally while 'sase stitch create --help' shows only [-n NAME], so sase restore still fails end to end -- cheap, well-scoped fix if you want it back) and sase-ca (sase memory read generated_skills.md still carries the 'Commit Skills per Runtime' table asserting /sase_hg_commit is Gemini-only, contradicting Tier-1 Uniform Agent Runtimes; editing a memory note needs explicit owner approval anyway, so this cannot be worked unattended). Closed as low-reach: sase-jv, sase-l5 (repo resolution from a numbered workspace), sase-kb (one commit's rebase conflict in the plans repo, worktree clean afterwards), sase-l0 (memory init --no-commit blast radius), sase-lq (Grok Build double-loads AGENTS.md + CLAUDE.md -- duplicate instructions, not wrong ones), sase-lp (a ~2h one-shot migration that has already been run). sase-ks is additionally superseded in substance: commit 9df15dbe2 made LaunchSelection the single consuming boundary for pooled aliases and reconciles root agent_meta.json, prompt_step_*.json, and chat metadata against the model actually invoked. Re-file any of these with a +1 if it bites during real work.

[2026-08-25T22:00:18Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-l0

## Lineage

```mermaid
flowchart TD
    n0["sase-lq: Grok Build double-loads CLAUDE.md and AGENTS.md as duplicate project instructions [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3n.cld][1] | Check whether the closed Grok double-load bug is a semantic duplicate of the new zero-load finding | 1 |
| read-by | [agent:research.3p.cld][2] | Check how the prior Grok double-load bug was resolved; relevant to instruction-delivery epic split research | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3n.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3p.cld/README.md

<!-- sase:referenced-by:end -->

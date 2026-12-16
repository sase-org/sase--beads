# Bead: sase-1zg — Deployed provider skills lag landed sources: sase\_gate lacks the branches.failed semantics

[Bead Pages](../README.md) / sase-1zg

**Status:** ○ open · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) · **Size:** small
**Created:** 2026-12-16 10:20:59 EST

## Description

\## Memory update

- **Path:** `skills/sase_gate (generated from src/sase/macros/skills/sase_gate.md; plus ~24 other generated skills)`

Redeploy the generated provider skills from landed sase master (at or past b55fc94ea8), following generated_skills.md: review with `sase skill init --diff`, then run `sase skill init --force` from a clean, merged tree (and `chezmoi apply` if it was skipped).

Why: phase sase-1yx.2.1.3 (epic sase-1yx.2.1, PROPOSED FOLLOW-UP note #3) changed `src/sase/macros/skills/sase_gate.md` to document `branches.failed`, and per its plan did not deploy it. The `failed` key fires when an accepted option's command fails. With it declared, the gate settles FAILED and launches that follow-up once. Without it, the gate waits for resume, restart, or cancel. The deployed `~/.claude/skills/sase_gate/SKILL.md` still lacks that paragraph.

On 2026-12-16 the sase-1yx.2.1 land agent ran `sase skill init --diff` on a clean origin/master (c7df77c420). About 24 generated skills differ in up to 7 provider copies each: sase_gate, sase_final, sase_plan, sase_new_task, sase_run, sase_sudo, sase_handoff, sase_questions, sase_notify, sase_chats, sase_patches, sase_project, sase_var, sase_git_commit, sase_gmail, sase_memory_write, sase_agents_status, bob_query, bob_ref, crontab, video, mermaid_diagrams, sase_spotify, and sase_escalate. One example is the a3d994cc75 `dirname "$0"` gate-command guidance. Deploy them together. The lander did not deploy, because writing the shared chezmoi source was outside the epic's fence.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zg: Deployed provider skills lag landed sources: sase_gate lacks the branches.failed semantics [open]"]
```

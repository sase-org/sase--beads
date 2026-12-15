# Bead: sase-1ms — Orphaned sase\_artifact skill (Jul 3 deployment) documents -n labels and move-by-default, contradicting sase artifact create

[Bead Pages](../README.md) / sase-1ms

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1m3.7.1.land` · **Size:** small
**Created:** 2026-10-18 18:47:38 EDT · **Closed:** 2026-11-17 11:04:13 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1c7][1] | Prior artifact memory drift fix; sase_artifacts.md is the supported replacement |
| related | [bead:sase-cr][2] | Closed retired-skill pruning work; sase_artifact was never added to its retired list |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1c7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-cr/README.md

<!-- sase:links:end -->

## Description

\## Memory update

- **Path:** `sase_artifacts.md (stale deployed skill ~/.claude|.codex|.gemini/skills/sase_artifact/SKILL.md)`

Proposed by sase-1m3.7.1.5 note #5 (PROPOSED FOLLOW-UP) and filed by the sase-1m3.7.1 land agent.

An orphaned, stale `sase_artifact` skill is still deployed and offered to agents. Copies sit at `~/.claude/skills/sase_artifact/SKILL.md`, `~/.codex/skills/sase_artifact/SKILL.md` and `~/.gemini/skills/sase_artifact/SKILL.md`. All three are plain files dated 2026-07-03, and Claude sessions still list the skill ("Create explicit SASE artifacts from files produced during an agent run.").

What is wrong with it:
- It tells agents to run `sase artifact create -p <path> -n "<label>"` and says `-n, --label` sets the display name. The current CLI uses `-l/--label`.
- It says create *moves* the file into artifact storage. The current CLI copies by default; `-m/--move` is opt-in.
- The audited `sase_artifacts.md` memory note documents the current behavior.

Root cause: no source template for it exists in `src/sase/macros/skills/`. Commit a1da80ddb2 moved artifact guidance into the generated `sase_artifacts.md` memory and retired the `sase_artifact_file` skill. The older `sase_artifact` name was never added to the retired-target pruning list (see closed sase-cr). As a result, `sase skill list` does not show it at all, and `sase skill init --force` never removes it.

Proposed change: add `sase_artifact` to the retired generated-skill names so `sase skill init --force` prunes all provider targets. If pruning cannot reach these unmanaged files, remove them with the owner's approval. Do not resurrect the skill: `sase_artifacts.md` plus the `sase artifact` CLI is the supported path.

## Notes

[2026-11-17T16:04:13Z · 1dg] Backlog triage: the orphaned sase_artifact skill copies are gone from ~/.claude/skills, ~/.codex/skills, and ~/.gemini/skills, and no sase_artifact skill is offered to agents.

## +1 Evidence

> **+1** by `ce` · 2026-11-04 17:41:56 EST
> **Observed since:** 2026-11-04 15:35:16 EST
>
> Independent recurrence on 2026-11-04: the offered /home/bryan/.codex/skills/sase_artifact/SKILL.md still prescribes -n for labels. Following it for verification evidence returned unrecognized arguments; replacing -n with the current -l succeeded. The skill also still describes move-by-default. No skill source was edited.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ms: Orphaned sase_artifact skill (Jul 3 deployment) documents -n labels and move-by-default, contradicting sase artifact create [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:ce][1] | Confirm existing follow-up scopes before attaching independent verification evidence | 1 |
| read-by | [agent:research.4a.gem][2] | check artifact skill bead | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ce.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md

<!-- sase:referenced-by:end -->

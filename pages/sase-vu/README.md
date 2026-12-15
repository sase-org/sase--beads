# Bead: sase-vu — sase memory init writes the chezmoi home root to the live ~/.local/share/chezmoi, bypassing the workspace-private /sase\_repo clone

[Bead Pages](../README.md) / sase-vu

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-vk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-vk.land/README.md) · **Size:** large
**Created:** 2026-08-30 07:28:20 EDT · **Closed:** 2026-10-26 13:47:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-o6][1] | Both are about sase memory init reaching for a host-global path instead of the checkout the agent is actually working in: sase-o6 the installed CLI, sase-vu the chezmoi home-root write target. |
| related | [bead:sase-vz][2] | Both are home-root memory defects: sase-vu writes regenerated home memory to the wrong chezmoi checkout; sase-vz is a home root split across ~/sase/memory and legacy ~/memory. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o6/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vz/README.md

<!-- sase:links:end -->

## Description

`sase memory init` resolves its home-root target from `use_chezmoi: true` plus `repos.linked.chezmoi.path`, so it writes to and auto-commits in the live host checkout at ~/.local/share/chezmoi. It never consults the workspace-private clone that `sase repo open chezmoi` prepares for an ephemeral `sase_<N>` workspace.

That breaks the isolation contract every other repo write in SASE honors. An agent that correctly opens chezmoi through `/sase_repo` gets one path for reads and a different, live, shared path for `sase memory init` writes — so half its changes land in the isolated clone and half in the user's real dotfiles checkout, and the two silently diverge.

---

\## Bug

- **Location:** `src/sase/main/init_memory/ home-root target resolution (use_chezmoi: true + repos.linked.chezmoi.path)`

From an ephemeral sase_<N> workspace, run `sase repo open chezmoi -r "..."` and note the printed workspace-private clone path under sase/repos/linked/chezmoi. Then run `sase memory init`. The regenerated home/AGENTS.md, home/CLAUDE.md, home/GEMINI.md, home/QWEN.md, home/OPENCODE.md and home/sase/memory/ land in the live ~/.local/share/chezmoi checkout and are auto-committed there ("chore: initialize sase memory"), not in the printed clone. Observed 2026-08-30 by phase agent sase-vk.3, which produced chezmoi commit f429de9b in the live host checkout this way.

Any agent regenerating home memory from an ephemeral workspace commits directly to the user personal dotfiles repo without a /sase_final repository obligation, and its /sase_repo clone stays stale. Concretely, sase-vk.3 also hand-edited chezmoi/sase/memory/README.md in the live checkout to keep it consistent with where init had written, then had to leave that edit uncommitted because a phase worker must not commit to the user dotfiles unprompted; the sase-vk land agent then had to redo the same edit in the /sase_repo clone. Recorded as PROPOSED FOLLOW-UP note 4 on sase-vk.3.

## Notes

[2026-10-26T17:47:35Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 28ced2a125 (2026-10-16, "skip in-agent home deploys") makes agents and monitors skip writing, committing, or applying home memory unless a gate or SASE_HOME_MEMORY_DEPLOY_BYPASS allows it, so an agent workspace no longer writes into the live ~/.local/share/chezmoi; check mode now reports home drift as a deferred warning.

## +1 Evidence

> **+1** by `sase-w2.4` · 2026-09-03 17:19:21 EDT
> **Observed since:** 2026-09-03 16:05:50 EDT
>
> Independent reproduction on sase_11 workspace (2026-09-03): 'just check' -> 'SASE validation' gate fails because 'sase init memory --check' reports 5 stale provider shims (AGENTS.md/CLAUDE.md/GEMINI.md/QWEN.md/OPENCODE.md under ~/.local/share/chezmoi/home) needing a +1/-1 overwrite each, consistent with writes landing in the live host chezmoi checkout instead of the workspace-isolated /sase_repo clone. Discovered while implementing plan 202609/v2_adoption_unwedges_v1.md; unrelated to that plan's own changes (no sase/memory/* files touched).

## Lineage

```mermaid
flowchart TD
    n0["sase-vu: sase memory init writes the chezmoi home root to the live ~/.local/share/chezmoi, bypassing the workspace-private /sase_repo clone [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1lh.7.2--2][1] | Need whether sase-vu covers live chezmoi writes from memory init | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1lh.7.2.md

<!-- sase:referenced-by:end -->

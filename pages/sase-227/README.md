# Bead: sase-227 — Trial a read-only snapshot or sparse-checkout mode for research sidecar worktrees

[Bead Pages](../README.md) / sase-227

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-21s.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-21s.land/README.md) · **Size:** large
**Created:** 2026-12-21 15:03:07 EST

## Description

\## Feature proposal

Proposed by sase-21s.8 note #2 (matched Apollo fan-out phase of epic sase-21s, 2026-12-21).
Plan plan:202612/git_mirror_cache.md deferred this until `measure` showed worktree duplication
dominating the residual bytes. It did.

Trial ways to stop duplicating research working trees across numbered workspaces:
- a read-only snapshot mode for research sidecars that agents only read, or
- a research sparse-checkout trial (or both).

Measure the trial against the sase-21s mirror-cache baseline.

Evidence: tailnet `apollo/git-clone-sharing-2026-12-21.md`, the matched Apollo run at sase
def619b3eb and sase-core-rs 8281196d. The cache-on peak was 101,273,600 bytes: 79,486,976
worktree versus 21,786,624 clone .git plus mirror. The cache-off peak was 116,137,984.
Git-object sharing already passed, so the remaining savings are working-tree bytes. The research
report research:202612/cached_repo_open/cached_repo_open__final.md estimates the working tree at
about 56% of a research checkout. Per decisions:corpus-before-mechanism, the first step
should measure real research sidecar sizes on Apollo across a normal workload. The fan-out used
small fixture repos. Only then pick a mechanism. Writable research checkouts and the
research/primary cutover rules must keep working.


Epic sase-21s shares Git objects only; its plan leaves worktree bytes untouched by design and defers any snapshot or sparse-checkout mechanism to a separate change gated on corpus evidence (decisions:corpus-before-mechanism).

## Lineage

```mermaid
flowchart TD
    n0["sase-227: Trial a read-only snapshot or sparse-checkout mode for research sidecar worktrees [open]"]
```

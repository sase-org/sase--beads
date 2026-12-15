# Bead: sase-cr — Prune retired generated skill targets

[Bead Pages](../README.md) / sase-cr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-cp.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-cp.land.md)
**Created:** 2026-07-31 16:12:22 EDT · **Closed:** 2026-07-31 16:25:51 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ms][1] | Closed retired-skill pruning work; sase_artifact was never added to its retired list |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ms/README.md

<!-- sase:links:end -->

## Description

Proposed by sase-cp.3 during the sase-cp landing audit: add a pruning path for retired generated skill targets and guard against stale editable skill sources that can make removed skills reappear in diagnostics. Observed behavior during landing: the actual home/chezmoi target files for /sase_beads are gone, but a globally configured stale editable checkout can still make the skill list display the retired source with missing targets, which is confusing and risks future resurrection.

## Lineage

```mermaid
flowchart TD
    n0["sase-cr: Prune retired generated skill targets [closed]"]
```

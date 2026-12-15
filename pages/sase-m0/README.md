# Bead: sase-m0 — Concurrent research agents can choose the same shared report output path

[Bead Pages](../README.md) / sase-m0

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-ly](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-ly.md) · **Size:** medium
**Created:** 2026-08-14 10:55:33 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ly][1] | same research.0i incident exposed this independent output-path race; repo-open cleanup destroyed one file, but even after non-destructive opens the shared research month directory still allows parallel agents to choose the same report fi... |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ly/README.md

<!-- sase:links:end -->

## Description

Discovered while completing sase-ly. The repo-open cleanup bug is separate, but the original incident also exposed a research workflow race: research.0i launched two agents with the same prompt, both were told to write under the shared research repo month directory, and both chose the same report filename (supergrok_subscription_tiers.md). One agent's file was lost through the repo-open cleanup tracked by sase-ly, but after repo open is non-destructive the remaining defect is still real: two concurrent research agents can write, overwrite, or contend for one shared report path with no per-agent uniqueness guarantee. Scope: update the research prompt/template/workflow so parallel research agents use per-agent filenames/directories or another deterministic uniqueness/conflict policy, and add the narrowest regression or workflow check available for concurrent dispatch.

## Notes

[2026-08-14T14:55:58Z · sase-ly] RELATED: sase-ly — same research.0i incident exposed this independent output-path race; repo-open cleanup destroyed one file, but even after non-destructive opens the shared research month directory still allows parallel agents to choose the same report filename.

[2026-08-25T22:00:27Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ly

## Lineage

```mermaid
flowchart TD
    n0["sase-m0: Concurrent research agents can choose the same shared report output path [closed]"]
```

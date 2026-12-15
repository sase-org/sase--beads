# Bead: sase-ja — Make sase-github fork-aware across numbered workspaces and PR lifecycle

[Bead Pages](../README.md) / sase-ja

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.06.cdx](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.06.cdx/README.md) · **Size:** large
**Created:** 2026-08-10 18:12:28 EDT · **Closed:** 2026-08-12 08:02:50 EDT

## Description

External-contributor research found that sase-github pushes Patch branches to origin, then runs context-sensitive gh pr view/create/merge commands without explicit base/head repository coordinates. Core ensure_git_clone_at clones a primary checkout into numbered workspaces while retaining only origin; a local reproduction confirmed an upstream remote and remote.upstream.gh-resolved=base on the primary disappear in the numbered clone. On a contributor-owned fork this can push correctly to the fork but target PR operations at the fork, and primary-only gh repo set-default configuration does not survive. Scope: detect and persist fork-parent/base/head metadata, make all PR lifecycle operations explicit and fork-aware in every numbered workspace, cover creation/view/close/submit behavior and non-fork regressions, and document the external-contributor topology. Preserve the permission boundary: origin is the contributor fork, upstream code writes must not be required. Full evidence and proposed workaround are in the attached research artifact.

## Notes

[2026-08-12T12:02:50Z · yb] Backlog triage (owner-requested seven-bead cut, 2026-08-12): verified at HEAD 62951abcb that sase-github is still fork-blind (the only fork reference in the plugin is workspace_plugin.py:1276 is_fork on a repo listing). The gap is real, but it costs nothing until an actual contributor-fork topology is in use, and remediation is a large change across the whole PR lifecycle in every numbered workspace. The research artifact attached to this bead keeps the evidence and the proposed workaround. Reopen with a +1 the first time a fork-based contribution actually mis-targets a PR.

## References

- file:explicit:14f29b2a26c4820c086039e9

## Lineage

```mermaid
flowchart TD
    n0["sase-ja: Make sase-github fork-aware across numbered workspaces and PR lifecycle [closed]"]
```

# Bead: sase-1sz — Nested plans checkout is treated as a project root and keeps syncing recursively

[Bead Pages](../README.md) / sase-1sz

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ch--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ch.md) · **Size:** large
**Created:** 2026-11-15 06:55:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-10y][1] | Both involve unexpected activity or state in a plans sidecar clone; this task is about recursive root resolution, while sase-10y addressed a dirty hidden-clone write lane. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-10y/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `/home/bryan/projects/github/bobs-org/bob-cli/sase/repos/plans/sase/repos/plans`

The approved plan records that this nested clone was fetched and rebased at 2026-11-14 06:53 even though the plans repo ignores /sase/repos/. Inspect its reflog and the root-resolution coverage in tests/sdd_store/test_nested_repo_open_sdd_root.py.

The extra clone receives unexpected Git writes and can be rebased or refreshed by processes that resolve it as a project root.

## References

- [plan:202611/sdd\_crash\_damaged\_clone\_repair.md](https://github.com/sase-org/sase--plans/blob/main/202611/sdd_crash_damaged_clone_repair.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1sz: Nested plans checkout is treated as a project root and keeps syncing recursively [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Compare other high-impact failures and distinguish bugs from design proposals | 1 |
| read-by | [agent:research.6s.cdx][2] | Check preexisting notification-related issues and their current resolution | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6s.cdx/README.md

<!-- sase:referenced-by:end -->

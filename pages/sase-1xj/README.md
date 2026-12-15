# Bead: sase-1xj — Capture gate misses archive objects an older sase committed but never pushed

[Bead Pages](../README.md) / sase-1xj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:56:36 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1wz][1] | The capture gate from this fix does not cover objects already committed locally. |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1wz/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/agents_sync/prompt_archive/git_ops.py and protection.py (commit barriers)`

Both barriers look only at uncommitted archive objects. In an agents sidecar clone with a public remote, commit a private object under files/objects without pushing (as an older sase could), update sase, then run a sync: the existing commit is pushed without passing the gate.

A private capture that is still only local could become public on the next sync. The phase worker found no such object on athena; mac and apollo were not checked. The gate should also cover commits between the upstream branch and HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xj: Capture gate misses archive objects an older sase committed but never pushed [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.98.cld][1] | Is the capture privacy fix complete? | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.cld/README.md

<!-- sase:referenced-by:end -->

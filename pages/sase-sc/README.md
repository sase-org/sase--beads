# Bead: sase-sc — Give the conflict-repair turn the same recovery evidence brief

[Bead Pages](../README.md) / sase-sc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0bq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0bq.md) · **Size:** medium
**Created:** 2026-08-23 10:54:46 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sb][1] | Same context-free provider invoke as the declaration-recovery path this tale fixed |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sb/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

Give the conflict-repair turn (`src/sase/finalizers/commit_repair.py`) the same
host-authored evidence brief that declaration recovery now receives: original prompt
head, response tail, dirty-path provenance from the run-start baseline, and the
`tool_calls.jsonl` write list. The repair turn currently invokes the provider the same
context-free way (fresh session, empty window). Conflict markers in the files make it
more self-orienting than declaration recovery was, but it still has no original prompt,
no response, and no provenance.

This is the same structural blind spot as plan:202608/finalizer_recovery_evidence.md,
in a different recovery path. Reuse `build_recovery_evidence` rather than inventing a
second brief.

---

\## Feature proposal

Reuse build_recovery_evidence in src/sase/finalizers/commit_repair.py so the conflict-repair provider invoke is not context-free.

plan:202608/finalizer_recovery_evidence.md only covers declaration recovery; conflict repair is a separate one-shot recovery path.

## References

- [plan:202608/finalizer\_recovery\_evidence.md](https://github.com/sase-org/sase--plans/blob/main/202608/finalizer_recovery_evidence.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-sc: Give the conflict-repair turn the same recovery evidence brief [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.grk][1] | Need CI-green phase closeout plus remaining high-impact candidates and install-canary drafts to judge conflict and priority | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.grk/README.md

<!-- sase:referenced-by:end -->

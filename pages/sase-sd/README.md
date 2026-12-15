# Bead: sase-sd — Add a non-failing finalizer refusal policy so a bad refuse is not always terminal

[Bead Pages](../README.md) / sase-sd

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0bq](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0bq.md) · **Size:** large
**Created:** 2026-08-23 10:55:10 EDT · **Closed:** 2026-08-24 14:20:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sb][1] | A refuse is still always terminal even after recovery evidence lands |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sb/README.md

<!-- sase:links:end -->

## Description

\## Feature proposal

`finalizers.instances.<id>.refusal` currently accepts only `"fail"`
(`src/sase/finalizers/config.py`). `dispatch_commit_decisions` converts any refusal
into a terminal `BuiltinCommitFinalizerError`, which always strands a held workspace.

Add a softer policy (for example, accept the refusal, leave the tree dirty, and
release the workspace) so a bad or overly-cautious refuse is not always fatal.

This was deliberately out of scope for plan:202608/finalizer_recovery_evidence.md:
it is a config-schema change with wire implications, and the tale only gave the
recovery turn enough evidence to stop refusing on false "I have no context" grounds.

---

\## Feature proposal

Extend finalizers.instances.<id>.refusal beyond fail so dispatch_commit_decisions can accept a refuse, leave the tree dirty, and release the workspace.

plan:202608/finalizer_recovery_evidence.md forbids changing refusal policy; it is a config-schema change with wire implications.

## Notes

[2026-08-24T18:20:47Z · sase-sp.6] Subsumed by sase-sp epic phases core (sase-sp.1: added the Defer refusal policy alongside Fail in the Rust finalizer wire) and escape (sase-sp.4: added the sase final defer command and made refusal: defer non-fatal by policy). Closing per plan:202608/finalizer_commit_authoring.md's Relationship to existing beads section, from the sase-sp.6 acceptance phase.

## References

- [plan:202608/finalizer\_recovery\_evidence.md](https://github.com/sase-org/sase--plans/blob/main/202608/finalizer_recovery_evidence.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-sd: Add a non-failing finalizer refusal policy so a bad refuse is not always terminal [closed]"]
```

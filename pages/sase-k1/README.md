# Bead: sase-k1 — Clone SDD sidecars from a local primary checkout before the remote

[Bead Pages](../README.md) / sase-k1

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.ym](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.ym.md) · **Size:** medium
**Created:** 2026-08-12 11:25:36 EDT · **Closed:** 2026-08-12 14:00:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-17r][1] | sase-k1 (closed, canceled as accepted cost) asked to re-file if sidecar clone latency showed up on the agent launch path; this is that evidence, with a different root cause (dissociate repack of loose objects, not the clone source) |
| related | [bead:sase-js][2] | This was discovered while closing the lazy document-sidecar gap in the artifact-reference contract, but the clone-source optimization affects all SDD sidecar materialization rather than only prompt refs. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-17r/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-js/README.md

<!-- sase:links:end -->

## Description

While implementing lazy document sidecar materialization, the approved plan accepted the current cost: ensure_sdd_kind_clone -> ensure_sidecar_sdd_clone clones missing sidecar roles from the recorded remote URL even when a matching local primary checkout already has that sidecar clone. The first @research ref in a fresh workspace therefore pays a full network clone on the launch path, and the same source choice affects sase repo path <role> --ensure plus existing plans/beads workspace prep. Scope: teach sidecar materialization to prefer a verified matching local primary checkout as the clone source or fallback, preserve remote URL normalization and strict failure diagnostics, and cover plans, beads, and custom document sidecars without weakening workspace isolation.

## Notes

[2026-08-12T15:26:19Z · ym] RELATED: sase-js — This was discovered while closing the lazy document-sidecar gap in the artifact-reference contract, but the clone-source optimization affects all SDD sidecar materialization rather than only prompt refs.

[2026-08-25T21:59:25Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-js

## References

- [plan:202608/lazy\_sidecar\_ref\_materialization.md](https://github.com/sase-org/sase--plans/blob/main/202608/lazy_sidecar_ref_materialization.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-k1: Clone SDD sidecars from a local primary checkout before the remote [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.2e.final][1] | Check whether sidecar-clone-from-local-primary task already covers the dissociate repack cost | 1 |
| read-by | [agent:research.3y.grk][2] | Need related epic/task context to judge impact of recently active task beads | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.2e.final/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3y.grk/README.md

<!-- sase:referenced-by:end -->

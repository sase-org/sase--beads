# Bead: sase-17t — Drop Python stale-binding artifact-relation fallbacks once the sase-core-rs floor includes awaits

[Bead Pages](../README.md) / sase-17t

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-17o.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17o.land/README.md) · **Size:** small
**Created:** 2026-09-24 10:26:56 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1iy][1] | Same floor-gated fallback-retirement pattern for artifact-relation bindings |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1iy/README.md

<!-- sase:links:end -->

## Description

Remove the Python stale-binding relation fallbacks added by sase-17o.2 once the published sase-core-rs floor (pyproject / tools/probe_core_floor declared floor, currently 0.34.71) includes the `awaits` relation from sase-core eef7ca4: `lookup_artifact_relation_with_fallback` and `artifact_relation_label_with_fallback` in src/sase/sdd/_artifact_link_store_support.py (and their try/except call sites in src/sase/ace/tui/relations/link_index.py `_build_chip`, src/sase/sdd/artifact_link_neighborhood.py `_labeled_neighbors`, src/sase/artifact_cli/link_ops.py, src/sase/sdd/_artifact_link_store_rows.py, src/sase/sdd/artifact_link_inlet.py), plus the `awaits` entry in `_PROJECTION_RELATIONS` if the other projection entries are retired at the same time. Callers should go back to `require_rust_binding("artifact_relation_lookup")` / `artifact_relation_label` directly. Blocked on a sase-core release tag containing eef7ca4 and a floor raise. Proposed by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #2).

---

\## Feature proposal

Remove the Python stale-binding relation fallbacks added by sase-17o.2 once the published sase-core-rs floor (pyproject / tools/probe_core_floor declared floor, currently 0.34.71) includes the `awaits` relation from sase-core eef7ca4: `lookup_artifact_relation_with_fallback` and `artifact_relation_label_with_fallback` in src/sase/sdd/_artifact_link_store_support.py (and their try/except call sites in src/sase/ace/tui/relations/link_index.py `_build_chip`, src/sase/sdd/artifact_link_neighborhood.py `_labeled_neighbors`, src/sase/artifact_cli/link_ops.py, src/sase/sdd/_artifact_link_store_rows.py, src/sase/sdd/artifact_link_inlet.py), plus the `awaits` entry in `_PROJECTION_RELATIONS` if the other projection entries are retired at the same time. Callers should go back to `require_rust_binding("artifact_relation_lookup")` / `artifact_relation_label` directly. Blocked on a sase-core release tag containing eef7ca4 and a floor raise. Proposed by phase bead sase-17o.2 (PROPOSED FOLLOW-UP #2).


The fallbacks are required now: the installed sase-core-rs wheel (0.34.71 floor) predates eef7ca4, so dropping them inside sase-17o would break relation lookup for `awaits` rows on every stale binding. The removal can only happen after a sase-core release and floor raise, which is outside the epic.

## Notes

[2026-09-27T11:45:09Z · sase-1ah.8.4.land] UNBLOCKED by sase-1ah.8.4 (sase-1ah.8.4.land): sase-core v0.35.0 is published and complete on PyPI and contains eef7ca4 (git merge-base --is-ancestor eef7ca4 v0.35.0). sase commit bc7144574 raised the floor to sase-core-rs>=0.35.0,<0.36.0, so the awaits stale-binding fallbacks can now be removed.

## Lineage

```mermaid
flowchart TD
    n0["sase-17t: Drop Python stale-binding artifact-relation fallbacks once the sase-core-rs floor includes awaits [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ah.8.4.land][1] | Check whether 0.35.0 floor unblocks this task | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ah.8.4.land/README.md

<!-- sase:referenced-by:end -->

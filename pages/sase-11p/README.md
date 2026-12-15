# Bead: sase-11p — Retire slim\_agents\_manifest

[Bead Pages](../README.md) / sase-11p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `slim_agents_manifest`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11o.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-11o.1/README.md) · **Size:** small
**Created:** 2026-09-16 09:23:55 EDT · **Closed:** 2026-10-10 10:22:05 EDT

## Flag

- **Key:** `slim_agents_manifest`
- **Remove by date:** `2026-12-15`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

Owner-manifest writes (fresh publish, digest repair, and manifest repair) omit each hood's per-hood files list, and reads use the dedicated larger manifest byte and hood-count caps with lenient old-reader skip for the omitted-files shape

---

\## Feature flag `slim_agents_manifest` · sunset

- **On:** Owner-manifest writes (fresh publish, digest repair, and manifest repair) omit each hood's per-hood files list, and reads use the dedicated larger manifest byte and hood-count caps with lenient old-reader skip for the omitted-files shape
- **Off:** Owner-manifest writes emit the full per-hood files list byte-for-byte as before (the legacy fat writer), and the equality cross-check against the hood snapshot's derived file set runs unconditionally

**Remove when:** every owner manifest in every agents sidecar has been rewritten without per-hood files and every owner machine (athena, apollo, kellys_mbp) runs a sase whose reader tolerates slim manifests

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-10-10T14:22:05Z · sase-1jc.8] Retired per approved epic sase-1jc (plan 202610/retire_all_feature_flags, user-authorized clean slate; supersedes dossier wait dates). slim_agents_manifest enum member + registry definition removed; publication_planning + publication_repair (digest + manifest) writers now always omit per-hood files; schema regenerated; focused suites green (agents_sync manifest/repair 78 passed). Reads still accept old explicit lists.

## Lineage

```mermaid
flowchart TD
    n0["sase-11p: Retire slim_agents_manifest [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1jc.12][1] | Audit dossier closure for clean-slate ledger | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.12/README.md

<!-- sase:referenced-by:end -->

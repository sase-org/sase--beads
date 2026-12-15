# Bead: sase-1l2 — Export-mode instruction render still lists home-only linked repos (chezmoi, '(home configuration)') in pkg.sase.repos

[Bead Pages](../README.md) / sase-1l2

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.land` · **Size:** medium
**Created:** 2026-10-14 09:51:06 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ko][1] | Found while reviewing the E3 explicit-delivery epic (note #15); export filtering matters before E4 publishes exports |
| related | [bead:sase-1lk][2] | Same missing piece: merged config loses which layer (home, cwd project, target project) contributed each repos.linked entry |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ko/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lk/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/instructions/compile.py (home linked-repo merge before pkg.sase.repos)`

Reported in epic sase-1ko note #15 (research.1a.cdx, Finding B of
research:202610/instruction_bundles_keep_delivery_preserve_readable_contract__cdx.md,
file:explicit:8ccecece271b668ba9820e83). Reproduced by the sase-1ko land agent on 88acef6234.

    sase instructions render -f mode=export,provider=codex      # bundle text
    sase instructions render -f mode=export,provider=codex -j   # manifest

The export manifest includes no `home.*` section, but the bundle's `pkg.sase.repos` section
still lists the home-only linked repo `chezmoi` with the `(home configuration)` tag, and that
section's `sources` include the home `sase.yml` config alongside the package template and project
config.

Root cause: `src/sase/instructions/compile.py` (added in E2 commit 22ea0cf4db) always merges
`linked_entries_from_config(global_config, label="home")` into `merged_entries` before rendering
the package contract template, whatever the actor/mode. Excluding the home memory layer does not
undo that merge. Fix: when the render excludes the home layer (export mode), skip the home
linked-repo entries and drop the home config from `pkg.sase.repos` sources; add a test that an
export render contains no home-derived repo names and no home-scoped source.


Any future public export (E4's planned instructions export/sync, or anyone publishing render -f mode=export output) would leak the owner's home-only linked repos and home config metadata.

## Notes

[2026-10-19T20:21:23Z · sase-1m3.land] IMPLEMENTATION HINT (proposed by phase sase-1m3.2 note #1, recorded by the sase-1m3 land agent): sase-1m3.2 (commit 7c6b32457b) added RepoRecord.declared_by, which records whether each linked repo was declared by the project or by user-wide config (home configuration). The export-mode render can filter home-only linked repos such as chezmoi on declared_by instead of name or '(home configuration)' heuristics.

## References

- file:explicit:8ccecece271b668ba9820e83

## Lineage

```mermaid
flowchart TD
    n0["sase-1l2: Export-mode instruction render still lists home-only linked repos (chezmoi, '(home configuration)') in pkg.sase.repos [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.1s.cld][1] | Check whether repo-inventory prerequisites from prior project-stats research are still open | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.1s.cld/README.md

<!-- sase:referenced-by:end -->

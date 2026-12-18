# Bead: sase-20b — symvision 0.1.0 never refreshes cached external-repo clones under ~/.cache/symvision/external-repos

[Bead Pages](../README.md) / sase-20b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.8.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.8.1.land/README.md) · **Size:** small
**Created:** 2026-12-18 12:08:10 EST

## Description

\## Bug

- **Location:** `symvision/external.py:resolve_external_repo_roots (upstream bbugyi200/symvision 0.1.0) and Justfile:_lint-symvision`

1. Run symvision once so ~/.cache/symvision/external-repos/<slug>-<digest> is populated. 2. Land a new consumer of a sase symbol on the external repo's origin/main (e.g. sase-bob@05c5048 consuming ResearchReportRecord/ResearchClanStatus/lookup_research_report/lookup_research_clan) and add a '# symvision: <url>' pragma in sase. 3. Run 'just _lint-symvision' without SYMVISION_EXTERNAL_REPO_PATHS: symvision reuses the stale cache clone without fetching and fails with 'external repository <url> does not reference symbol <name>' (ToolRun def02449ec0675c91a9d82e249b237db).

Breaks lint (symvision) and sase tool run check on every long-lived host (Athena, Apollo, Mac) whenever a linked consumer repo adds references to newly pragma-annotated sase symbols; previously also occurred for sase-telegram on 2026-09-27 (sase-1bj). Mitigated in sase Justfile:_lint-symvision via a one-shot fresh SYMVISION_EXTERNAL_REPO_CACHE retry on external-repo errors; remove the Justfile workaround once upstream symvision refreshes stale cached clones on miss and sase bumps its symvision floor.

## Lineage

```mermaid
flowchart TD
    n0["sase-20b: symvision 0.1.0 never refreshes cached external-repo clones under ~/.cache/symvision/external-repos [open]"]
```

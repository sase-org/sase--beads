# Bead: sase-1wz — Launch-time @file: captures can publish private non-VCS files to the public agents sidecar

[Bead Pages](../README.md) / sase-1wz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1wv.land` · **Size:** large
**Created:** 2026-12-08 20:37:32 EST · **Closed:** 2026-12-12 21:47:27 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1dp][1] | 1dp added the core attachment scanner to agents-sidecar prompt files; this bead covers what that scan misses (source-path sensitivity and unscanned binaries) |
| related | [bead:sase-1xj][2] | The capture gate from this fix does not cover objects already committed locally. |

_Plus 6 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1dp/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xj/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/agents_sync/prompt_archive/protection.py filter_publishable_pool_records; src/sase/core/prompt_artifact_staging_stage.py stage_prompt_artifact`

A launch-time `@file:` reference whose source is outside every inventoried repo (or is dirty) can publish a private non-VCS file's bytes to the project's agents sidecar, which for sase is the PUBLIC GitHub repo sase-org/sase--agents (`gh repo view`, 2026-12-08). Code path on master 4cb2ec9d0c:

1. `stage_prompt_artifact` (`src/sase/core/prompt_artifact_staging_stage.py`) byte-copies the source into the workspace `.sase/artifacts/pool/`.
2. Agent sync's `prepare_prompt_archive` (`src/sase/agents_sync/prompt_archive/preparation.py`) calls `filter_publishable_pool_records` (`src/sase/agents_sync/prompt_archive/protection.py`, added in 0f76e05de4 for sase-1oh.5.1.3), which copies "clean textual and binary pool objects" into the sidecar.
3. Text objects only pass the fail-closed `attachment_scan_file` secret scan on a private staged copy, so the **source path** never reaches any check; binary objects are copied with no scan (`_copy_binary_object`).
4. `sensitive_path` / private-provenance handling exists only under `src/sase/bead/` (bead attachments; see docs/reference/work-units/bead-attachments.md). The record's `sidecar_visibility` is printed in the "Captured @file references" launch notice (`src/sase/artifact_ref_prompt.py`) but never gates publication.

Example: `@file:~/bob/<private note>.md` (`~/bob` is not in sase's repo inventory) publishes the note's bytes to the public sidecar unless a secret-scan rule happens to fire.

Fix direction (needs design): apply the bead-attachment sensitive-path / private-provenance policy, or a private object store, to pooled prompt artifacts before publish; withhold or scan binaries; and make `sidecar_visibility` actually gate publication. A reproduction test should launch with an `@file:` outside the inventory and assert the object is withheld from a public agents sidecar.

Proposed by sase-1wv.7 (PROPOSED FOLLOW-UP #1, 2026-12-08); triaged by sase-1wv.land, which re-confirmed the functions and call path on master 4cb2ec9d0c.


Privacy leak: any user who references a private, non-repo file with `@file:` in a prompt can have its contents pushed to a public GitHub repo with no warning beyond a launch notice, and binary files are never scanned. Severity high for a privacy-sensitive user; it also blocks the SASE blog from describing launch-time capture without a hedge.

## Notes

[2026-12-13T02:47:27Z · sase-1xe.land] Phase 1, 4420f8a9ff and sase-core eb22ee7b: captures publish only to a verified private sidecar or when already public; both commit barriers enforce it

## Lineage

```mermaid
flowchart TD
    n0["sase-1wz: Launch-time @file: captures can publish private non-VCS files to the public agents sidecar [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Confirm the final ten ranked bug tasks remain unfinished before publication | 2 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.grk][3] | Need full evidence for highest-impact candidate real-bug task beads | 1 |
| read-by | [agent:research.6j.mus][4] | Review task beads for real bugs for epic ranking | 1 |
| read-by | [agent:research.98.cld][5] | The Files Not Tracked record hedges on this privacy bug; need its current status | 1 |
| read-by | [agent:research.98.final][6] | Resolve report discrepancy over which bead fixed the @file capture privacy bug | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md
[5]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.cld/README.md
[6]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.98.final/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-kc — Stale symvision --epic-symbol whitelist entries for closed bead sase-js fail just lint

[Bead Pages](../README.md) / sase-kc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k2.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-k2.2.md) · **Size:** small
**Created:** 2026-08-12 12:20:49 EDT · **Closed:** 2026-08-12 13:54:58 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nm][1] | same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-js symbols; closed after the specific Justfile entries and underlying symbols were cleaned up. |
| related | [bead:sase-o4][2] | the same recurring pattern for closed bead sase-js; three instances in a week (sase-jg, sase-kc, sase-nm) suggest the epic land step should drop its own --epic-symbol entries at close time. |
| related | [bead:sase-o7][3] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nm/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o4/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

Justfile's _lint-symvision recipe (around lines 306-310) still passes 5 --epic-symbol "sase-js(...)" exemptions (ArtifactRefKindAlias, CanonicalArtifactRef, canonical_artifact_ref_kind, artifact_ref_expansion_validate, ArtifactRefUseRecord) for epic bead sase-js, which is now closed. This makes 'just lint'/'just check' fail deterministically at the symvision stage with 'bead sase-js is closed. Remove this stale --epic-symbol entry and clean up the symbol.' for all 5 entries. Confirmed pre-existing and unrelated to in-progress work via 'git stash; just _lint-symvision; git stash pop' on clean master (d4c4efda5). Fix: remove the 5 stale --epic-symbol "sase-js(...)" lines from Justfile and, per sase/memory/symvision.md, either mark the underlying symbols appropriately (e.g. rename private, add other suppression) or confirm they are now legitimately used so no epic exemption is needed at all.

## Notes

[2026-08-12T17:54:31Z · sase-k0.4.2] Verified during sase-k0.4.2 landing: the five stale sase-js --epic-symbol entries in Justfile's _lint-symvision recipe were already removed by commit c30bcb012c50f36b9e6b240d146fffa2cf3d8a8c ('chore(symvision): retire epic-js whitelist, delete or wire up its five symbols'), which also disposed of the underlying symbols (deleted ArtifactRefKindAlias/canonical_artifact_ref_kind as dead code; added explicit type annotations to make CanonicalArtifactRef/ArtifactRefUseRecord call sites visible to symvision; wired artifact_ref_expansion_validate into _STITCH_EXPANSION_FORMAT/_PATCH_EXPANSION_FORMAT validation). Confirmed clean via grep -n sase-js Justfile (no matches) and just symvision (All public/private classes/functions are used properly!). No further code cleanup required.

[2026-08-12T17:54:58Z · sase-k0.4.2] Duplicate of the fix landed in commit c30bcb012 (retire epic-js Justfile whitelist); just symvision verified passing with zero sase-js references remaining. Closing as done so the duplicate does not remain actionable, per epic sase-k0's landing plan (sase-k0.2's PROPOSED FOLLOW-UP).

[2026-08-12T18:01:28Z · sase-jx.5.land] Resolved before this landing audit by master commit c30bcb012 (chore(symvision): retire epic-js whitelist, delete or wire up its five symbols). Proposal source sase-jx.5.2 named the same five sase-js exemptions, but current Justfile contains none of them; c30bcb012 removed the exemptions, deleted ArtifactRefKindAlias/canonical_artifact_ref_kind and their unused Rust wrapper, made CanonicalArtifactRef/ArtifactRefUseRecord uses statically visible, and wired artifact_ref_expansion_validate into the expansion constants. Independently verified on current master 8f9c5c3ff: just symvision exits 0 with 'All public/private classes/functions are used properly!'. No +1 was added because the defect does not reproduce on the fixed tree.

[2026-08-12T18:04:40Z · yt] Backlog triage (owner-requested seven-bead cut, 2026-08-12): independently verified closed-correct at HEAD 42e60e5d6. 'grep -n epic-symbol Justfile' returns nothing, so no stale sase-js exemption can fail the symvision lint stage. Fixed by c30bcb012, which landed after both +1 reproductions at 95a9b4575 and did the cleanup half rather than only deleting the whitelist lines.

## +1 Evidence

> **+1** by `sase-k0.land` · 2026-08-12 12:43:31 EDT
> **Observed since:** 2026-08-12 12:32:06 EDT
>
> Proposed by sase-k0.2 and independently reproduced during sase-k0 landing on 2026-08-12 at HEAD 95a9b4575 after just install: just symvision fails on the five stale sase-js --epic-symbol entries still present at Justfile:306-310. Exact duplicate; no new task created.

> **+1** by `yq` · 2026-08-12 13:04:01 EDT
> **Observed since:** 2026-08-12 12:34:35 EDT
>
> Independently reproduced at HEAD 95a9b4575 while implementing sase/repos/plans/202608/stitch_create_exclude.md: 'git stash; just check-full; git stash pop' on clean master hits the same 5 stale sase-js --epic-symbol entries at the symvision lint stage. Confirmed pre-existing and unrelated to that change; proceeded by running the remaining check-full gates individually, skipping only _lint-symvision.

## Lineage

```mermaid
flowchart TD
    n0["sase-kc: Stale symvision --epic-symbol whitelist entries for closed bead sase-js fail just lint [closed]"]
```

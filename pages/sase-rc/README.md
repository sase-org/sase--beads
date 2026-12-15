# Bead: sase-rc — Retire artifact\_links

[Bead Pages](../README.md) / sase-rc

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `artifact_links` · **↺ Reopened:** ↺2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-r8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-r8.3/README.md) · **Size:** small
**Created:** 2026-08-20 06:31:22 EDT · **Closed:** 2026-08-21 13:02:57 EDT

## Flag

- **Key:** `artifact_links`
- **Remove by date:** `2026-11-18`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Previously Closed

> ↺ Closed 2026-08-21T14:09:50Z · done
>
> (none)
>
> Reopened 2026-08-21T14:17:57Z by `sase bead open`

> ↺ Closed 2026-08-21T13:54:40Z · done
>
> (none)
>
> Reopened 2026-08-21T14:01:23Z by `sase bead open`

## Description

Agents add typed artifact links, sase artifact read records a read edge, prompt refs write cites, and Markdown artifacts render Links and Referenced By tables from the unified graph.

---

\## Feature flag `artifact_links` · beta

- **On:** Agents add typed artifact links, sase artifact read records a read edge, prompt refs write cites, and Markdown artifacts render Links and Referenced By tables from the unified graph.
- **Off:** Link-writing commands report that artifact_links is disabled; no new sidecar link rows, bead link events, prompt-ref cites, Links tables, or companion files. Existing v1 Referenced By projections in links/ keep updating.

**Remove when:** The link graph has been the default for a full minor release, doctor is clean on the sase sidecars, and no caller depends on the v1-only Referenced By schema.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-21T13:54:40Z · 099] Retired artifact_links: registry/config/help paths no longer expose the flag, v2 artifact links are unconditional, live schema-v1 sidecar data was migrated, focused tests passed, and artifact doctor rebuilt the canonical aggregate.

[2026-08-21T14:01:47Z · sase-rm.13] Reopened because the artifact_links registry entry still exists in this checkout and in origin/master, so closing the flag bead ahead of the code-removal change breaks tools/check_feature_flags rule 7 and blocks just check. Close this bead again only in the same published change that removes the surviving definition.

[2026-08-21T14:09:50Z · 099] Retired artifact_links in this change: registry/schema/help/docs/skill surfaces no longer expose the flag, the v2 graph is unconditional, the remaining live v1 sidecar was migrated, focused artifact-link tests passed, and artifact doctor rebuilt the canonical aggregate. The remaining just check blocker is the unrelated Symvision private-import issue already recorded on active epic sase-rm.

[2026-08-21T14:18:18Z · sase-rm.13] Reopened again because a later close at 2026-08-21T14:09:50Z marked artifact_links retired while this checkout still defines FeatureFlag.artifact_links and the schema/help/runtime guard paths still reference the flag. tools/check_feature_flags rule 7 must remain green for active workspaces; close this bead only in the same published code change that removes the surviving definition.

[2026-08-21T17:02:40Z · sase-rm.land] Landing reconciliation for epic sase-rm: commit b6662f34d is now present in this checkout and removes the artifact_links registry/schema/help/runtime off-branch while making v2 links unconditional. The phase-13 reopen notes described only stale-workspace ordering; current source now matches the prior retirement evidence.

[2026-08-21T17:02:57Z · sase-rm.land] Verified commit b6662f34d and current source remove artifact_links in the same published tree; focused retirement evidence is already recorded on this bead, so the stale-workspace reopen condition is gone.

## Lineage

```mermaid
flowchart TD
    n0["sase-rc: Retire artifact_links [closed]"]
```

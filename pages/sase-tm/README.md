# Bead: sase-tm — Retire artifacts\_agents\_pane

[Bead Pages](../README.md) / sase-tm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `artifacts_agents_pane`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-tj.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-tj.4/README.md) · **Size:** medium
**Created:** 2026-08-25 10:08:59 EDT · **Closed:** 2026-08-25 14:50:06 EDT

## Flag

- **Key:** `artifacts_agents_pane`
- **Remove by date:** `2026-11-23`
- **Remove by release:** `v0.18.0`
- **Due states:** `live`, `soon`, `due`

## Description

The Artifacts tab shows a new 'Agent' pane immediately before Files, backed by the Textual-free agent catalog snapshot and the agents query profile.

---

\## Feature flag `artifacts_agents_pane` · beta

- **On:** The Artifacts tab shows a new 'Agent' pane immediately before Files, backed by the Textual-free agent catalog snapshot and the agents query profile.
- **Off:** The Artifacts tab's pane inventory is unchanged: stitches, patches, beads, configured document providers, and files, with Files on its historical digit.

**Remove when:** the Agent pane's query, detail, revive, and CLI phases have landed and soaked with real use

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-08-25T18:50:06Z · sase-tj.land] Flag removed and this bead retired by epic sase-tj's land agent. Phase sase-tj.9 (commit e5989fd28) deleted the Off branch, made the Agent pane unconditional in resolve_artifacts_subtabs(), and removed the FeatureFlag.artifacts_agents_pane member plus its FeatureFlagDefinition from src/sase/feature_flags/registry.py and the generated sase.schema.json block; verified no artifacts_agents_pane reference survives outside two plan-path comments. sase_flags.md requires the flag bead to close in that same change and it did not, leaving tools/check_feature_flags rule 8 emitting a live-bead-with-no-definition warning that hardens to an error once the landing grace lapses. Closing now to repair that.

## Lineage

```mermaid
flowchart TD
    n0["sase-tm: Retire artifacts_agents_pane [closed]"]
```

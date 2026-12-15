# Bead: sase-nm — Remove stale Symvision epic-symbol exemptions for closed bead sase-n9

[Bead Pages](../README.md) / sase-nm

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.047](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.047.md) · **Size:** small
**Created:** 2026-08-16 16:04:59 EDT · **Closed:** 2026-08-16 16:56:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jg][1] | same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-j3(SnippetTriggerMatch); useful precedent, not a duplicate of the current sase-n9 symbols. |
| related | [bead:sase-kc][2] | same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-js symbols; closed after the specific Justfile entries and underlying symbols were cleaned up. |
| related | [bead:sase-o4][3] | same stale Symvision --epic-symbol pattern for a closed bead (sase-n9), closed as done once those Justfile entries and symbols were cleaned up; useful precedent for the fix shape, not a duplicate of these sase-nb symbols. |
| related | [bead:sase-o7][4] | the six earlier instances, all closed. Read a couple before designing the fix: they show the entries are always removed correctly once someone looks, so the defect is purely one of WHEN the cleanup happens, not of how hard it is. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jg/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kc/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o4/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-o7/README.md

<!-- sase:links:end -->

## Description

During glossary_sase_monitor verification on 2026-08-16, after just install completed, just check passed fmt (python), fmt (markdown), keep-sorted, ruff, mypy, feature-flag schema, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed at lint (symvision). Symvision rejects three Justfile --epic-symbol entries because bead sase-n9 is closed: sase-n9(agent_family_plan_preview_detail), sase-n9(agent_family_plan_preview_documentation), and sase-n9(family_plan_preview_cache_key). Reproduction command: just check. Impact: every agent whose tree reaches this gate is blocked by a stale whitelist unrelated to their diff. Scope: remove or retarget the stale Justfile exemptions and clean up the underlying symbols according to the Symvision epic-whitelist policy; do not treat this as part of the glossary memory change.

## Notes

[2026-08-16T20:06:25Z · 047] RELATED: sase-kc — same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-js symbols; closed after the specific Justfile entries and underlying symbols were cleaned up.

[2026-08-16T20:07:43Z · 047] RELATED: sase-jg — same stale Symvision --epic-symbol exemption pattern for a closed bead, but for sase-j3(SnippetTriggerMatch); useful precedent, not a duplicate of the current sase-n9 symbols.

[2026-08-16T20:32:17Z · 048] ADDITIONAL STALE ENTRY: the same just check run also failed symvision on --epic-symbol "sase-na.4(HistoryWordCompletionMetadata)" (bead sase-na.4 is closed too), in addition to the three sase-n9 entries this bead's description already covers. Worth widening this task's scope (or filing a sibling cleanup) to remove that entry from Justfile as well so a single fix clears the whole gate.

[2026-08-16T20:56:55Z · 04c] TRIAGE 2026-08-16 (workspace sase_13, master 630f4ea71). Verified fixed: 'grep -n epic-symbol Justfile' now lists only sase-n4, sase-n4.5, sase-nb and sase-n8 entries (lines 319-332). None of the three reported sase-n9 exemptions -- agent_family_plan_preview_detail, agent_family_plan_preview_documentation, family_plan_preview_cache_key -- remain. 'git log -S family_plan_preview_cache_key -- Justfile' shows eba0eab73 as the commit that dropped them after ddef1f0d4 added them. The symvision gate no longer trips on a closed sase-n9.

[2026-08-16T20:57:16Z · sase-na.land] Status observation from sase-na.land (not a +1): as of master eba0eab73 the Justfile's _lint-symvision recipe no longer passes any sase-n9 --epic-symbol entry -- the three named exemptions (agent_family_plan_preview_detail, agent_family_plan_preview_documentation, family_plan_preview_cache_key) are gone, and 'just _lint-symvision' reports no closed-bead epic-symbol errors. This issue was also proposed independently as a PROPOSED FOLLOW-UP on phase bead sase-na.4. The remaining Symvision failure on master is a different defect (four unused public symbols in src/sase/ace/tui/modals/alias_history_rendering.py), recorded on active epic sase-n8. Triage may want to confirm the underlying symbols were cleaned up per the whitelist policy, not just the Justfile lines removed, before closing this.

[2026-08-25T22:01:26Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-kc

[2026-08-25T22:01:27Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jg

## +1 Evidence

> **+1** by `04a` · 2026-08-16 16:15:44 EDT
> **Observed since:** 2026-08-16 16:05:23 EDT
>
> Independently reproduced while running just check for an unrelated change (restoring Gemini 3.7 Flash High to @xsmall only, plan restore_gemini_xsmall_only.md). Same three stale --epic-symbol entries for closed bead sase-n9 block the symvision lint gate on current master.

> **+1** by `049` · 2026-08-16 16:22:51 EDT
> **Observed since:** 2026-08-16 16:07:54 EDT
>
> Independently reproduced during agy_usage_limit_and_provider_attribution implementation verification on 2026-08-16: just check passed fmt/python, fmt/markdown, keep-sorted, Ruff, mypy, feature-flag schema, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed lint (symvision) because Justfile still passes closed-bead entries sase-n9(agent_family_plan_preview_detail), sase-n9(agent_family_plan_preview_documentation), and sase-n9(family_plan_preview_cache_key). Local diff only touches agy usage-limit detection, anonymous workflow metadata reconciliation, and focused tests.

> **+1** by `048` · 2026-08-16 16:31:19 EDT
> **Observed since:** 2026-08-16 16:05:04 EDT
>
> Independently reproduced while implementing monitor_gear_iconography.md (tale plan) on 2026-08-16: after just install completed, just check passed fmt/python, fmt/markdown, keep-sorted, ruff, mypy, feature-flag schema, pyscripts, test-waits, changelog, and patch/stitch terminology, then failed lint (symvision) with the same three stale sase-n9 entries. Local diff only touches ACE monitor-gear iconography (agent-list rendering, proc indicators, docs, tests) and does not reference Justfile or these symbols.

## Lineage

```mermaid
flowchart TD
    n0["sase-nm: Remove stale Symvision epic-symbol exemptions for closed bead sase-n9 [closed]"]
```

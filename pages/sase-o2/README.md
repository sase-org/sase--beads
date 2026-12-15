# Bead: sase-o2 — SASE\_FEATURE\_FLAGS pins an agent runner to the launcher's flag resolution, so a scope:"project" flag would resolve against the wrong project

[Bead Pages](../README.md) / sase-o2

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-nb.11.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-nb.11.land.md) · **Size:** large
**Created:** 2026-08-16 22:19:13 EDT · **Closed:** 2026-08-27 09:46:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-nb][1] | the closed epic that shipped the registry, the SASE_FEATURE_FLAGS transport, and epic decision 7. Phase sase-nb.2 proposed this; the land agent verified it is dormant only because both shipped flags are scope:"global". |
| related | [bead:sase-pp][2] | 'SASE_FEATURE_FLAGS pins an agent runner to the launcher's flag resolution'. Adjacent defect in how flag state crosses process and workspace boundaries; both are about flag state being resolved against the wrong tree/scope. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-nb/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-pp/README.md

<!-- sase:links:end -->

## Description

PROPOSED BY: phase bead sase-nb.2 (2026-08-16T16:49:43Z) during epic sase-nb ('Feature flags whose removal is a bead, a deadline, and a gate'); triaged and filed by the sase-nb land agent at close.

PROBLEM: epic decision 7 exports the launching process's fully resolved snapshot into SASE_FEATURE_FLAGS. src/sase/feature_flags/env.py:76 encode_feature_flags_env() serializes every decision's final boolean, and apply_feature_flags_env() writes that string into the child environment. An agent runner launched from ACE therefore inherits the ACE process's resolution -- which was computed against the launcher's config layers, not the agent workspace's project-local config -- instead of resolving for itself.

WHY IT IS DORMANT TODAY: both registered flags are scope:"global" (src/sase/feature_flags/registry.py:34,45), and src/sase/feature_flags/resolver.py:95 rejects a local-config override of a global-scope flag outright ('scope_violation'). So there is currently no flag whose correct value can differ between the launcher and the launched workspace, and the pinning is unobservable.

WHY IT NEEDS A DECISION: the scope field exists precisely so a flag can be overridden per project (docs/configuration.md documents scope:"project" as locally overridable). The first scope:"project" flag makes the inherited snapshot wrong for any agent whose workspace config disagrees with the launcher's, and the failure is silent -- the child never re-resolves, and sase.doctor.checks_flags only flags inherited env values as a warning (src/sase/doctor/checks_flags.py:259).

SCOPE: decide and implement one of -- (a) encode only scope:"global" decisions into SASE_FEATURE_FLAGS and let the child resolve project-scoped flags itself; (b) carry the launcher's project identity alongside the snapshot so the child can tell whether the pin applies to it; or (c) declare the pin intentional and make it explicit (reject scope:"project" flags at registration, or fail loudly when a child's project differs). This must be settled before the first scope:"project" flag ships, not after.

## Notes

[2026-08-17T02:20:00Z · sase-nb.11.land] RELATED: sase-nb — the closed epic that shipped the registry, the SASE_FEATURE_FLAGS transport, and epic decision 7. Phase sase-nb.2 proposed this; the land agent verified it is dormant only because both shipped flags are scope:"global".

[2026-08-25T22:02:05Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-nb

[2026-08-27T13:46:47Z · 0eq] Stale-bead sweep 2026-08-27 (project owner asked for a review of every open task bead in sase and bob-cli). Verified at master eaf4ea891 in workspace sase_15 after just install. This bead was explicitly dormant, waiting on 'the first scope:"project" flag'. That can no longer happen. src/sase/feature_flags/models.py:45 shows FeatureFlagDefinition carrying only key, kind, description and bead -- no scope -- and all six registered flags in registry.py (admin_center_flags, gate_shell_handoff, link_pager, provider_drain, ref_sync_gesture, typed_launch_units) declare no scope. src/sase/feature_flags/resolver.py:95 now emits scope_violation for ANY 'source == "local"' override rather than only for global-scope flags, and docs/configuration.md no longer documents scope:"project" as locally overridable. The SASE_FEATURE_FLAGS transport still pins a child to the launcher's snapshot, but with no per-project overridable flag there is no value that can legitimately differ between launcher and workspace. Re-file with a +1 if project-scoped flags are ever reintroduced.

## Lineage

```mermaid
flowchart TD
    n0["sase-o2: SASE_FEATURE_FLAGS pins an agent runner to the launcher's flag resolution, so a scope:\"project\" flag would resolve against the wrong project [closed]"]
```

# Bead: sase-rf — Stabilize snippet-name elsewhere-collision verdict under full-suite load

[Bead Pages](../README.md) / sase-rf

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-rd.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-rd.land/README.md) · **Size:** small
**Created:** 2026-08-20 12:18:31 EDT · **Closed:** 2026-08-24 13:29:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-r7][1] | Same snippet-name async verdict settle mechanism, but a distinct pytest node |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-r7/README.md

<!-- sase:links:end -->

## Description

Phase sase-rd.5 observed tests/ace/tui/modals/test_snippet_name_modal.py::test_elsewhere_collision_loads_other_template_but_keeps_destination leave the verdict at Checking after a fixed 0.25s pause under full-suite contention; an immediate serial rerun passed. Replace the fixed pause with an explicit wait_for on the collision verdict.

---

\## Flake report

- **Test:** `tests/ace/tui/modals/test_snippet_name_modal.py::test_elsewhere_collision_loads_other_template_but_keeps_destination`
- **Repro:** `just check-full`

Failed once under the full parallel suite with the verdict still on Checking after 0.25s; immediate serial rerun on the unchanged tree passed. Fail/pass observation 1/2; does not reproduce serially.

## Notes

[2026-08-20T16:19:07Z · sase-rd.land] RELATED: sase-r7 — same snippet-name async verdict settle mechanism, but a distinct pytest node. RELATED: sase-og — same snippet-name modal parallel-lane flake family, distinct node. RELATED: sase-ct — retired ACE TUI flake umbrella; node-specific task created per its close policy. Typed artifact links could not be written because artifact_links is disabled and the feature-enabled command rejected the current project key.

[2026-08-25T22:05:14Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-r7

## +1 Evidence

> **+1** by `sase-ri.land` · 2026-08-21 06:01:22 EDT
> **Observed since:** 2026-08-21 05:57:42 EDT
>
> Forwarded PROPOSED FOLLOW-UP from sase-ri.4: test_elsewhere_collision_loads_other_template_but_keeps_destination failed under an escalated full-suite lane and passed on the exact rerun; canonical duplicate is this task (sase-rg is superseded).

## Lineage

```mermaid
flowchart TD
    n0["sase-rf: Stabilize snippet-name elsewhere-collision verdict under full-suite load [closed]"]
```

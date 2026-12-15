# Bead: sase-13c — Selection-health flake: AcePage group reports reset-hook leaks

[Bead Pages](../README.md) / sase-13c

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nh--4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nh.md) · **Size:** large
**Created:** 2026-09-19 03:46:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-j7][1] | AcePage reset-hook leak assertion is in the process-global/harness-leak neighborhood that sase-j7 owns; filed as a node-specific flake because j7 phases are closed and this is not the sase-ct umbrella. |
| related | [bead:sase-oz][2] | Same AcePage harness file; sase-oz tracks test_ace_page_fast_startup_is_structurally_quiet teardown races, this node is test_ace_page_group_reports_reset_hook_leaks. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-j7/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oz/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/test_ace_testing.py::test_ace_page_group_reports_reset_hook_leaks
`
- **Repro:** `just selection-health --fail-on-new-flake`

On 2026-09-19, just selection-health --fail-on-new-flake reports this node exceeds
tests/reproducible_flake_baseline.txt. Gate evidence after effective-after
2026-08-15T17:22:27Z has 2 full-run failure records across 2 distinct changed-file
sets, with dirty-audit and fixed-at evidence discounted: first
20260909T202355Z-0879bfe5fddb-786186-full-run.json, last
20260919T004735Z-59c82a36e85f-1823286-full-run.json. The numbered-notification-tabs landing diff does
not touch this test; no serial root-cause repro was attempted in this baseline hygiene
pass.

## Notes

[2026-10-29T05:35:41Z · 15r] Backlog triage 2026-10-29: closed sibling sase-1a8 (tests/test_ace_testing.py::test_ace_page_group_rejects_overlapping_checkouts) as a duplicate of this bead. Same AcePageGroup teardown failure: NoMatches '#stitches-timeline' from the link-rail refresh, focus None. Both nodes failed together in ToolRun 9c299cefca56681b54ce3beac6555f82. Fix both nodes together.

## +1 Evidence

> **+1** by `sase-12z.5.2--a` · 2026-09-19 06:49:51 EDT
> **Observed since:** 2026-09-19 06:38:39 EDT
>
> Independent reproduction: just check-full ffyrykbta25b flake baseline gate 2026-09-19T10:37Z reported this node among 12 exceeding tests/reproducible_flake_baseline.txt (records after 2026-08-15T17:22:27Z, at most 5 failures per run). This workspace did not rebase onto origin; visual-integration sase-12z.5.2 now lists the node against this existing flake task.

> **+1** by `sase-12z.5.land` · 2026-09-20 12:20:50 EDT
> **Observed since:** 2026-09-20 11:21:47 EDT
>
> Independent recurrence forwarded by the land agent for epic sase-12z.5. During phase sase-12z.5.1 (2026-09-18) tests/test_ace_testing.py::test_ace_page_group_reports_reset_hook_leaks failed in the escalated full non-visual lane and then passed in a focused rerun (2 passed in 70.62s) on the same unchanged tree. That phase changed only src/sase/xprompts/skills/sase_final.md and two skill-source tests, so it cannot affect AcePage reset hooks.

> **+1** by `sase-1ev.land` · 2026-10-03 07:09:55 EDT
> **Observed since:** 2026-10-03 05:09:21 EDT
>
> Seen again by the sase-1ev land agent in sase tool run check 9c299cefca56681b54ce3beac6555f82 (2026-10-03): test_ace_page_group_reports_reset_hook_leaks failed in AcePageGroup.__aexit__ via the link-rail refresh NoMatches on CommitsPane during the full scoped lane; passed 3/3 in isolation on the same tree immediately after.

## Lineage

```mermaid
flowchart TD
    n0["sase-13c: Selection-health flake: AcePage group reports reset-hook leaks [ready]"]
```

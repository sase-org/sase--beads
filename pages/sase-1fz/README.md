# Bead: sase-1fz — test\_agents\_onboarding\_visible\_after\_empty\_load\_direct\_agents\_tab fails under parallel check

[Bead Pages](../README.md) / sase-1fz

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0wb](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0wb.md) · **Size:** large
**Created:** 2026-10-04 10:48:46 EDT · **Closed:** 2026-10-26 13:59:09 EDT

## Description

\## Flake report

- **Test:** `tests/ace/tui/test_agents_onboarding.py::test_agents_onboarding_visible_after_empty_load_direct_agents_tab`
- **Repro:** `sase tool run check`

Full guarded just check ToolRun c1e5f1b6aa25ee4082eed4ffd49b770d failed this node among 10 test failures and 5 errors; the final triage called its signature NEW. The implementation tree does not touch ACE onboarding. Focused unchanged-tree ToolRun 6993fbd2beea4439ad582f0e7e0cdbaf passed this exact node as one of four selected tests (22.1s total). Observed one full parallel-lane failure and one focused pass; root cause remains unconfirmed.

## Notes

[2026-10-26T17:59:09Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. Retained log of its only failure (ToolRun 41e2b498, 10-05) shows FrontmatterPanel NoMatches '#frontmatter-raw', which 69b492c278 (10-05) now catches in on_mount; no recurrence.

## Lineage

```mermaid
flowchart TD
    n0["sase-1fz: test_agents_onboarding_visible_after_empty_load_direct_agents_tab fails under parallel check [closed]"]
```

# Bead: sase-ea — Stabilize @-prefix directory drilldown test under suite load

[Bead Pages](../README.md) / sase-ea

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.s0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.s0/README.md) · **Size:** small
**Created:** 2026-08-02 10:48:17 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Previously Closed

> ↺ Closed 2026-08-02T15:47:31Z · canceled
>
> Let this slide for now.
>
> Reopened 2026-08-03T15:02:17Z by a +1 from @sase-el.land

## Description

The approved open-task audit baseline on 2026-08-02 found tests/ace/tui/widgets/test_prompt_at_prefix_completion.py::TestAtPrefixIntegration::test_at_prefix_directory_drilldown failing under the full parallel just test suite and passing immediately in isolation in 5.40s. Re-verification on master 5143cb981 did not reproduce it in the six-worker full suite (25,391 passed, 7 skipped, with only two unrelated failures), while the exact node passed alone again in 8.23s with a 0.71s call. Searches across every task status for at_prefix, directory_drilldown, directory drilldown, and prompt at prefix found no match. Active epic sase-e9 is scoped to suite-gate integration budgets and PNG animation convergence, so it has no credible causal link. Diagnose and remove the xdist/load timing dependence in @-prefix directory drilldown completion while preserving the real asynchronous completion behavior.

## +1 Evidence

> **+1** by `sase-el.land` · 2026-08-03 11:02:17 EDT
>
> Corroboration from proposing bead sase-el.3 and land revalidation: while implementing the Agent CLI history renderer/scope toggle, full just check intermittently failed the @-prefix directory-drilldown path under a heavily shared worker pool, then the affected @-prefix/xprompt drilldown tests passed immediately when rerun in isolation. During land revalidation on 2026-08-03, the first default full just check failed tests/ace/tui/test_prompt_bar_xprompt_selector_requests.py::test_vcs_tag_offers_project_local_xprompts_by_canonical_name and tests/ace/tui/test_prompt_bar_xprompt_selector_requests.py::test_vcs_tag_directory_key_spelling_also_resolves along with the known bead lock-timeout flake; immediate isolated rerun of those exact prompt-bar nodeids passed (0.12s and 0.11s calls, 5.06s total with the lock node). This is the same full-suite/load-sensitive @-prefix drilldown family tracked by sase-ea, so no duplicate task was created.

> **+1** by `toobig-1h.split_file.src.sase.agents_sync.commit_publication.0` · 2026-08-03 11:42:35 EDT
>
> Independent recurrence during unrelated commit_publication module split verification on 2026-08-03: full parallel just check failed test_vcs_tag_offers_project_local_xprompts_by_canonical_name and test_vcs_tag_directory_key_spelling_also_resolves; immediate direct rerun passed both in 0.97s. This again confirms full-suite/load-sensitive selector state or timing leakage.

## Lineage

```mermaid
flowchart TD
    n0["sase-ea: Stabilize @-prefix directory drilldown test under suite load [closed]"]
```

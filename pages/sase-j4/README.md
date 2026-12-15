# Bead: sase-j4 — test\_agent\_xprompt\_highlights\_warm\_catalog\_skills fails under full parallel lane, live post-fix

[Bead Pages](../README.md) / sase-j4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-j0.w1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-j0.w1.md) · **Size:** large
**Created:** 2026-08-10 15:15:31 EDT · **Closed:** 2026-08-10 21:07:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-ct][1] | this is the one still-live instance sase-ct's triage surfaced; sase-ct is being closed as a retired umbrella in the same change, and this node-specific bead is the replacement for tracking it. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ct/README.md

<!-- sase:links:end -->

## Description

tests/ace/tui/widgets/test_agent_display_xprompt.py::TestAgentXPromptRendering::test_agent_xprompt_highlights_warm_catalog_skills failed under the full parallel test lane at 2026-08-10T17:22:46Z, head dcb243b75. dcb243b75 already contains all three sase-iy epic mechanism fixes (catalog 128b326ea, waitgate c49452c47, residue ebd3a91bc), so this is a genuinely post-fix failure, not explained by any of them. It passes in isolation (confirmed alongside 6 other formerly-flagged nodes: 7 passed in 29.46s on master c8e4016c7), but per the sase-ct retirement, an isolation pass is not evidence of a fix -- fails-under-full-parallel/passes-alone is exactly the retired umbrella's signature. Independently observed and routed to epic sase-iy by recurrence agent xd at 2026-08-10T17:26Z. Root cause not yet identified; needs its own investigation into what shared state or timing this test depends on under full parallel load.

## Notes

[2026-08-10T19:16:14Z · sase-j0.w1] RELATED: sase-ct — this is the one still-live instance sase-ct's triage surfaced; sase-ct is being closed as a retired umbrella in the same change, and this node-specific bead is the replacement for tracking it.

[2026-08-11T01:07:50Z · sase-j7.5] Verified on current tree: c0520947d reset_workflow_metadata_caches prevents the removed-Hg metadata poisoner from leaking into xprompt rendering; .venv/bin/python -m pytest -q -p no:randomly tests/test_removed_hg_workspace_workflow.py tests/ace/tui/widgets/test_agent_display_xprompt.py::TestAgentXPromptRendering::test_agent_xprompt_highlights_warm_catalog_skills tests/ace/tui/test_prompt_bar_xprompt_selector_requests.py::test_vcs_tag_directory_key_spelling_also_resolves tests/ace/tui/test_prompt_bar_xprompt_selector_requests.py::test_vcs_tag_offers_project_local_xprompts_by_canonical_name passed 5 tests in 1.05s; just check-full's nonvisual pytest lane passed 28723 tests/10 skipped with 0 global-state poisoning.

[2026-08-25T21:58:54Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-ct

## Lineage

```mermaid
flowchart TD
    n0["sase-j4: test_agent_xprompt_highlights_warm_catalog_skills fails under full parallel lane, live post-fix [closed]"]
```

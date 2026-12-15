# Bead: sase-1ug — sase-telegram tests patch removed sase.project\_display\_names.\_project\_display\_name\_map\_cached

[Bead Pages](../README.md) / sase-1ug

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md) · **Size:** small
**Created:** 2026-11-20 13:35:43 EST · **Closed:** 2026-11-27 10:09:07 EST

## Description

Proposed by phase beads sase-1tz.3.1.6 (tg_transport, note #1) and sase-1tz.3.1.7 (tg_degraded, note #2) of epic sase-1tz.3.1; filed by the sase-1tz.3.1 land agent.

`tests/test_formatting.py:169` and `tests/test_inbound.py:2878` in sase-telegram monkeypatch `sase.project_display_names._project_display_name_map_cached`. sase commit 19f497f82d ("refactor(project-display): split project_display_names into private modules") removed that name from the facade. Four tests ERROR at setup against current sase master: `TestBuildForkCopyText::test_tag_prompt_renders_tag_form` and three `TestBeadProjectContext` tests. As a result, sase-telegram's `sase tool run check` stays red (817 and then 876 passed, plus these 4 errors). Both phases reproduced the errors identically on the clean sase-telegram base with git stash.

Fix: retarget the patches at the equivalent seam in the split modules, or better at a public seam. The name cache now lives in `sase._project_display_cache` (`_PROJECT_DISPLAY_NAME_CACHE`, `_cached_projects_root_key`), which has no `_project_display_name_map_cached` function, so pick the seam deliberately. Then rerun `sase tool run check` from the sase-telegram checkout.

---

\## CI failure

- **Node:** `sase-telegram tests/test_formatting.py::TestBuildForkCopyText::test_tag_prompt_renders_tag_form (+3 tests/test_inbound.py::TestBeadProjectContext)`

Deterministic AttributeError at setup: the patched name no longer exists on sase.project_display_names after sase 19f497f82d; reproduced identically on the clean sase-telegram base by two phases.

## Notes

[2026-11-27T15:09:07Z · 1h5] Backlog triage (2026-11-27), verified on master 6b58ad0fe2: Fixed in sase-telegram 6c01cbb (2026-11-25, 'repair Telegram display test seam'): the _project_display_name_map_cached patches were removed from tests/test_formatting.py and tests/test_inbound.py and replaced by a shared conftest fixture patching sase._project_display_labels.cached_project_display_snapshot (exists in sase src/sase/_project_display_labels.py:11). grep finds no remaining reference to the removed name.

## +1 Evidence

> **+1** by `sase-1tz.4.1.land` · 2026-11-21 07:33:00 EST
> **Observed since:** 2026-11-21 07:23:18 EST
>
> Corroboration relayed by the sase-1tz.4.1 land agent from phase sase-1tz.4.1.5 note #5: sase-telegram check 07180631866d77a41c3b5fd5c0e8f582 (sase cd7c9f85c4 + sase-telegram bffd4f6) passed Ruff, mypy, and 881 tests but hit the same four AttributeError setup errors for removed sase.project_display_names._project_display_name_map_cached (tests/test_formatting.py::TestBuildForkCopyText::test_tag_prompt_renders_tag_form and three tests/test_inbound.py::TestBeadProjectContext tests). The phase reproduced all four identically on git-archive clean snapshots of both repos; the failure is unrelated to the blob_adopt reader changes.

## Lineage

```mermaid
flowchart TD
    n0["sase-1ug: sase-telegram tests patch removed sase.project_display_names._project_display_name_map_cached [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1tz.4.1.5][1] | Confirm existing task covers clean-base Telegram fixture errors before recording phase verification | 1 |
| read-by | [agent:sase-1tz.4.1.land][2] | Land sase-1tz.4.1: check whether this matches a phase PROPOSED FOLLOW-UP | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.4.1.land/README.md

<!-- sase:referenced-by:end -->

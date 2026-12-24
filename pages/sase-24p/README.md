# Bead: sase-24p — test\_cold\_project\_catalog\_shows\_no\_hints fails when the prompt's warm-up is still running

[Bead Pages](../README.md) / sase-24p

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-249.1.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-249.1.3.1.land/README.md) · **Size:** small
**Created:** 2026-12-24 13:18:55 EST

## Description

Found by phase sase-249.1.3.1.4 (note 4) in its conflict gate. Not caused by that phase, which does not touch completion.

**Likely cause:** when the prompt is mounted, a worker runs `_warm_vcs_completion_catalogs` (`src/sase/ace/tui/widgets/_file_completion_base.py`), which calls `load_project_tag_catalog`. If it is still running when the test patches that function, its calls count as calls made by rendering. The recorded calls fit: `call()` is the warm-up's own, and `call(None).wire_targets()` matches `build_vcs_project_completion_entries`. This was read from the code, not forced.

**Suggested fix:** wait for the warm-up worker before the patch, or turn it off in the test app.

---

\## Flake report

- **Test:** `tests/ace/tui/widgets/test_completion_add_key.py::test_cold_project_catalog_shows_no_hints
`
- **Repro:** ``

"Expected 'load_project_tag_catalog' to not have been called. Called 4 times."

- Failed once, in tool run 6dfbfec924ed5e9fbfe7c63151df420e.
- The file then passed 5 of 5 reruns on the phase's change and on its base, and 3 of 3 on 7ea9854cdf.

## Lineage

```mermaid
flowchart TD
    n0["sase-24p: test_cold_project_catalog_shows_no_hints fails when the prompt's warm-up is still running [open]"]
```

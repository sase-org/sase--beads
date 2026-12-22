# Bead: sase-22w — sase-bob: delete the pre-section draft layout once the minimum sase has the section API

[Bead Pages](../README.md) / sase-22w

**Status:** ○ open · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.sase-229.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-229.land/README.md) · **Size:** small
**Created:** 2026-12-22 00:55:25 EST

## Description

Proposed by sase-229.6 (note #3). The epic plan lists this as out of scope.

Epic sase-229 gave bob beads their own `bob_task` and `requested_changes` section fields. sase-bob keeps the old layout for hosts whose sase has no section API. Once the minimum sase version in `pyproject.toml` includes that API, delete:

- `sase_api.task_type_sections_available()` and its probe spec
- `draft.bead_description()` and `draft.bead_redo_description()`
- the `sections` switch in `task_types.task_type_spec()`
- the tests and conftest support for the forced-off probe
- the "An older sase on the dispatch host" paragraph in `docs/dispatch.md`

Keep `_bridge_facts()` in `sase_api.py`: it also repairs a redo after a vault edit.

Blocked on the version floor (sase-219), which must reach a sase release containing sase commit 40e4faf16f.

---

\## Feature proposal

Remove the section capability probe and the old description layout when the sase floor includes the section API.

The epic must support older hosts until a sase release with the section API is the minimum version.

## Lineage

```mermaid
flowchart TD
    n0["sase-22w: sase-bob: delete the pre-section draft layout once the minimum sase has the section API [open]"]
```

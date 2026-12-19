# Bead: sase-20y — install-dev fails to follow a renamed unpublished plugin distribution

[Bead Pages](../README.md) / sase-20y

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.land/README.md) · **Size:** small
**Created:** 2026-12-19 08:58:28 EST

## Description

Proposed by phase sase-1yx.3 (note #2) during the bob-sase -> sase-bob rename pilot on the Mac. Workaround used by the pilot gate: `sase plugin uninstall bob-sase` before `just install-dev`. Fix: make `_resolve_dev_plugin` refuse up front with a clear error when a plugin it would fall back to PyPI for has no PyPI distribution, and name the `sase plugin uninstall` step for a renamed distribution.

---

\## Bug

- **Location:** `tools/_sase_install_plan.py _resolve_dev_plugin`

Start with a uv receipt containing an editable entry for an old unpublished distribution (e.g. `bob-sase`) and run `just install-dev --dry-run --with sase-bob`: the dry run keeps `bob-sase` and resolves `--with sase-bob` against PyPI (where it does not exist) instead of refusing; once the old checkout path is removed it also looks up `bob-sase` on PyPI.

Any rename of a private/unpublished SASE plugin breaks `just install-dev` with an obscure PyPI resolution error instead of naming the uninstall step.

## Lineage

```mermaid
flowchart TD
    n0["sase-20y: install-dev fails to follow a renamed unpublished plugin distribution [open]"]
```

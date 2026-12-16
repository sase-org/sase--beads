# Bead: sase-1zi — install --with drops an explicit git/URL/path source for a plugin not already in the receipt

[Bead Pages](../README.md) / sase-1zi

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md) · **Size:** medium
**Created:** 2026-12-16 10:21:28 EST

## Description

\## Bug

- **Location:** `tools/_sase_install_plan.py build_plan (with_reqs used only for its ==pin)`

Proposed by phase sase-1yx.2.1.6 (epic sase-1yx.2.1, PROPOSED FOLLOW-UP note #2). The land agent confirmed it by reading the code at c7df77c420.

In `tools/_sase_install_plan.py` `build_plan`, each `--with` spec is parsed into `with_reqs`. The plugin loop then passes only `pinned = with_reqs[key].specifier` (used as `pinned_version` when it is `==X`) and `req=base_req` to `_resolve_dev_plugin` / `_resolve_pypi_plugin`. For a plugin not already in the uv receipt, `base_req` is None, so a git, URL, or path source carried by the `--with` entry is dropped.

Repro: `just install-dev --with git+https://github.com/example/sase-github` (or `just install --with ...`) on a receipt without sase-github plans a bare PyPI `--with sase-github`.

Fix direction: when the `--with` entry itself carries a git, URL, editable, or path source, make it the desired requirement. For a missing plugin, plan it as an add. Otherwise plan a consequential retarget. Do this in both dev and PyPI modes. Add tests next to tests/sase_install/test_plugin_policy.py. The dev-mode keep-source policy landed in 04155e757d.


Users and agents cannot add a plugin from a git, URL, or path source through `install --with`. The plan silently installs the PyPI build instead (or fails when none is published).

## Lineage

```mermaid
flowchart TD
    n0["sase-1zi: install --with drops an explicit git/URL/path source for a plugin not already in the receipt [open]"]
```

# Bead: sase-1xk — rust-install cached-wheel path hides sase\_core\_rs from concurrent imports

[Bead Pages](../README.md) / sase-1xk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:56:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ud][1] | Same missing-module window, in the cached-wheel install path that fix left alone. |
| related | [bead:sase-1xu][2] | Same missing-PAYLOAD / empty-namespace window while replacing a regular wheel; 1xk is rust-install cached-wheel, this flake is rust-dev-install over a wheel |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ud/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xu/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `Justfile, rust-install cached-wheel branch (uv pip install --reinstall-package sase-core-rs)`

uv uninstalls the old package before it installs the new one. The phase worker ran 40 reinstalls under 6 looping importers in a throwaway venv: 148 import errors in 1,483 imports (missing module, missing .so, empty namespace package), no SIGBUS.

Affects just install-venv and rust-install-uv-tool. The sase-1xe plan left this path alone on purpose. src/sase/dev_update/native_swap.py and the bridge .pth in tools/dev_install_sase_core_rs already solve the same window for source builds.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xk: rust-install cached-wheel path hides sase_core_rs from concurrent imports [ready]"]
```

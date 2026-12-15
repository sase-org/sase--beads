# Bead: sase-tr — PluginsRequired version-mismatch install closes without updating the plugin

[Bead Pages](../README.md) / sase-tr

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-to.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-to.land.md) · **Size:** medium
**Created:** 2026-08-25 14:45:09 EDT · **Closed:** 2026-09-18 12:14:03 EDT

## Description

The PluginsRequired command passes each roster name to plan_install. plan_install returns AlreadyInstalled for any matching receipt row without evaluating the required version, and _execute_install then emits a successful result without changing that row. A version_mismatch gate can therefore close while its declared requirement remains unsatisfied. Found while landing sase-to; this behavior predates the definitive-PyPI-fallback commit and is not caused by that epic.

---

\## Bug

- **Location:** `src/sase/plugins/_required_gate_spec.py::_execute_install and src/sase/plugins/_operations_install.py::plan_install`

Create a PluginsRequired roster entry with kind version_mismatch for a plugin already present at an out-of-range version, then answer Install. plan_install returns AlreadyInstalled based only on the normalized distribution name, _execute_install records it as installed, and the command exits 0 without running uv or satisfying the requirement.

Projects with an installed but incompatible required plugin can have their blocking gate dismissed as successfully handled while agents continue under the wrong plugin version.

## References

- file:explicit:a47997e06b0a3a88bb2e86ac

## Lineage

```mermaid
flowchart TD
    n0["sase-tr: PluginsRequired version-mismatch install closes without updating the plugin [closed]"]
```

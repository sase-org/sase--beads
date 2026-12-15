# Bead: sase-1xc — Macro discovery memo tests fail when any ambient sys.path directory changes mid-test

[Bead Pages](../README.md) / sase-1xc

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m4--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m4.md) · **Size:** small
**Created:** 2026-12-12 10:02:50 EST

## Description

\## Flake report

- **Test:** `tests/macro/test_macro_discovery_policy.py::TestDiscoveryMemoInvalidation::test_disable_env_and_syspath_mtime_invalidate_memo`
- **Repro:** `D=$(mktemp -d); (while :; do touch $D; done) & PYTHONPATH=$D .venv/bin/python -m pytest tests/macro/test_macro_discovery_policy.py::TestDiscoveryMemoInvalidation -q; kill %1
`

- Failed once under `sase tool run check` (ToolRun 80651f4228b8ca66914fcb8726c336cc, escalated xdist lane, 64777 passed) at line 365: `assert calls[0] == after_prepend`, 8 == 6. Passed 3/3 serially on the same tree.
- **Root cause, proven:** `_install_signature()` in `src/sase/main/plugin_discovery.py` keys the memo on `st_mtime_ns` of every real `sys.path` directory. The test asserts a memo hit between two calls while leaving the ambient `sys.path` in place, so any unrelated write to one of those directories in between causes a legitimate rescan. Ambient entries include the checkout root and, through this host's `PYTHONPATH`, the shared `~/.local/bin` and `/usr/local/bin`.
- **Deterministic repro:** add a throwaway directory to `PYTHONPATH` and `touch` it in a loop while running the class. 3/3 runs failed, and `test_memo_hit_skips_rescan` in the same class failed with it.
- **Fix:** pin `sys.path` to test-owned directories for `TestDiscoveryMemoInvalidation` (both tests), or stub the signature inputs. The production memo is behaving correctly; do not change it.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xc: Macro discovery memo tests fail when any ambient sys.path directory changes mid-test [ready]"]
```

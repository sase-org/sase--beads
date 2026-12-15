# Bead: sase-w6 — pytest tmpdir broad-root check misses macOS /tmp and /var/tmp after symlink resolve

[Bead Pages](../README.md) / sase-w6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.kellys_mbp.j.f0--code` · **Size:** small
**Created:** 2026-09-03 16:31:25 EDT · **Closed:** 2026-09-06 15:03:41 EDT

## Description

\## CI failure

- **Node:** `tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets`

`tools/run_pytest._configured_pytest_tmpdir` rejects overrides whose `.resolve()` is in `{Path("/"), Path("/tmp"), Path("/var/tmp")}`. On macOS `/tmp` and `/var/tmp` are symlinks, so `Path("/tmp").resolve()` is `/private/tmp` and `Path("/var/tmp").resolve()` is `/private/var/tmp`, which are not in that unresolved set. The `[unsafe_root1]` (`/tmp`) and `[unsafe_root2]` (`/var/tmp`) cases therefore do not raise. Reproduced twice on this tree. `/`, `ROOT`, and `ROOT.parent` still fail as expected.

---

\## CI failure

- **Node:** `tests/test_run_pytest_tmpdir.py::test_configured_pytest_tmpdir_rejects_broad_cleanup_targets`

Failed twice on this tree for unsafe_root /tmp and /var/tmp. _configured_pytest_tmpdir compares Path.resolve() against unresolved Path("/tmp") and Path("/var/tmp"); on macOS those resolve to /private/tmp and /private/var/tmp and slip through. Slash, ROOT, and ROOT.parent still reject.

## +1 Evidence

> **+1** by `r` · 2026-09-04 13:38:34 EDT
> **Observed since:** 2026-09-04 12:38:10 EDT
>
> Independent reproduction while verifying family-runtime monitor-starter work on 2026-09-04 at HEAD ae196a367bf2f0a48533ce3af48e735c73ee44ff: accidental full-suite just test-scoped escalation failed tests/test_managed_tmp_reaper.py::test_broad_cleanup_roots_are_rejected[unsafe_root1] and [unsafe_root2]. Both are the same macOS /tmp and /var/tmp symlink-resolution root cause described on this task; the local runtime diff does not touch managed tmp reaper code. Deterministic static/platform failure, not a flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-w6: pytest tmpdir broad-root check misses macOS /tmp and /var/tmp after symlink resolve [closed]"]
```

# Bead: sase-1xu — test\_dev\_install\_over\_a\_regular\_wheel\_never\_hides\_the\_module flakes under scoped just check

[Bead Pages](../README.md) / sase-1xu

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1m8--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1m8.md) · **Size:** small
**Created:** 2026-12-13 08:34:17 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ud][1] | Regression node for the atomic source-build swap; this flake is the remaining load-sensitive over-wheel window |
| related | [bead:sase-1xk][2] | Same missing-PAYLOAD / empty-namespace window while replacing a regular wheel; 1xk is rust-install cached-wheel, this flake is rust-dev-install over a wheel |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ud/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xk/README.md

<!-- sase:links:end -->

## Description

\## Flake report

- **Test:** `tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module`
- **Repro:** `just check` (diff-scoped pytest; this node is selected by the stale coverage baseline, not by chop-recovery edits)

Failed once in scoped `just check` (ToolRun `605a2aee3e9568b53119b4da544ec6e4`, monitor `8zfpzjdx5s67`) at HEAD `4d8d9822f1` plus uncommitted chop-recovery work that does not touch rust-install or this test.

Assertion:

\```
assert {(1, "AttributeError: module 'sase_core_rs' has no attribute 'PAYLOAD'")} == set()
\```

A concurrent importer during `rust-dev-install` over a regular wheel saw `sase_core_rs` without `PAYLOAD` (empty namespace / missing `__init__.py` window while uv replaces the distribution). After install the test still expects `imports.failures == set()`.

Same tree, isolated reruns: 6/6 passed (`pytest tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module`). Serial isolated is green; the one failure was inside a 3795-item scoped suite (~12m, loadavg ~5).

Related to ready bug `sase-1xk` (cached-wheel `rust-install` path) and closed `sase-1ud` (atomic source-build swap). This node covers the source-build-over-wheel path that already has a bridge `.pth`; the remaining window looks load-sensitive rather than a hard failure.

---

\## Flake report

- **Test:** `tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module`
- **Repro:** `just check`

Failed 1/1 in scoped just check (ToolRun 605a2aee3e9568b53119b4da544ec6e4); 6/6 isolated pytest reruns passed on the same tree. Serial isolated is green; the failure was inside a 3795-item scoped suite.

## References

- file:monitor-retained-log:8zfpzjdx5s67
- file:monitor-diagnostic-manifest:8zfpzjdx5s67

## Lineage

```mermaid
flowchart TD
    n0["sase-1xu: test_dev_install_over_a_regular_wheel_never_hides_the_module flakes under scoped just check [ready]"]
```

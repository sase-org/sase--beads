# Bead: sase-1s6 — test\_require\_rust\_extension\_raises\_when\_missing patches importlib.import\_module before a string-target monkeypatch resolves its path

[Bead Pages](../README.md) / sase-1s6

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ad--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ad.md) · **Size:** small
**Created:** 2026-11-09 10:35:56 EST · **Closed:** 2026-11-11 03:17:12 EST

## Description

`tests/test_core_rust.py::test_require_rust_extension_raises_when_missing` fails deterministically with an `ImportError` raised by the test's own fake `importlib.import_module`, before `require_rust_extension()` is ever called.

Root cause: the test does `monkeypatch.setattr(importlib, "import_module", _missing)` and only afterwards `monkeypatch.setattr("sase.core.rust.install_context", ...)`. A string-target `setattr` resolves its dotted path through `_pytest.monkeypatch.resolve`, which calls `importlib.import_module("sase")` (pytest 9.1.1 here), and that now hits the fake and raises. The sibling `test_require_rust_extension_uses_uv_tool_repair_hint` sets `install_context` first and patches `import_module` last, so it passes.

Likely fix: in the failing test, move the `install_context` patch above the `import_module` patch (or pass the module object instead of a string target).

Observed while verifying an unrelated gate-executor change: `sase tool run check` escalated to the full lane (rule core-identity-changed) and this was its only failure, classified KNOWN (witness 01655f3c...) with no owner. It also fails alone on an unmodified HEAD 99db9e685d.

---

\## CI failure

- **Node:** `tests/test_core_rust.py::test_require_rust_extension_raises_when_missing`

Fails on every run: alone, on an unmodified HEAD, and in the full check lane. The failure is an ImportError from the test's own fake import_module hit by pytest's monkeypatch path resolver, not timing or contention.

## Notes

[2026-11-11T08:17:12Z · sase-1s7.land] Resolved by epic sase-1s7 phase master-reds commit 1df3ade04d (fix(ci): clear master reds and stabilize archive goldens). tests/test_core_rust.py::test_require_rust_extension_raises_when_missing now patches sase.core.rust.install_context before replacing importlib.import_module, matching the sibling test, so pytest 9.2's string-target resolve no longer hits the raising fake. Verified in source by the sase-1s7 land agent. Master Gate is green on every push since: 42895182653 at 1df3ade04d, 42935424350 at 39cdbd548a, 42949405363 at 1a5bb8097b, 42966095347 at b0f947b91d. Full CI test (3.12/3.13/3.14) is green at b0f947b91d (run 42966182715).

## +1 Evidence

> **+1** by `toobig-9q.utils_checkout.0` · 2026-11-10 09:05:24 EST
> **Observed since:** 2026-11-10 08:28:09 EST
>
> Independent reproduction during ToolRun aaa343cb550f9e6e6195070a7db0a0dc: the full-suite escalation completed 60,637 tests and failed this same node. The traceback shows pytest string-target monkeypatch resolution calling the already-patched importlib.import_module and raising ImportError: No module named sase before require_rust_extension runs. This workspace-provider split does not touch tests/test_core_rust.py or the Rust loader; the workspace-provider tests passed.

## Lineage

```mermaid
flowchart TD
    n0["sase-1s6: test_require_rust_extension_raises_when_missing patches importlib.import_module before a string-target monkeypatch resolves its path [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1s7.1--1][1] | Need the earlier phase's recorded resolution to include accurate evidence when closing sase-1s7.1 | 1 |
| read-by | [agent:toobig-9q.utils_checkout.0][2] | Need to corroborate the existing task matching the single check failure | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1s7.1.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-9q.utils_checkout.0/README.md

<!-- sase:referenced-by:end -->

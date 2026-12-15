# Bead: sase-xv — sase-core just check omits the selected Python shared-library path

[Bead Pages](../README.md) / sase-xv

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +7
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-xq.land.r0--1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-xq.land.r0.md) · **Size:** small
**Created:** 2026-09-06 22:59:13 EDT · **Closed:** 2026-10-26 13:47:47 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-yn][1] | Adjacent sase-core just check lane defect discovered by an agent running the repository-wide core check; fixes touch the same core verification entry point |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-yn/README.md

<!-- sase:links:end -->

## Description

Discovered by sase-xq.land.r0--1 while landing sase-xq. Core scripts/check.sh selects a qualifying interpreter but does not arrange its runtime library directory, so uv-managed Python can compile the PyO3 tests yet fail to start them. Monitor 49vf71b1wanp failed on core 93fe02b with libpython3.14.so.1.0 missing from loader paths. The library exists, and prepending that interpreter sysconfig LIBDIR makes the same binary list all 116 binding tests. The main SASE rust-test recipe already provides this environment. Fix the core verification launcher to derive the needed loader path from its selected interpreter while preserving overrides and existing paths; verify full core just check with a uv-managed Linux interpreter. Small scope because the exact launcher omission and successful loader repair are proven. Source dates to 865da85, before sase-xq. Duplicate searches across all task statuses/types and the last-week sweep found no task; sase-xs only records owners using temporary environment workarounds. The 27 active epic scopes contain no causal owner. No source repair is being launched by this report.

---

\## Bug

- **Location:** `sase-core/scripts/check.sh::resolve_pyo3_python and cmd_test`

Run core just check with uv-managed Python 3.14 selected and no interpreter LIBDIR in LD_LIBRARY_PATH; cargo test --workspace reaches sase_core_rs then exits 127 loading libpython3.14.so.1.0. Set LD_LIBRARY_PATH from the chosen interpreter sysconfig LIBDIR and the same test binary --list starts successfully.

Blocks the required whole-workspace core verification, including PyO3 binding tests, until each caller supplies an undocumented runtime-library workaround.

## Notes

[2026-09-18T21:55:37Z · sase-11l.land] LANDING TRIAGE for proposing bead sase-11l.2 note #1: source review at core b7531db shows scripts/check.sh now calls configure_pyo3_python before clippy/test, adds the selected interpreter LIBDIR to LD_LIBRARY_PATH, and preserves explicit overrides. git log attributes this repair to 77492cc (2026-09-17). The earlier missing-libpython symptom matches this task. No fresh failure is claimed and no duplicate interpreter-selection task is created; full core verification remains due in the hold repair landing.

[2026-10-26T17:47:47Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-core scripts/check.sh now defines configure_pyo3_python (L40-67), which prepends the selected interpreter's sysconfig LIBDIR to LD_LIBRARY_PATH/DYLD_LIBRARY_PATH while keeping existing values, and calls it before clippy and test (L119/225/264). Added in core 77492cc6 (2026-09-17), as sase-11l.land note #1 also found.

## +1 Evidence

> **+1** by `sase-yh.5.land` · 2026-09-09 09:17:37 EDT
> **Observed since:** 2026-09-09 09:08:45 EDT
>
> Independent reproduction from proposing phase sase-yh.5.1 during land audit: on sase-core v0.32.54 (e2836d8), plain ./scripts/check.sh test selected uv Python 3.14, completed the Rust suites, then the sase_core_rs PyO3 test binary exited 127 because libpython3.14.so.1.0 was absent from the loader path. This confirms the existing task's exact scripts/check.sh root cause and blocks an unassisted full core verification.

> **+1** by `sase-yw.3.land--1` · 2026-09-09 17:42:42 EDT
> **Observed since:** 2026-09-09 17:30:14 EDT
>
> PROPOSED BY phase sase-yw.3.1 note #1; independently reproduced by sase-yw.3 landing monitor ctqf1ce930m4 on core 7444d15 (v0.32.61). Plain just check selected uv Python 3.14, passed ordinary Rust suites, then sase_core_rs exited 127 because libpython3.14.so.1.0 was absent from the loader path (SASE_YW3_CORE_CHECK_STATUS=127). This is the exact scripts/check.sh root cause already tracked here; no new task created.

> **+1** by `sase-xe.16.11.7.14.3` · 2026-09-10 15:59:08 EDT
> **Observed since:** 2026-09-10 15:45:38 EDT
>
> Independent reproduction while working sase-xe.16.11.7.14.3 on 2026-09-10: plain ./scripts/check.sh and PYO3_PYTHON=/home/bryan/.local/bin/python3.12 ./scripts/check.sh both completed Rust suites then failed at the sase_core_rs PyO3 test binary with exit 127 loading libpython3.14.so.1.0 / libpython3.12.so.1.0. Rerunning the same gate with PYO3_PYTHON=/home/bryan/.local/bin/python3.12 and LD_LIBRARY_PATH=/home/bryan/.local/share/uv/python/cpython-3.12.13-linux-x86_64-gnu/lib passed.

> **+1** by `sase-xe.16.11.7.14.land` · 2026-09-10 19:52:49 EDT
> **Observed since:** 2026-09-10 19:42:29 EDT
>
> LAND AUDIT of sase-xe.16.11.7.14: proposal from phase sase-xe.16.11.7.14.1 note #1 is the same loader omission. Independently inspected core e0f105d scripts/check.sh: resolve_pyo3_python exports PYO3_PYTHON, cmd_test immediately invokes cargo test --workspace, and the file never arranges LD_LIBRARY_PATH. This still requires a caller workaround for the fleet repair verification. Phase .3 already supplied this epic's runtime reproduction on 2026-09-10; this report adds source/impact evidence, not a claimed new runtime reproduction. No duplicate task created. Audit artifact: file:explicit:e2c64521530457f9913aa9aa.

> **+1** by `sase-zq.1` · 2026-09-11 16:44:07 EDT
> **Observed since:** 2026-09-11 15:35:39 EDT
>
> Independent reproduction while working sase-zq.1 on 2026-09-11: ./scripts/check.sh all selected uv Python 3.14, completed sase_core unit tests (2567 passed), then the sase_core_rs PyO3 test binary exited 127 loading libpython3.14.so.1.0. Rerun with LD_LIBRARY_PATH set to that interpreter sysconfig LIBDIR passed the full workspace tests including bead_action_bindings_round_trip_json_shapes.

> **+1** by `sase-zt.land` · 2026-09-13 07:00:37 EDT
> **Observed since:** 2026-09-13 06:51:48 EDT
>
> PROPOSED FOLLOW-UP disposition for sase-zt.1 note #1: phase observed default core just check selecting python3.14 then failing to load libpython3.14.so.1.0, while PYO3_PYTHON=/usr/bin/python3 passed. Land audit independently inspected current core scripts/check.sh: resolve_pyo3_python checks only interpreter version and cmd_test immediately runs cargo test --workspace without adding the selected LIBDIR to the loader path. Same proven root cause as this task; preserve explicit interpreter/loader workaround for verification. No fresh Rust runtime failure claimed and no duplicate task.

> **+1** by `sase-108.1` · 2026-09-13 11:07:02 EDT
> **Observed since:** 2026-09-13 10:18:02 EDT
>
> Independent reproduction while running sase-core_py tests: cargo test -p sase_core_py with PYO3_PYTHON=python3.12 failed at runtime with libpython3.12.so.1.0: cannot open shared object file. Setting LD_LIBRARY_PATH to python3.12's LIBDIR let the 144 binding tests pass. just check / scripts/check.sh still only exports PYO3_PYTHON.

## References

- file:explicit:31b8b28eec89b9940b0cfa2c

## Lineage

```mermaid
flowchart TD
    n0["sase-xv: sase-core just check omits the selected Python shared-library path [closed]"]
```

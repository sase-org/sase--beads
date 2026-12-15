# Bead: sase-ee — Preserve run\_silent failure logs when its temp file disappears

[Bead Pages](../README.md) / sase-ee

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.s5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.s5.md) · **Size:** small
**Created:** 2026-08-02 13:06:17 EDT · **Closed:** 2026-08-05 15:27:20 EDT

## Description

During this implementation's required just check, the final test step failed and tools/run_silent printed only: '✗ test' followed by 'cat: /tmp/tmp.Z9WBE0z21B: No such file or directory', then exited with code 1. That lost the underlying pytest failure output and forced manual recovery through .pytest_cache. A simple smoke run, tools/run_silent 'intentional failure smoke' sh -c 'printf ...; exit 7', preserves stdout/stderr, so the likely issue is that the full pytest run or temp cleanup can remove run_silent's /tmp capture file before the failure branch cats it. Scope: make tools/run_silent preserve captured failure output robustly, for example by keeping an open fd or using a protected temp directory, and add regression coverage for the disappearing-temp-file case.

## +1 Evidence

> **+1** by `s4` · 2026-08-02 13:46:42 EDT
>
> Reproduced during the required verification for the Statistics-tab removal work: after a long SASE_PYTEST_WORKERS=1 just check, the final test step printed only '✗ test' and 'cat: /tmp/tmp.iJN1pt8dbF: No such file or directory', losing the underlying pytest output. Direct recovery through pytest --lf and focused current-node reruns passed, so the run_silent temp capture loss again hid the actionable failure.

## Lineage

```mermaid
flowchart TD
    n0["sase-ee: Preserve run_silent failure logs when its temp file disappears [closed]"]
```

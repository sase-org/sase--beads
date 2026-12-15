# Bead: sase-fo — just test-slow deterministically fails via temp-leak guard due to uv\_tool harness lock files

[Bead Pages](../README.md) / sase-fo

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** · untyped
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.tm](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.tm.md) · **Size:** small
**Created:** 2026-08-05 19:40:14 EDT · **Closed:** 2026-08-05 23:22:05 EDT

## Description

tests/uv_tool/test_real_uv_harness.py leaves two uv-setuptools-*.lock files behind in the pytest scratch TMPDIR root on every run. tests/_tmp_leak_guard.py's session-finish check (finish_tmp_leak_guard) treats any unrecognized new entry under the watched temp root as a leak and flips the pytest exit status to TESTS_FAILED, so 'just test-slow' exits 1 every time even though all of its tests pass. Reproduced twice in a row at commit 4330fd0d5 plus the test_suite_tier0 plan's changes: '10 passed, 2 skipped' followed immediately by 'recipe test-slow failed on line 338 with exit code 1', with the leak report naming 'uv-setuptools-<hash>.lock' both times. This matters now because sase/repos/plans/202608/test_suite_tier0.md just added a 'Run slow tests' / 'just test-slow' step to the CI perf-floors job (with if: always()), so this failure will now surface on every CI run once that plan lands. Fix options: make tests/uv_tool/test_real_uv_harness.py route uv's lock file through an explicit scratch dir so it lands under a location the guard already ignores or under tmp_path, or add 'uv-setuptools-*.lock' to tests/_tmp_leak_guard.py's FOREIGN_ENTRY_PATTERNS if this is legitimate third-party (uv) scratch rather than a real leak from sase's own code.

## Notes

[2026-08-06T03:22:05Z · sase-fq.land] Fixed on master by epic sase-fq, phase sase-fq.4, commit 6ee11e5e9 'fix(tests): stop real-uv harness leaking lock files into watched temp root'. This bead offered two options; the epic took the correct one. The uv_env fixture in tests/uv_tool/test_real_uv_harness.py now creates its own tmp_path/tmp directory and sets TMPDIR to it in the child environment, so real uv subprocesses can no longer write uv-setuptools-*.lock into the managed SASE temp root. The alternative -- adding 'uv-setuptools-*.lock' to FOREIGN_ENTRY_PATTERNS in tests/_tmp_leak_guard.py -- was deliberately not taken, and that guard is unchanged, so it still reports genuine leaks. Verified: 'just test-slow' finishes clean (10 passed, 2 skipped, no 'system temp leakage' section), and the CI perf-floors job, which runs 'just test-slow' as of 9672c5602, is green on master at 1da5a3e27.

## Lineage

```mermaid
flowchart TD
    n0["sase-fo: just test-slow deterministically fails via temp-leak guard due to uv_tool harness lock files [closed]"]
```

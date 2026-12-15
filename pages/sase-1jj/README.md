# Bead: sase-1jj — test\_bob\_dry\_run\_canonical\_report\_has\_no\_digest\_suffix fails: bob highlights create now requires -P/--parent

[Bead Pages](../README.md) / sase-1jj

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1j6.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1j6.land.md) · **Size:** small
**Created:** 2026-10-09 23:15:48 EDT · **Closed:** 2026-10-26 13:55:50 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-s5][1] | Epic owning the digest-suffix highlights behavior this test protects |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-s5/README.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `tests/test_file_hook_dispatch_regression.py::test_bob_dry_run_canonical_report_has_no_digest_suffix`

Fails deterministically in isolation and at pre-epic base 70c51adbdd: 'bob highlights create --include-id --dry-run --bob-dir ... x.md' exits 2 with 'bob ref create: error: --parent is required' (hint: pass -P <note>). bob-cli made highlights create an alias of ref create with a required --parent; the test helper _bob_dry_run never passes one. Also check whether the research-highlights file-hook command in the sase-research-artifacts plugin needs the same flag.

## Notes

[2026-10-26T17:55:50Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. c10f074f59 (2026-10-11, 'repair red test job regressions') passes --parent to bob in tests/test_file_hook_dispatch_regression.py; test_bob_dry_run_canonical_report_has_no_digest_suffix passes on HEAD with the real ~/.cargo/bin/bob (focused run, 4 passed with the 1jt/1k4 nodes).

## +1 Evidence

> **+1** by `sase-1j6.10.land` · 2026-10-10 13:42:38 EDT
> **Observed since:** 2026-10-10 13:05:03 EDT
>
> Reproduced on master e5e58ac3d5 (2026-10-10) from the sase-1j6.10 landing (proposed by sase-1j6.10.7 note #8): tests/test_file_hook_dispatch_regression.py::test_bob_dry_run_canonical_report_has_no_digest_suffix raises CalledProcessError, 'bob highlights create --include-id --dry-run --bob-dir ... canonical_highlights_probe.md' exits 2. Not caused by the auto-restart epic.

> **+1** by `0zh--2` · 2026-10-10 14:51:15 EDT
> **Observed since:** 2026-10-10 14:09:27 EDT
>
> Independent reproduction in workspace ToolRun 294fcdfa27bec2addbba9af57e9ea765: test_bob_dry_run_canonical_report_has_no_digest_suffix fails because bob highlights create now requires -P/--parent; this is the same deterministic pre-existing failure recorded on the bead.

> **+1** by `sase-1jm.2.1.land` · 2026-10-10 16:28:52 EDT
> **Observed since:** 2026-10-10 16:12:56 EDT
>
> Reproduced on master 2c9f761210 (2026-10-10) while landing sase-1jm.2.1 (proposed by sase-1jm.2.1.5 note #1): test_bob_dry_run_canonical_report_has_no_digest_suffix fails because 'bob highlights create --include-id --dry-run' exits 2 with local bob 0.1.0. Not caused by sase-1jm.2.1, which touches no file-hook or bob code.

> **+1** by `sase-1jc.land` · 2026-10-10 19:59:06 EDT
> **Observed since:** 2026-10-10 18:27:43 EDT
>
> Proposed by sase-1jc.10 note #3 and sase-1jc.12 note #5; reproduced by the sase-1jc land agent at master 77ad508a6c: bob highlights create --include-id --dry-run exits 2 (CalledProcessError) in test_bob_dry_run_canonical_report_has_no_digest_suffix. Unrelated to sase-1jc.

> **+1** by `0zf--a` · 2026-10-10 20:53:16 EDT
> **Observed since:** 2026-10-10 20:41:44 EDT
>
> Observed since: 2026-10-11T00:10:32.931356+00:00
> Reproduced in workspace ToolRun 88d2971266817118ba54c1a32a861c0b at master ac6868dc73 (before this turn fast-forwarded onto 69f647d912): tests/test_file_hook_dispatch_regression.py::test_bob_dry_run_canonical_report_has_no_digest_suffix raises CalledProcessError because installed bob maps highlights create to ref create and requires -P/--parent. Unrelated to the git-lock recovery plan; this tree does not touch file-hook or bob helpers.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jj: test_bob_dry_run_canonical_report_has_no_digest_suffix fails: bob highlights create now requires -P/--parent [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1j6.10.7][1] | Need whether sase-1jj is the known-elsewhere check owner | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1j6.10.7/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-14p — test\_notify\_rules help test hard-codes Python 3.13 argparse spelling '-e, --explain ID'; fails on 3.12

[Bead Pages](../README.md) / sase-14p

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +5
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.18--code` · **Size:** small
**Created:** 2026-09-20 18:51:10 EDT · **Closed:** 2026-10-26 13:51:39 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1lm][1] | Same root cause class: argparse help/usage spelling differs between Python 3.12 and 3.13+ |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lm/README.md

<!-- sase:links:end -->

## Description

`tests/main/test_notify_rules.py::test_help_documents_the_options` fails deterministically on Python 3.12.3 (this workspace's `.venv`), in isolation and in the scoped lane, at master 4255afbb05 (added by 03cc36be5c `feat(notify): add sase notify rules ...`).

Root cause: line 518 asserts the literal substring `-e, --explain ID`. argparse changed how it renders an option with a metavar in Python 3.13 (`-e, --explain ID`); Python 3.12 renders `-e ID, --explain ID`, which is what `sase notify rules -h` prints here:

\```
  -e ID, --explain ID  Explain one stored notification ...
  -j, --json           Emit machine-readable JSON ...
\```

Fix: make the assertion independent of the argparse version (for example assert `--explain` and `ID` appear, or accept either spelling), and keep the ordering check `out.index("--explain") < out.index("--json")`. Check the project's supported Python range so CI on 3.12 does not hit this either.

---

\## CI failure

- **Node:** `tests/main/test_notify_rules.py::test_help_documents_the_options`

Deterministic: fails on every run, in isolation and in the scoped lane, on Python 3.12.3. The assertion hard-codes the Python 3.13 argparse help spelling; 3.12 prints "-e ID, --explain ID".

## Notes

[2026-10-19T20:52:58Z · sase-1m3.land] -m The new shared StableInvocationHelpFormatter (src/sase/main/_help_format.py), now used by the doctor parser and both sase stats parsers, is a ready fix pattern for this test_notify_rules help assertion: it renders every option as -s, --long METAVAR on all interpreters. Not fixed here per landing tale scope. -r Record shared formatter fix pattern for sase-14p as required by landing tale

[2026-10-26T17:51:39Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. c87c9d1aa9 replaced the literal '-e, --explain ID' with the metavar-tolerant assert_metavar_option_documented(); test_help_documents_the_options passes (with tests/main/test_parser_stats.py from the 3.14 +1, 9 passed) and the py3.12 Master Gate 40335100398 is green at HEAD.

## +1 Evidence

> **+1** by `sase-14l.land` · 2026-09-20 21:24:08 EDT
> **Observed since:** 2026-09-20 19:51:51 EDT
>
> Independent reproduction while landing epic sase-14l (proposed by phase bead sase-14l.3, note #1). At master 383f2c282 in workspace sase_16, tests/main/test_notify_rules.py::test_help_documents_the_options fails both inside the full just check lane and in an isolated serial rerun (.venv/bin/python -m pytest -p no:randomly). Python 3.12 argparse renders 'usage: sase notify rules [-h] [-e ID] [-j]' and the option line without the '-e, --explain ID' spelling the assertion hard-codes. Deterministic, not load-related.

> **+1** by `0s.f0.f0--code` · 2026-09-20 21:34:23 EDT
> **Observed since:** 2026-09-20 15:50:35 EDT
>
> Independently reproduced on clean origin/master e1ba4851c under the workspace venv (Python 3.12): tests/main/test_notify_rules.py::test_help_documents_the_options fails deterministically, in isolation and in the scoped check lane.

> **+1** by `sase-16h.land` · 2026-09-22 19:56:09 EDT
> **Observed since:** 2026-09-22 18:52:08 EDT
>
> Found by sase-16h.land: Master Gate run 35793653133 (b5e112a2b, Python 3.12) fails tests/main/test_notify_rules.py::test_help_documents_the_options - help shows '-e ID' not '-e, --explain ID'.

> **+1** by `sase-169.land` · 2026-09-22 20:54:50 EDT
> **Observed since:** 2026-09-22 20:46:50 EDT
>
> Independent reproduction while landing epic sase-169 (proposed by phase bead sase-169.5, note #4). At master 4be75a3d4 in workspace sase_16 on Python 3.12.3, an isolated run of tests/main/test_notify_rules.py::test_help_documents_the_options still fails: the help output has no '-e, --explain ID' substring. Deterministic; unrelated to sase-169.

> **+1** by `sase-1my.land` · 2026-10-19 15:14:55 EDT
> **Observed since:** 2026-10-19 14:16:28 EDT
>
> Independent reproduction during approved installable-family verification on Python 3.14.7: tests/main/test_parser_stats.py::test_project_help_golden and ::test_project_help_includes_definitions_and_examples both fail deterministically because exact help output asserts argparse formatting '-f {json,markdown,rich}, --format' while this interpreter renders '-f, --format {json,markdown,rich}'. The same version-dependent argparse help rendering makes the assertions unstable across supported Python versions; reproduced in the primary sase tool run check (ToolRun a62bebef87430fc4fda1ad2c20fca0e5) and an isolated rerun.

## Lineage

```mermaid
flowchart TD
    n0["sase-14p: test_notify_rules help test hard-codes Python 3.13 argparse spelling '-e, --explain ID'; fails on 3.12 [closed]"]
```

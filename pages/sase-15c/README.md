# Bead: sase-15c — just check fails at lint (mypy): prebuild \_run\_command lacks DevCommandRunner on\_output

[Bead Pages](../README.md) / sase-15c

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0on--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0on.md) · **Size:** small
**Created:** 2026-09-21 12:10:54 EDT · **Closed:** 2026-10-26 13:51:56 EDT

## Description

\## CI failure

- **Node:** `lint (mypy): src/sase/dev_update/prebuild.py:134,162`

`just check` (via `sase tool run check`) fails deterministically at `lint (mypy)` with two `[arg-type]` errors in `src/sase/dev_update/prebuild.py`: `produce_prebuild` (line 134) and `consume_prebuild` (line 162) receive `_run_command`, whose signature lacks the `on_output` keyword that the expected `DevCommandRunner` protocol declares. fmt, keep-sorted, and ruff all pass; the failure is in a file unrelated to current bead-read work (unmodified in the working tree).

Why not a flake: mypy is deterministic; the error reproduces on an unmodified file (confirmed the working tree has no changes to `src/sase/dev_update/`), so it fails identically on every run at this SHA.

Fix direction: thread the optional `on_output: Callable[[str, str], None] | None = ...` parameter through `_run_command` (or adapt the two call sites to wrap it), matching the `DevCommandRunner` protocol.

---

\## CI failure

- **Node:** `lint (mypy): src/sase/dev_update/prebuild.py`

Deterministic mypy [arg-type] error on an unmodified file; reproduces identically on every run at this SHA, so it cannot be a flake.

## Notes

[2026-10-26T17:51:56Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. src/sase/dev_update/prebuild.py:183 _run_command now accepts on_output: OutputSink | None, matching DevCommandRunner; mypy/lint is green in Master Gate 40335100398 at HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-15c: just check fails at lint (mypy): prebuild _run_command lacks DevCommandRunner on_output [closed]"]
```

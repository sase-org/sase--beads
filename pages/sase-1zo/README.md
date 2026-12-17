# Bead: sase-1zo — About 44 src atomic writers still use fixed or PID-only temp names (FIXED\_TMP\_BACKLOG long tail of sase-1yj)

[Bead Pages](../README.md) / sase-1zo

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1zk.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1zk.land/README.md) · **Size:** large
**Created:** 2026-12-16 21:46:16 EST

## Description

\## Bug

- **Location:** `tools/check_shared_utilities FIXED_TMP_BACKLOG (44 src/sase writers in 41 files)`

Epic sase-1zk phase 8 (e70e3e9335, e56a25d632) hardened `sase.core.atomic_json` (unique
`tempfile.mkstemp` temps, fsync, `os.replace`, best-effort parent fsync). It moved the four writers
named by sase-1yj onto it: `sdd/_store_records.py`, `workflows/commit/checkpoint.py`,
`finalizers/declaration_store.py`, and `file_hooks/runner.py`. Their stress tests (600 process plus
1,200 thread saves per writer) are clean.

The reviewer chose `yj_writer_scope = four_writers`, so the long tail is still on copied helpers
with fixed or PID-only temp names. `tools/check_shared_utilities` freezes it in `FIXED_TMP_BACKLOG`:
60 entries in 56 files, 44 under `src/sase/` (for example `bead/claims.py`, `plugins/cache.py`,
`updates/cache.py`, `tmux_agent/cache.py`, `monitor/supervisor_bootstrap.py`,
`procs/supervisor_bootstrap.py`, `sdd/_artifact_link_outbox_io.py`, `finalizers/plan.py`,
`finalizers/artifacts.py`, `dispatch/credentials.py`). The other 16 are in tests and tools.
Concurrent writers of any one target can collide on the temp (FileNotFoundError or a lost save),
which is the same failure sase-1yj measured at 44–60% under stress for the four fixed writers.

Repro: `.venv/bin/python tools/check_shared_utilities` passes only because of the backlog. Delete
any one backlog entry and it fails naming the copied writer.


Silent loss or spurious write failures for any long-tail writer that sees concurrent writers
(caches, claims, supervisor bootstrap markers, artifact-link outbox). Migrate each onto
`sase.core.atomic_json.write_text_atomic` / `write_json_value_atomic`, keep each caller's
raise-versus-warn contract, and shrink `FIXED_TMP_BACKLOG` toward empty (the lint already fails on
stale entries). Likely large enough to plan as an epic in batches by subsystem.

## Lineage

```mermaid
flowchart TD
    n0["sase-1zo: About 44 src atomic writers still use fixed or PID-only temp names (FIXED_TMP_BACKLOG long tail of sase-1yj) [open]"]
```

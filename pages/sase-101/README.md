# Bead: sase-101 — Retire agents\_index\_full\_history

[Bead Pages](../README.md) / sase-101

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚑ flag · **Flag:** ⚑ `agents_index_full_history`
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-zu.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-zu.4/README.md) · **Size:** small
**Created:** 2026-09-12 16:56:23 EDT · **Closed:** 2026-09-13 15:32:43 EDT

## Flag

- **Key:** `agents_index_full_history`
- **Remove by date:** `2026-12-11`
- **Remove by release:** `v0.19.0`
- **Due states:** `live`, `soon`, `due`

## Description

TUI full-history agent loads read through the persistent artifact index before falling back to the source artifact scan.

---

\## Feature flag `agents_index_full_history` · beta

- **On:** TUI full-history agent loads query the persistent artifact index with the compiled candidate filter before decoding records.
- **Off:** TUI full-history agent loads keep using the authoritative source artifact scan.

**Remove when:** The load-tiering epic has landed parity coverage for index-backed full history and the source-scan branch is no longer needed as a beta fallback.

Removal deletes the **Off** branch and makes the **On** branch unconditional.

## Notes

[2026-09-13T19:32:43Z · sase-zu.8.5--1] Closed by sase-zu.8.5 acceptance. agents_index_full_history has no flag definition, registry entry, schema key or executable branch (grep over src/tests/tools/Justfile is empty); TUI full-history loads always read the revalidating artifact index and fall back to source scan only for missing/busy/failed index. Evidence on sase-core pin 23f19f0: production full-history oracle discovers post-build artifacts, drops deleted ones and claims complete_history only after Rust source reconcile; 13k synthetic production full history 0 missing / 0 extra; athena real archive production full history p50 2988.8 ms vs source scan 10866.4 ms (3.64x), 10-refresh session 12.6x with one full-history read. Published in docs/perf_runbook.md.

## Lineage

```mermaid
flowchart TD
    n0["sase-101: Retire agents_index_full_history [closed]"]
```

# Bead: sase-28r — Listing or adding artifact links takes about a minute because event rows are merged one at a time

[Bead Pages](../README.md) / sase-28r

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** medium
**Created:** 2026-12-29 23:30:39 EST

## Description

Root cause: `_merge_event_rows` in `src/sase/sdd/_artifact_link_store_rows.py` adds event rows one at a time. Each `upsert_artifact_link_rows` call copies every row so far, converts them all for the Rust binding `artifact_link_upsert_row`, and converts them all back. The cost grows with the square of the row count.

Profile in fleet on apollo, 2026-12-30, sase 0.20.0+90.g480a411cc: 1,228 upserts took 51 s of a 57 s run, 48 s of it inside the binding. Reading and reducing the events took about 2.4 s.

It is not specific to renamed projects: `dev` takes 50 s for 1,919 rows. Each `sase artifact link add` in fleet took 74 to 86 s, which is probably the same loop.

Wanted: merge all event rows in one call, for example a core binding that takes the base rows and a list of incoming rows. The result must match the one-at-a-time merge, including `uses` for prompt-ref rows. Add a test that compares both on a mixed set of rows.

---

\## Bug

- **Location:** `src/sase/sdd/_artifact_link_store_rows.py _merge_event_rows`

Run 'time sase artifact link list --source store -j -l 0' in a project with more than a thousand links, such as dev or fleet. It uses about 50 seconds of CPU.

Every store listing and every link add is slow, and it gets worse as links accumulate.

## Lineage

```mermaid
flowchart TD
    n0["sase-28r: Listing or adding artifact links takes about a minute because event rows are merged one at a time [open]"]
```

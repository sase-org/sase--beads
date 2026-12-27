# Bead: sase-25x — test\_open\_mounts\_the\_archive\_column\_without\_a\_flag times out on the first archive rows

[Bead Pages](../README.md) / sase-25x

**Status:** ○ open · **Type:** ◆ task · **Task type:** ≈ flake
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-25o.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-25o.1.land/README.md) · **Size:** large
**Created:** 2026-12-27 14:21:54 EST

## Description

Trace first-open row delivery to #archive-list under load. The test opens the archive with a fixed ModelCorpus, then waits 10 seconds for u.m@t00 before any navigation or Today-banner expansion. Inspect the request, response, and render sequence before choosing a fix. The research swarm change touched docs, skill examples and a different test at this stage.

---

\## Flake report

- **Test:** `tests/ace/tui/test_agent_archive_column_app.py::test_open_mounts_the_archive_column_without_a_flag`
- **Repro:** `sase tool run check (automatically escalated scoped test lane, run 095984307900c093129146eac4bcd5f2)`

Proposed by sase-25o.1.3. One failure in one broad run with 72,051 other tests passing. _wait_for_rows hit the 10 s timeout. Zero failures in four file reruns on that tree and three on its clean base. I confirmed the node passed twice serially on master 314a642d83. No serial reproduction so far.

## Lineage

```mermaid
flowchart TD
    n0["sase-25x: test_open_mounts_the_archive_column_without_a_flag times out on the first archive rows [open]"]
```

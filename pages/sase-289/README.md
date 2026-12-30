# Bead: sase-289 — sase repo init --check says a project is initialized when its store record lacks a configured sidecar

[Bead Pages](../README.md) / sase-289

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.fleet-4p--2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.fleet-4p.md) · **Size:** small
**Created:** 2026-12-29 19:08:25 EST

## Description

On athena, fleet's `.sase/sdd-store.json` lists agents, attachments-private, beads and plans, but not `research`. The project config declares `research`, and the primary clone `sase/repos/research` exists and is current. `sase repo init --check` still reports "SASE is initialized. No init subcommands need to run."

Cause: `src/sase/main/_repo_init_sidecar_planning.py` sets `needs_connection = not clone_exists and spec.role not in recorded_roles`. An existing clone is enough to skip the role, so a clone without a record entry is never reported or repaired.

Desired: report a configured sidecar whose clone exists but which the store record does not list, and have `sase repo init` add the entry. `sase doctor` should probably report it as well.

Found while working on bead fleet-4p. That bead repairs athena's record by hand if Bryan approves its gate.

---

\## Bug

- **Location:** `src/sase/main/_repo_init_sidecar_planning.py (needs_connection)`

Remove one configured document role from a primary's .sase/sdd-store.json while keeping its sase/repos/<role> clone, then run sase repo init --check. It exits 0 and reports nothing to do.

Everything that reads roles from the store record skips that sidecar: the hourly artifact link job, the link store and adopt-project. On athena, fleet's research links have never been read or published.

## Lineage

```mermaid
flowchart TD
    n0["sase-289: sase repo init --check says a project is initialized when its store record lacks a configured sidecar [open]"]
```

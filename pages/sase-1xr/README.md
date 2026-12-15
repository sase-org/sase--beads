# Bead: sase-1xr — Some attachment paths use the current directory's project for another project's bead

[Bead Pages](../README.md) / sase-1xr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:57:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1j7][1] | Other attachment paths that still take the project from the current directory. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1j7/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/bead/attachments/fetch.py::_build_fetch_context, upload role config, secret_scan._narrow_note_descriptors, promote_local_only`

By code reading: cold reads of another project bead look only in the current checkout stores; role_disabled and _configured_remote_for_role read the current checkout config; _narrow_note_descriptors edits the current project notes; and sase bead attachment push <other-project-id> calls promote_local_only, which scans the current project beads.

Cross-project reads stay unavailable, and the push case can copy local-only bytes of one project into the private store of another.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xr: Some attachment paths use the current directory's project for another project's bead [ready]"]
```

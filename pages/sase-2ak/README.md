# Bead: sase-2ak — sase bead attachment path refuses files that are on this machine but not uploaded yet

[Bead Pages](../README.md) / sase-2ak

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-2ab--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-2ab.md) · **Size:** small
**Created:** 2027-01-01 02:44:06 EST

## Description

`_handle_bead_attachment_path` in `src/sase/bead/cli_attachment.py` carries its own copy of the availability check. It accepts `cached`, and `blocked` when the local object verifies, but exits 1 for `pending_upload`, `local_only` and `origin_only` even when the verified bytes are on this machine. The error then says there is "no local object", which is false.

Root cause: the duplicated check. The shared resolver in `src/sase/bead/attachment_resolve.py` (`open_attachment`) already accepts every state in `LOCAL_BYTES_STATES` once the local object verifies, and builds an error with the right badge and hint.

Fix: have `path` use `open_attachment` inside its existing `fetch_context(mode="force")`. Keep the `fetch_project_key_error` line and the exit codes, and keep refusing `purged` and `corrupt`. `path` should then print the view path for a local file whose upload is still pending.

---

\## Bug

- **Location:** `src/sase/bead/cli_attachment.py:_handle_bead_attachment_path`

Attach a file to a bead while its shared store cannot be reached, so the upload stays queued or local-only. Run sase bead attachment path <id> <name> on the same machine: it exits 1 with 'no local object' although the verified object is in the local store. Found by reading the code; the state check there accepts only cached and blocked.

Agents and scripts cannot get the path of an attachment they just added until its upload finishes, while the TUI and pager open the same file.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ak: sase bead attachment path refuses files that are on this machine but not uploaded yet [open]"]
```

# Bead: sase-1xq — CLI bead attachments that are all public never upload when a public store is reachable

[Bead Pages](../README.md) / sase-1xq

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1xe.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1xe.land.md) · **Size:** medium
**Created:** 2026-12-12 20:57:24 EST

## Description

\## Bug

- **Location:** `src/sase/bead/cli_attach.py, cli_crud_lifecycle.py, cli_crud_update.py, cli_crud_evidence.py`

pre_write_upload returns placement "public", but these callers queue only ("git", "large", "mixed", "public_pending"). The TUI set _QUEUEABLE_PLACEMENTS does include "public". The phase worker ran sase bead note -W -y and found both the public remote and the outbox empty, with no warning.

Public attachment bytes silently stay on one machine. The fix turns on irreversible publication from the CLI, so the owner should confirm it first.

## Lineage

```mermaid
flowchart TD
    n0["sase-1xq: CLI bead attachments that are all public never upload when a public store is reachable [ready]"]
```

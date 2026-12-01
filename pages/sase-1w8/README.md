# Bead: sase-1w8 — Fill composer placeholders without launching

[Bead Pages](../README.md) / sase-1w8

**Status:** ◐ in_progress · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.land`
**Created:** 2026-12-01 17:10:29 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

## Description

Values typed for raw <placeholder> tags can be written back into the live composer draft without launching agents, either by pressing Ctrl+S in the Prompt Inputs panel or by opening that panel in fill mode from the composer. A partially resolved prompt can then be re-stashed with the ordinary Ctrl+S / gs stash chords.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1w8.1](sase-1w8.1.md) | Defer selected-pane removal until launch acceptance | ✓ closed | medium | 2026-12-01 | 1 | 0 |
| [sase-1w8.2](sase-1w8.2.md) | Retire the submit chooser's Ctrl+S Submit-all alias | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [sase-1w8.3](sase-1w8.3.md) | Prompt Inputs panel apply action, fill mode, and tagged result | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [sase-1w8.4](sase-1w8.4.md) | Write applied values back into the composer from the submit path | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |
| [sase-1w8.5](sase-1w8.5.md) | Composer opener that fills placeholders across the stack | ◐ in_progress | medium | 2026-12-01 | 1 | 0 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1w8: Fill composer placeholders without launching [in_progress]"]
    n1["sase-1w8.1: Defer selected-pane removal until launch acceptance [closed]"]
    n2["sase-1w8.2: Retire the submit chooser's Ctrl+S Submit-all alias [closed]"]
    n3["sase-1w8.3: Prompt Inputs panel apply action, fill mode, and tagged result [in_progress]"]
    n4["sase-1w8.4: Write applied values back into the composer from the submit path [in_progress]"]
    n5["sase-1w8.5: Composer opener that fills placeholders across the stack [in_progress]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.1.md) | [sase-1w8.1](sase-1w8.1.md) | 0 |
| [bbugyi200.athena.sase-1w8.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.2.md) | [sase-1w8.2](sase-1w8.2.md) | 1 |
| [bbugyi200.athena.sase-1w8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.3/README.md) | [sase-1w8.3](sase-1w8.3.md) | 0 |
| [bbugyi200.athena.sase-1w8.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.4/README.md) | [sase-1w8.4](sase-1w8.4.md) | 0 |
| [bbugyi200.athena.sase-1w8.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.5/README.md) | [sase-1w8.5](sase-1w8.5.md) | 0 |
| [bbugyi200.athena.sase-1w8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md) | [sase-1w8](README.md) | 0 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f761d80`](https://github.com/sase-org/sase/commit/f761d80e01a8d7fc7bc97feeb5a911f0d8ce0754) | fix(tui): retire prompt chooser Ctrl+S submit alias | [sase-1w8.2](sase-1w8.2.md) | 2026-12-01 18:03:10 EST |

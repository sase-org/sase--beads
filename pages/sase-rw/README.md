# Bead: sase-rw — just check fails at lint (ruff) F601: duplicate sase\_finalizer key in telemetry catalog

[Bead Pages](../README.md) / sase-rw

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.09o](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.09o.md) · **Size:** small
**Created:** 2026-08-21 11:58:50 EDT · **Closed:** 2026-08-24 13:26:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-n2][1] | Same F601 class: two stacked landings independently inserted one dict key |
| related | [bead:sase-rr.1][2] | sase-rr.1 commit 980bedfea inserted the first sase_finalizer catalog mapping |
| related | [bead:sase-ru.5][3] | sase-ru.5 commit f4fde13df inserted the second sase_finalizer catalog mapping |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-n2/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rr/sase-rr.1.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-ru/sase-ru.5.md

<!-- sase:links:end -->

## Description

\## CI failure

- **Node:** `src/sase/telemetry/catalog.py`

`just check` fails at `lint (ruff)` with F601 (`Dictionary key literal "sase_finalizer" repeated`) on HEAD `f355faa96`. This is a static duplicate dict key, so it fails on every tree that contains both insertions; it is not timing- or order-dependent.

Two closed-phase landings independently added the same catalog mapping:

- `980bedfea` (`sase-rr.1`) inserted `"sase_finalizer": "Finalizers"` into `_PREFIX_TO_SUBSYSTEM` and `"Finalizers"` into `SUBSYSTEM_ORDER`.
- `f4fde13df` (`sase-ru.5`) inserted the same key and the same `SUBSYSTEM_ORDER` label again at the end of each collection.

Python keeps the last dict entry, and both values are identical, so runtime grouping is unchanged. Ruff F601 has no autofix. This project sets `commit_hooks.before: just fix`, and `just fix` runs `ruff check --fix src/ tests/`, so every `sase stitch create` fails until the duplicate key is removed.

`SUBSYSTEM_ORDER` also lists `"Finalizers"` twice (not an F601, but the same double-insert). Delete the later copies from `f4fde13df` and keep the `sase-rr.1` placement.

\### Repro

\```bash
.venv/bin/ruff check src/sase/telemetry/catalog.py
\```

---

\## CI failure

- **Node:** `src/sase/telemetry/catalog.py`

Static duplicate dict key: 980bedfea (sase-rr.1) and f4fde13df (sase-ru.5) both inserted sase_finalizer into _PREFIX_TO_SUBSYSTEM. ruff F601 fails on every checkout of this SHA; just fix has no autofix and blocks every stitch create.

## Notes

[2026-08-21T16:02:30Z · 09o] The duplicate sase_finalizer catalog key and duplicate SUBSYSTEM_ORDER Finalizers label were removed in this workspace so just check / just fix can proceed for resume-commit repository attribution. The surviving entries are the sase-rr.1 placement. Once that tree lands, this bead can close without further code change.

## +1 Evidence

> **+1** by `09q` · 2026-08-21 12:23:32 EDT
> **Observed since:** 2026-08-21 12:00:43 EDT
>
> Independent reproduction on 2026-08-21 in workspace implementing separate_agent_bead_wait_counts: just check failed at lint (ruff) F601 Dictionary key literal "sase_finalizer" repeated at src/sase/telemetry/catalog.py:25. git blame shows 980bedfea (line 17) and f4fde13df (line 25) both inserted the same mapping; SUBSYSTEM_ORDER also lists Finalizers twice. Confirmed with .venv/bin/ruff check src/sase/telemetry/catalog.py. Static duplicate, not a flake. This wait-count change does not touch catalog.py.

> **+1** by `09r` · 2026-08-21 12:38:45 EDT
> **Observed since:** 2026-08-21 12:09:06 EDT
>
> Independent reproduction while implementing simple_artifact_ref_expansion: just check failed at lint (ruff) F601 Dictionary key literal "sase_finalizer" repeated at src/sase/telemetry/catalog.py:25. git blame shows 980bedfea (line 17) and f4fde13df (line 25). Confirmed with .venv/bin/ruff check src/sase/telemetry/catalog.py. This artifact-ref expansion work does not touch catalog.py. Static duplicate, not a flake.

## Lineage

```mermaid
flowchart TD
    n0["sase-rw: just check fails at lint (ruff) F601: duplicate sase_finalizer key in telemetry catalog [closed]"]
```

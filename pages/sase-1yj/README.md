# Bead: sase-1yj — Concurrent writers lose files because copied atomic-write helpers share temp names

[Bead Pages](../README.md) / sase-1yj

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:41:42 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-kg][1] | Canceled August task to route agent marker writes through one atomic-replace helper; this bead covers the same writers but starts from temp-name collisions |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kg/README.md

<!-- sase:links:end -->

## Description

sase has many private copies of "write a temp file, then rename it over the target", although `core/atomic_json.py` already does this. The report counts 41 writers in 34 files, plus 18-19 directory-fsync helpers. The copies disagree on temp naming, on fsync, and on whether fsync errors propagate.

The worst ones pick a temp name that two writers can share, so one writer renames or deletes the other's file. Start with these four:

- One fixed name: `src/sase/sdd/_store_records.py` (`_write_sdd_store_record`) and `src/sase/workflows/commit/checkpoint.py` (`checkpoint_save`).
- Process ID only, so two threads collide: `src/sase/finalizers/declaration_store.py` (`write_text_atomic`) and `src/sase/file_hooks/runner.py` (`_atomic_write_json`).

Then move the rest onto one shared writer and one directory-fsync helper in a small stdlib-only module under `src/sase/core/`. Keep deliberate differences, such as writers that must propagate an fsync error.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Bug

- **Location:** `src/sase/sdd/_store_records.py, src/sase/workflows/commit/checkpoint.py, src/sase/finalizers/declaration_store.py, src/sase/file_hooks/runner.py`

Reproduced on 534c897997 (+ the path-containment cleanup) with throwaway directories:

- `write_sdd_store_record`, 2 processes x 300 writes to one record: 278 of 600 raised FileNotFoundError.
- `checkpoint_save`, 2 processes x 300 saves to one path: 265 of 600 returned None (86 in another run). The save is lost with only a warning.
- `declaration_store.write_json_atomic`, 4 threads x 300 writes to one path: 580 of 1200 raised FileNotFoundError.
- `file_hooks.runner._atomic_write_json`, same test: 722 of 1200 raised FileNotFoundError.

These are stress loops. How often real callers overlap was not measured.


Two writers to the same file can raise FileNotFoundError or drop a write. Affected files include SDD store records, commit checkpoints, finalizer declarations, and file-hook batches.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1yj: Concurrent writers lose files because copied atomic-write helpers share temp names [ready]"]
```

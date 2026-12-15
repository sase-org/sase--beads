# Bead: sase-1yt — tmp-leak guard flags bob-sase-\* scratch from a concurrent bob-sase packaging run

[Bead Pages](../README.md) / sase-1yt

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ms--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ms.md) · **Size:** small
**Created:** 2026-12-14 22:53:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-g6][1] | Same false-positive class: fixed by allowlisting chezmoi-deploy-locks in FOREIGN_ENTRY_PATTERNS |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-g6/README.md

<!-- sase:links:end -->

## Description

`sase tool run check` (run `ed1e9a94bf178fb4d9517786a77b6ed5`, 2026-12-14 on athena) ran
the full escalated test lane: 66039 passed, 17 skipped, and the session still failed only
because the system temp leakage guard (`tests/_tmp_leak_guard.py`) reported five new
entries in the shared managed temp root `~/.cache/sase/tmp`:

- `bob-sase-dist.42di` (holds `bob_sase-0.1.0-py3-none-any.whl` and `.tar.gz`)
- `bob-sase-gate` (holds `create.sh`, `gate-descriptor.json`, `gate-request.json`)
- `bob-sase-smoke.yZoi` (holds `home`, `sase-home`, `vault`)
- `bob-sase-venv`, `bob-sase-venv-master` (uv venvs: `bin`, `lib`, `CACHEDIR.TAG`)

Their mtimes (22:45-22:49 EST) fall inside the check window, but nothing in the sase
repo produces a `bob-sase-*` name (`grep -rn bob-sase src tests tools justfile` finds
only an unrelated completion fixture string). They are the build, venv, gate, and smoke
scratch of a concurrent `bob-sase` packaging run from another project on the same host,
the same class of false positive `sase-g6` fixed for `chezmoi-deploy-locks`.

Root cause: `FOREIGN_ENTRY_PATTERNS` in `tests/_tmp_leak_guard.py` has no `bob-sase-*`
entry. Fix: add it with a comment like the existing shared-root entries (or, if the
producer should not write into the sase managed tmp root at all, fix the producer and
explain the choice in the close note). The triggering change (bead prefix mint guard,
`src/sase/bead/*`) touches no temp-dir code.

---

\## Bug

- **Location:** `tests/_tmp_leak_guard.py FOREIGN_ENTRY_PATTERNS`

Run `sase tool run check` (scoped lane escalating to the full suite) while a `bob-sase` dist/venv/gate/smoke run executes on the same host; the session ends with "system temp leakage" listing bob-sase-* entries under ~/.cache/sase/tmp even though every test passed.


Any agent whose check overlaps a bob-sase packaging run gets an UNKNOWN test-stage failure with no real defect, costing a ~25 minute rerun or manual triage.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yt: tmp-leak guard flags bob-sase-* scratch from a concurrent bob-sase packaging run [ready]"]
```

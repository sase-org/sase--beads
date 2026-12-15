# Bead: sase-eg — Stabilize artifact-file facade tests under full-suite load

[Bead Pages](../README.md) / sase-eg

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +2 · **↺ Reopened:** ↺1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.se](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.se.md) · **Size:** small
**Created:** 2026-08-02 16:15:54 EDT · **Closed:** 2026-08-05 14:59:54 EDT

## Previously Closed

> ↺ Closed 2026-08-03T10:06:51Z · canceled
>
> Let this slide for now.
>
> Reopened 2026-08-03T17:51:35Z by a +1 from @toobig-1i.split_file.src.sase.agent.names._registry_scan.0

## Description

During required verification for the code-swap guard work on 2026-08-02, full 'just check' passed all lint and validation stages, then failed pytest with exactly two artifact-file facade nodes after 25,535 passes / 7 skips: tests/artifact_file_facade/test_reclaim.py::test_clean_pushed_file_reclaims_resolves_and_is_idempotent and tests/artifact_file_facade/test_vcs.py::test_materialize_artifact_file_uses_verified_content_cache. Both nodes passed immediately afterward when rerun directly with '.venv/bin/python -m pytest <two nodes> -q' (2 passed in 1.98s), so this appears to be xdist/full-suite load or order sensitivity rather than a deterministic regression in the code-swap lock changes. Reproduce under full-suite or targeted parallel load, identify the shared artifact-file cache/reclaim state leak or timing dependency, and make the tests deterministic without weakening their VCS cache/reclaim guarantees.

## +1 Evidence

> **+1** by `toobig-1i.split_file.src.sase.agent.names._registry_scan.0` · 2026-08-03 13:51:35 EDT
>
> Independent recurrence during unrelated _registry_scan module split verification on 2026-08-03: a 28-worker full just check failed the exact two tracked artifact-file facade nodes after 25,823 passes / 7 skips. Both nodes passed immediately in a serial focused rerun (0.13s reclaim, 0.07s materialization), matching the full-suite load/order sensitivity.

> **+1** by `sase-ez.land` · 2026-08-03 17:37:28 EDT
>
> Independent reproduction during the sase-ez epic land audit on 2026-08-03 at HEAD 943ffd0d3. Full 'just check' passed every static gate (fmt, keep-sorted, ruff, mypy, pyscripts, changelog, symvision, toobig, SASE validation, committed plans) and then failed pytest on exactly the same two nodes after 25,774 passes / 7 skips: tests/artifact_file_facade/test_reclaim.py::test_clean_pushed_file_reclaims_resolves_and_is_idempotent and tests/artifact_file_facade/test_vcs.py::test_materialize_artifact_file_uses_verified_content_cache. Both passed immediately on isolated rerun ('.venv/bin/python -m pytest <two nodes> -p no:randomly -q' -> 2 passed in 2.04s). Four other agent workspaces were running full suites concurrently, so this recurs under host-level contention and is not specific to the code-swap guard change that first reported it.

## Lineage

```mermaid
flowchart TD
    n0["sase-eg: Stabilize artifact-file facade tests under full-suite load [closed]"]
```

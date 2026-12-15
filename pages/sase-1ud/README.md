# Bead: sase-1ud — rust-dev-install replaces sase\_core\_rs non-atomically, so concurrent imports SIGBUS or miss the module

[Bead Pages](../README.md) / sase-1ud

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.3.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tz.3.1.land/README.md) · **Size:** medium
**Created:** 2026-11-20 13:35:24 EST · **Closed:** 2026-12-12 21:47:35 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1xk][1] | Same missing-module window, in the cached-wheel install path that fix left alone. |
| related | [bead:sase-1xu][2] | Regression node for the atomic source-build swap; this flake is the remaining load-sensitive over-wheel window |

_Plus 4 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xk/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1xu/README.md

<!-- sase:links:end -->

## Description

Proposed by phase bead sase-1tz.3.1.2 (swap_repro, epic sase-1tz.3.1) as PROPOSED FOLLOW-UP #4; filed by the sase-1tz.3.1 land agent.

`maturin develop` (used by the Justfile `rust-dev-install*` recipes, which `sase dev update` runs as the reconcile step "Rebuild Rust dev artifacts into the uv-tool venv", `src/sase/dev_update/_plan_reconcile.py:101,112`, and `src/sase/mode_switch/plan.py:273`) deletes the previous `sase_core_rs.abi3.so`, then copies about 60 MB into the final path. A process that imports the binding mid-copy either finds no module (ModuleNotFoundError) or maps a short file and dies of SIGBUS (exit -7). The swap_repro reproducer models this in `tests/dev_update/test_swap_repro_native.py::test_mapping_a_partially_copied_file_sigbuses_past_its_end`.

Field evidence (sase-1tz.3.1.2 notes #2, #3): all 6 SIGBUS exits on athena and apollo in the 7 days before 2026-11-20 started while a writer was live, inside that rebuild step. By contrast, the prebuild consumer (`src/sase/dev_update/prebuild_consumer.py`, `_copy_atomic`) already writes a temp file and renames it.

The swap guards from sase-1tz.3.1.3 and .4 keep scheduler jobs and launches from starting during a swap. Readers that no guard sees, such as ad-hoc CLI invocations and the TUI, still hit the copy window.

Fix: build or copy the extension to a staging path in the same directory and rename it into place, as `_copy_atomic` does. The same applies to the uv-tool variant. Read the `tools.md` reference memory if this touches `tools/`. After install, confirm with `tools/swap_overlap_census --days 7 --tz America/New_York --details` that the sigbus and missing_binding rows stay at 0.

---

\## Bug

- **Location:** `Justfile rust-dev-install / rust-dev-install-uv-tool (maturin develop), invoked by src/sase/dev_update/_plan_reconcile.py:101,112`

tests/dev_update/test_swap_repro_native.py::test_mapping_a_partially_copied_file_sigbuses_past_its_end models it; field: tools/swap_overlap_census on athena/apollo showed 6 SIGBUS exits during the rebuild step (sase-1tz.3.1.2 notes #2-#3).

## Notes

[2026-12-13T02:47:35Z · sase-1xe.land] Phase 2, 46a9b8ebdd: source builds rename the extension into place; 0 failures in 8,005 concurrent imports, against 228 SIGBUS exits in 4,048 before

## Lineage

```mermaid
flowchart TD
    n0["sase-1ud: rust-dev-install replaces sase_core_rs non-atomically, so concurrent imports SIGBUS or miss the module [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cdx][1] | Check high-impact bug evidence, current status, and reproduction before ranking | 2 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |
| read-by | [agent:research.6j.grk][3] | Need full evidence for highest-impact candidate real-bug task beads | 3 |
| read-by | [agent:sase-1xe.2][4] | Root bug bead for this phase | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.2/README.md

<!-- sase:referenced-by:end -->

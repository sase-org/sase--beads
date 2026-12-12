# Bead: sase-1xe.2 — Rust dev install replaces the extension atomically (sase-1ud)

[Bead Pages](../README.md) / [sase-1xe](README.md) / sase-1xe.2

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6j.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6j.plan.md) · **Assignee:** `sase-1xe.2` · **Size:** medium
**Created:** 2026-12-12 10:09:01 EST · **Closed:** 2026-12-12 13:33:04 EST
**Plan:** [202612/ready\_bug\_beads\_sequential\_fix.md](https://github.com/sase-org/sase--plans/blob/main/202612/ready_bug_beads_sequential_fix.md)

## Description

rust_swap: make rust-dev-install build to staging and rename sase_core_rs into place so concurrent importers always see a whole old or new extension (sase-1ud).

## Notes

[2026-12-12T18:32:36Z · sase-1xe.2] TASK RESOLVED: sase-1ud — rust-dev-install and the source-build fallback of rust-install no longer run maturin develop. tools/dev_install_sase_core_rs builds a wheel into a staging directory, copies the extension beside the live one, and renames it into place with the helper the prebuild consumer also uses (src/sase/dev_update/native_swap.py). It rewrites the editable registration only when that is missing or stale, and a temporary .pth keeps the module importable while uv does it. Real 66 MB extension, throwaway venvs, 6 looping importers: the old recipe gave 228 SIGBUS exits in 4,048 imports over 3 installs; the new one gave 0 failures in 8,005 imports over 6 installs, and 0 in 18,633 while replacing a regular wheel with the editable install. The new recipe-level tests in tests/dev_update/test_swap_repro_native.py failed on the unfixed recipe with the same symptoms and pass now. They cover a failed build, a first install, a version bump, and a uv failure. sase tool run check passes (13c7f5e0ed3b, escalated to the full suite).

[2026-12-12T18:32:42Z · sase-1xe.2] FOR THE LANDER: the fix takes effect on a host at the first rust-dev-install run from an updated sase checkout; the update that delivers it already uses the new recipe, because the step runs from the updated checkout. One case stays out of reach: a process started while sase_core_rs was a regular wheel, which has not imported it yet, does not have the checkout on sys.path and can still miss the module when the venv switches to the editable install.

[2026-12-12T18:32:48Z · sase-1xe.2] PROPOSED FOLLOW-UP: the cached-wheel path of rust-install still hides the module during a reinstall — it runs uv pip install --reinstall-package, which uninstalls the old package and then installs the new one. 40 reinstalls under 6 looping importers gave 148 import errors in 1,483 imports (ModuleNotFoundError, missing .so, empty namespace package) and no SIGBUS. It affects just install-venv and rust-install-uv-tool. The plan kept this path out of scope.

[2026-12-12T18:32:54Z · sase-1xe.2] PROPOSED FOLLOW-UP: installing sase-core-rs as an editable requirement (uv pip install -e, or uv tool install with an editable crates/sase_core_py) still replaces the live extension non-atomically — the maturin PEP 660 backend copies it into the source tree as maturin develop does. 3 such installs under 6 looping importers gave 98 SIGBUS exits. The tool receipt on athena does not list the crate as editable, so sase update does not take this path there; other hosts were not checked.

[2026-12-12T18:33:04Z · sase-1xe.2] rust-dev-install and the rust-install source-build fallback now build to staging and rename sase_core_rs into place. Verified with the real 66 MB extension in throwaway venvs under 6 looping importers: 0 failures in 8,005 imports over 6 installs (old recipe: 228 SIGBUS exits in 4,048). Regression tests failed on the unfixed recipe and pass now, covering a failed build, first install, and recipe order. sase tool run check passed (13c7f5e0ed3b, full suite). The production uv-tool install was not touched.

## Dependencies

- **Depends on:** [sase-1xe.1](sase-1xe.1.md) ✓ · ⧖ 2026-12-12
- **Blocks:** [sase-1xe.3](sase-1xe.3.md) ✓ · ⧖ 2026-12-12

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1xe.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.2/README.md) | [sase-1xe.2](sase-1xe.2.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`46a9b8e`](https://github.com/sase-org/sase/commit/46a9b8ebdd79e8d9a042fe6c9aa43f3ba9cd9c30) | fix(rust-install): swap the rebuilt extension in atomically | [sase-1xe.2](sase-1xe.2.md) | 2026-12-12 13:34:30 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1xe.2][1] | Need the phase scope and design file | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1xe.2/README.md

<!-- sase:referenced-by:end -->

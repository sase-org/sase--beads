# Bead: sase-gg.1 — Keep the core extension parent and submodule in sync across sys.modules patches

[Bead Pages](../README.md) / [sase-gg](README.md) / sase-gg.1

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.u6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.u6/README.md) · **Assignee:** `sase-gg.1` · **Size:** medium
**Created:** 2026-08-06 12:26:19 EDT · **Closed:** 2026-08-06 12:38:52 EDT
**Plan:** [202608/ci\_green\_restore.md](https://github.com/sase-org/sase--plans/blob/main/202608/ci_green_restore.md)

## Description

modguard: give the six test modules that swap or evict sys.modules['sase_core_rs'] a shared helper that moves the compiled submodule with its parent package, and pin the re-import invariant with a regression test.

## Notes

[2026-08-06T16:38:31Z · sase-gg.1] PROPOSED FOLLOW-UP: the epic plan (plans:202608/ci_green_restore.md) lists only 6 sys.modules-patching modules for modguard; tests/test_core_facade/ had 8 more with the identical parent-only pattern — worth correcting the plan text so later readers do not treat the list as exhaustive.

[2026-08-06T16:38:52Z · sase-gg.1] Added tests/_rust_extension_module_helpers.py (patch_rust_extension / install_fake_rust_extension / evict_rust_extension) that moves sase_core_rs.sase_core_rs with its parent via monkeypatch, so teardown restores both together. Routed all 14 patch sites through it: the 6 modules named in the plan plus 8 more in tests/test_core_facade/ with the identical parent-only pattern. Added tests/test_rust_extension_module_helpers.py pinning the helper contract (submodule evicted with parent; re-import while patched rebinds; extension still importable after teardown). Verified against the reported failure with a scratch pytest probe: the old setitem/delitem pattern reproduces 'NameError: name sase_core_rs is not defined' from the installed wheel's __init__.py:3, the new helper does not. just install + just check green (all lint gates + scoped tests, exit 0); 328 tests across tests/test_core_facade + the core/agent-scan modules pass both serially and under -n 4 xdist worker splits.

## Dependencies

- **Blocks:** [sase-gg.5](sase-gg.5.md) ✓ · ⧖ 2026-08-06

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-gg.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-gg.1/README.md) | [sase-gg.1](sase-gg.1.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`08f1b28`](https://github.com/sase-org/sase/commit/08f1b28f8477b804e2565db127a41ae8985c2122) | test(core-rust): move the extension submodule with its parent in sys.modules patches | [sase-gg.1](sase-gg.1.md) | 2026-08-06 12:39:55 EDT |

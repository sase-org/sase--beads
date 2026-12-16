# Bead: sase-1yx.2.1.6 — install-dev keeps git, URL, and path plugin sources

[Bead Pages](../README.md) / [sase-1yx.2.1](sase-1yx.2.1.md) / sase-1yx.2.1.6

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1yx.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1yx.2.md) · **Assignee:** `sase-1yx.2.1.6` · **Size:** small
**Created:** 2026-12-15 16:01:37 EST · **Closed:** 2026-12-15 19:29:40 EST
**Plan:** [202612/rails\_reboot\_and\_gate\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202612/rails_reboot_and_gate_fixes.md)

## Description

plugin-sources: dev-e; dev-mode install planning keeps a plugin's explicit git, URL, or path source instead of rewriting it to a bare PyPI requirement.

## Notes

[2026-12-16T00:29:02Z · sase-1yx.2.1.6] REPRO + FIX (dev-e): new tests in tests/sase_install/test_plugin_policy.py plan a uv receipt with a git plugin (git+rev), a URL wheel plugin, and a non-editable directory plugin in dev mode. BEFORE the fix 4 failed: test_dev_keeps_git_url_and_path_plugin_sources (git plugin became to-editable sibling retarget), test_dev_keeps_other_sources_without_siblings (rewritten to a bare PyPI requirement yet labelled keep), test_dev_missing_path_plugin_resolves_durable, test_dev_ephemeral_path_plugin_resolves_sibling; test_pypi_mode_still_moves_other_sources_to_pypi passed (PyPI mode unchanged). AFTER: all pass. Fix in tools/_sase_install_plan.py: dev mode keeps an other (git/URL/path) source as CHANGE_KEEP "kept source" with target kind "other"; a non-editable local path that is missing or ephemeral resolves durably with a warning (mirrors the editable rule, since uv cannot reinstall from it) and an other->PyPI fallback is now to-pypi (consequential) instead of a silent keep/upgrade. Editable/missing rules and PyPI mode unchanged. Also: _sase_install_ui renders the kept source as the target; _sase_install_run dev verify allows a mixed receipt for kept other sources (guarded by tests/sase_install/test_run_dev_agreement.py::test_mixed_mode_with_kept_git_plugin_passes_dev_verify, which fails without that change); --keep-plugin-sources help and INSTALL.md describe the new policy. Twin check: sase update reinstalls via receipt.reconstruct()/build_install (src/sase/dev_update/_plan_reconcile.py), which keeps git/URL/path sources, so no fix there; sase update --to dev (src/sase/mode_switch/plan.py) retargets only catalog-known plugins to editable checkouts by design and keeps other git/URL sources via _index_requirement_for. Verification: tests/sase_install + tests/test_install_remedy.py 202 passed; sase tool run check (run e096df152758b6eabaf528a1b3e6ad91): every fmt/lint stage passed, scoped tests 66322 passed / 2 failed, both known flakes that pass on rerun on this unchanged tree.

[2026-12-16T00:29:10Z · sase-1yx.2.1.6] PROPOSED FOLLOW-UP: [bug] install --with drops an explicit git/URL/path source for a plugin not in the receipt — tools/_sase_install_plan.py build_plan uses a --with entry only for its ==pin; `just install-dev --with git+https://github.com/example/sase-github` (and `just install --with ...`) plans a bare PyPI `--with sase-github`. Fix: when the --with entry itself carries a git/url/editable source, make it the desired requirement (add for a missing plugin, a consequential retarget otherwise) in both modes, with tests.

[2026-12-16T00:29:16Z · sase-1yx.2.1.6] PROPOSED FOLLOW-UP: [flake] two unrelated failures in the loaded scoped just check lane (run e096df152758b6eabaf528a1b3e6ad91, load1 ~25-55), both passing on rerun with the tree unchanged, both already tracked: tests/tool/test_admission_processes.py::test_limit_two_with_four_runs_never_overlaps_more_than_two ("timed out waiting for two waiters") corroborates sase-1vw; tests/dev_update/test_swap_repro_native.py::test_dev_install_over_a_regular_wheel_never_hides_the_module (AttributeError: sase_core_rs has no attribute PAYLOAD) corroborates sase-1xu. No new bead needed.

[2026-12-16T00:29:40Z · sase-1yx.2.1.6] dev-mode install planning keeps git, URL, and durable non-editable path plugin sources (kept source, target kind other); missing/ephemeral local paths resolve durably with a warning; PyPI mode and the editable/missing rules unchanged. Reproduced with 4 failing tests in tests/sase_install/test_plugin_policy.py that now pass; dev verify accepts the resulting mixed receipt (new test fails without that change). tests/sase_install + test_install_remedy: 202 passed. sase tool run check: all fmt/lint stages passed; scoped tests 66322 passed, 2 known flakes (sase-1vw, sase-1xu) that pass on rerun. INSTALL.md and --keep-plugin-sources help updated. DEV-CLOSE: dev-e recorded on sase-1yx.2.

## Dependencies

- **Blocks:** [sase-1yx.2.1.8](sase-1yx.2.1.8.md) ✓ · ⧖ 2026-12-15

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1yx.2.1.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.6/README.md) | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`04155e7`](https://github.com/sase-org/sase/commit/04155e757dd2ede61f68caa4616bb5adfca3d4fb) | fix(install): keep git, URL, and path plugin sources in install-dev planning | [sase-1yx.2.1.6](sase-1yx.2.1.6.md) | 2026-12-15 19:31:29 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6y.cdx][1] | Recheck recurring master-gate failures, recently completed launch and data-protection scopes, and active recovery phase coverage | 1 |
| read-by | [agent:sase-1yx.2.1.5][2] | See sibling phase statuses | 1 |
| read-by | [agent:sase-1yx.2.1.6][3] | Need the phase scope and design file | 1 |
| read-by | [agent:sase-1yx.2.1.land][4] | Need the child scope and notes | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6y.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.5/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.6/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1yx.2.1.land/README.md

<!-- sase:referenced-by:end -->

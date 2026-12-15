# Bead: sase-14u — test\_usage\_config.py: 4 tests assert the shipped claude weekly:claude-fable-5 'always' default that c00964773 removed

[Bead Pages](../README.md) / sase-14u

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +4 · **Post-close +1:** +1 after close
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.0s.f0.f0--code` · **Size:** small
**Created:** 2026-09-20 21:24:11 EDT · **Closed:** 2026-09-22 12:35:22 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-10m][1] | Same test file; that bead covered usage-window key ordering (closed), this one is the removed shipped Fable default |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-10m/README.md

<!-- sase:links:end -->

## Description

Four tests in `tests/llm_provider/test_usage_config.py` fail deterministically on clean
`origin/master` (e1ba4851c) with `KeyError: 'claude'` at
`settings.config["providers"]["claude"]["windows"]["weekly:claude-fable-5"]` (line ~213).

Failing nodes:

- `test_usage_indicator_defaults_and_overrides`
- `test_usage_indicator_real_bundled_default_and_user_override_projection[empty-provider-map-keeps-bundled-exact-window]`
- `test_usage_indicator_real_bundled_default_and_user_override_projection[unrelated-provider-override-keeps-claude-defaults]`
- `test_usage_indicator_real_bundled_default_and_user_override_projection[broader-provider-default-loses-to-exact-window]`

\## Root cause

`c00964773` (`feat(llm-provider): govern Claude Fable usage indicator by generic threshold`)
deliberately removed the shipped `providers.claude.windows."weekly:claude-fable-5": always`
override from `src/sase/default_config.yml` so the generic `indicator.default` threshold
governs that window. The commit added `tests/llm_provider/test_claude_fable_usage_indicator_default.py`
but did not update `test_usage_config.py`, which still asserts the removed shipped entry and
the old projected window order.

\## Fix

Update the stale expectations in `test_usage_config.py` for the new shipped default (Fable is
quiet until it drops below the generic threshold) rather than loosening them. Do not restore
the `always` override: that reverts the intended product change.

\## Evidence

Found while running `just check` for an unrelated change. Reproduced on a clean
`git worktree` of `origin/master` with the same venv, and with `HOME=$(mktemp -d)`, so it does
not depend on host user config. Distinct from closed `sase-10m` (window key ordering), which
this is not.

---

\## CI failure

- **Node:** `tests/llm_provider/test_usage_config.py::test_usage_indicator_defaults_and_overrides`

Fails on every run, including in isolation (`pytest tests/llm_provider/test_usage_config.py`),
on a clean worktree of origin/master with an empty HOME. The assertion reads a config key that
c00964773 intentionally deleted from default_config.yml, so no rerun can pass.

## Notes

[2026-09-22T16:35:22Z · sase-165.6.f0] Fixed: test_usage_indicator_defaults_and_overrides + 3 projection params now follow the generic Fable threshold (bundled providers empty). Verified in sase tool run check f22c65d1f9cb614b29992f26341a7f86.

[2026-09-22T16:36:20Z · sase-165.land] sase-165.land's +1 postdates the 2026-09-22T16:35:22Z close, but its observation window does not, so the reopen was withheld and the bead was left closed. Re-file with --verified-after-close if this reproduces on a tree that already contains the close.

## +1 Evidence

> **+1** by `sase-11y.10.1.land` · 2026-09-21 03:52:43 EDT
> **Observed since:** 2026-09-21 03:33:11 EDT
>
> Independent report from sase-11y.10.1.4 (PROPOSED FOLLOW-UP note #1). Reproduced by the sase-11y.10.1 land agent on master 3a08b8681 on 2026-09-21. All 4 tests in tests/llm_provider/test_usage_config.py fail deterministically: test_usage_indicator_defaults_and_overrides (KeyError: 'claude') and the 3 test_usage_indicator_real_bundled_default_and_user_override_projection params. Note that sase-14v appears to report the same defect.

> **+1** by `sase-15p.land` · 2026-09-21 19:05:23 EDT
> **Observed since:** 2026-09-21 18:01:06 EDT
>
> Reproduced independently by sase-15p land agent (proposed by sase-15p.3) on master 80c0f549e + local core 8886406: same 4 tests in tests/llm_provider/test_usage_config.py fail (KeyError 'claude'; expected weekly:claude-fable-5). Also red on Master Gate run 35658553450 shard 1.

> **+1** by `sase-14n.15.land` · 2026-09-21 20:23:58 EDT
> **Observed since:** 2026-09-21 19:20:44 EDT
>
> sase-14n.15 land: all 4 test_usage_config nodes still fail at master 1567269ca in sase tool run check 49a0b5a3f03c73ae254e349f4616a50e.

> **+1** by `sase-165.land` · 2026-09-22 12:36:19 EDT · **post-close evidence**
> **Observed since:** 2026-09-22 12:10:31 EDT
>
> sase-165 land agent (relaying sase-165.4/.5/.6 PROPOSED FOLLOW-UPs): reproduced at master 8d1779a3e on 2026-09-22 — 4 tests in tests/llm_provider/test_usage_config.py (test_usage_indicator_defaults_and_overrides plus 3 test_usage_indicator_real_bundled_default_and_user_override_projection params) fail deterministically in isolation. Note sase-14v is a same-root-cause duplicate of this bead.

## Lineage

```mermaid
flowchart TD
    n0["sase-14u: test_usage_config.py: 4 tests assert the shipped claude weekly:claude-fable-5 'always' default that c00964773 removed [closed]"]
```

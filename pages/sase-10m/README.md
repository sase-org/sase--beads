# Bead: sase-10m — test\_usage\_config.py: 6 tests assert stable usage-window key order, actual order flipped

[Bead Pages](../README.md) / sase-10m

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-5c.continuation\_budget.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-5c.continuation_budget.0/README.md) · **Size:** large
**Created:** 2026-09-14 01:33:29 EDT · **Closed:** 2026-09-14 01:48:00 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14u][1] | Same test file; that bead covered usage-window key ordering (closed), this one is the removed shipped Fable default |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14u/README.md

<!-- sase:links:end -->

## Description

Discovered while verifying an unrelated continuation_budget.py module split (task: splitting src/sase/llm_provider/continuation_budget.py into smaller files). tests/llm_provider/test_usage_config.py has 6 deterministically failing tests asserting a specific tuple order of projected usage-window keys, e.g. expecting ("session-low", "weekly") but getting ("weekly", "session-low"). Reproduced on unmodified master at 4cd297ada2cabb839a5a189946575e5e03007d38 (confirmed via git stash -- my own working tree changes only touch src/sase/llm_provider/continuation_budget*.py and its tests, nothing in llm_provider/config.py or usage_config), and persists after a fresh 'just install' in this ephemeral workspace, ruling out stale-venv drift. Failing tests: test_usage_indicator_defaults_and_overrides, test_usage_indicator_real_bundled_default_and_user_override_projection[empty-provider-map-keeps-bundled-exact-window], [exact-key-never-wins], [exact-key-threshold-restores-generic-boundary], [unrelated-provider-override-keeps-claude-defaults], and test_usage_indicator_bundled_fable_default_does_not_synthesize_missing_window. Looks like a dict/set ordering assumption in the window-projection code (src/sase/llm_provider likely usage_config.py or similar) that no longer holds -- worth checking whether iteration order of window definitions changed (e.g. a dict->set conversion, or an unordered merge of provider/model config layers).

---

\## CI failure

- **Node:** `tests/llm_provider/test_usage_config.py::test_usage_indicator_bundled_fable_default_does_not_synthesize_missing_window`

Reproduces on every run, including a fresh checkout at master HEAD (4cd297ada2) with no working-tree changes and after a clean 'just install' -- not intermittent.

## Notes

[2026-09-14T05:48:00Z · sase-zt.6.5.4.land] Fixed on main by 74d532a22d (sase-zt.6.5.4.3), a child of the reported 4cd297ada2: tests/llm_provider/test_usage_config.py now asserts the usage-window order projected by sase-core-rs 0.34.26 instead of the stale Python-side order; the ordering lives in the Rust core by design. Also independently reported as sase-zt.6.5.4.2 PROPOSED FOLLOW-UP #4. Verified by the sase-zt.6.5.4 land agent at 74d532a22d after just install: the whole file passes, including all 6 named nodes.

## Lineage

```mermaid
flowchart TD
    n0["sase-10m: test_usage_config.py: 6 tests assert stable usage-window key order, actual order flipped [closed]"]
```

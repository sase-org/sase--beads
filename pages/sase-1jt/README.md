# Bead: sase-1jt — test\_enrich\_with\_latest\_cache\_only\_uses\_stale\_hits\_without\_fetch\_or\_write fails when sase-github is installed editable

[Bead Pages](../README.md) / sase-1jt

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1jc.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1jc.land/README.md) · **Size:** xsmall
**Created:** 2026-10-10 19:59:46 EDT · **Closed:** 2026-10-26 13:55:56 EDT

## Description

\## CI failure

- **Node:** `tests/test_plugin_latest.py::test_enrich_with_latest_cache_only_uses_stale_hits_without_fetch_or_write`

Deterministic, not a flake: it fails in isolation at master 77ad508a6c, on a clean origin/master worktree, and at 5235b17274~1 (before the last sase-1jc phase), whenever the running venv has sase-github installed editable (every SASE workspace venv: `just install-venv` installs required plugins editable from the linked checkouts).

Failure: `by_name["github"].latest.version` is None instead of "1.3.0"; LatestInfo reports source='editable', error='editable install is missing from version inventory'.

Root cause: the test calls `enrich_with_latest(..., version_records_fn=lambda: (), cache_only=True)` without an `installed_source_fn`, so the real installed-source probe classifies the host's editable sase-github and, with an empty version inventory, short-circuits to the editable-unavailable branch instead of reading the stale cache hit. The neighbouring test pins `installed_source_fn=lambda _dist: "index"`. Fix: pass the same stub (or otherwise make the test hermetic about install source).

Discovered by the sase-1jc land agent's check (ToolRun d149ccc8b78c563c53d20f299b833378); unrelated to sase-1jc.

## Notes

[2026-10-26T17:55:56Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. 4d8940d4b7 (2026-10-14) added the hermetic installed_source_fn=lambda _dist: 'index' stub that the bead prescribed to test_enrich_with_latest_cache_only_uses_stale_hits_without_fetch_or_write, which makes it independent of an editable sase-github; it passes on HEAD.

## Lineage

```mermaid
flowchart TD
    n0["sase-1jt: test_enrich_with_latest_cache_only_uses_stale_hits_without_fetch_or_write fails when sase-github is installed editable [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ou.1][1] | find fix commit for fixed-at | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ou.1/README.md

<!-- sase:referenced-by:end -->

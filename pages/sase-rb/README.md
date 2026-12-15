# Bead: sase-rb — Justfile SASE\_ALLOW\_STALE\_CORE guard is a no-op across recipe lines

[Bead Pages](../README.md) / sase-rb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-qy.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-qy.land/README.md) · **Size:** small
**Created:** 2026-08-19 22:08:14 EDT · **Closed:** 2026-08-24 13:26:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-qy.1][1] | phase that discovered and reproduced the no-op guard while investigating a since-fixed provider_disable wire-schema break. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-qy/sase-qy.1.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `Justfile` recipe `_refresh-sase-core-checkout` (around the
  `SASE_ALLOW_STALE_CORE=1` guard), with the same broken pattern duplicated in
  `rust-install` and `rust-dev-install`.

Each `@`-prefixed recipe line runs as its own subshell in just, so

\```just
@if [ "${SASE_ALLOW_STALE_CORE:-}" = "1" ]; then \
    exit 0; \
fi
@"{{ venv_bin }}/python" .../tools/refresh_linked_checkout ...
\```

does not skip the fetch. The `exit 0` only ends that one line. Reproduced
directly: `env SASE_ALLOW_STALE_CORE=1 just _refresh-sase-core-checkout` still
fast-forwards the linked sase-core checkout.

Fix: restructure each guard into a single shell invocation so the skip
actually short-circuits the recipe.

PROPOSED BY: phase bead sase-qy.1. Workaround used during that phase: check
out the linked sase-core repo as a detached HEAD (`refresh_clean_linked_checkout`
skips detached checkouts) instead of relying on the env var.

---

\## Bug

- **Location:** `Justfile _refresh-sase-core-checkout (SASE_ALLOW_STALE_CORE=1 guard); duplicated at rust-install and rust-dev-install`

env SASE_ALLOW_STALE_CORE=1 just _refresh-sase-core-checkout still fast-forwards the linked sase-core checkout because each @-prefixed just recipe line is its own subshell, so `exit 0` does not skip the following refresh line.

## Notes

[2026-08-20T02:09:23Z · sase-qy.land] RELATED: sase-qy.1 — phase that discovered and reproduced the no-op guard while investigating a since-fixed provider_disable wire-schema break.

[2026-08-25T22:05:13Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-qy.1

## Lineage

```mermaid
flowchart TD
    n0["sase-rb: Justfile SASE_ALLOW_STALE_CORE guard is a no-op across recipe lines [closed]"]
```

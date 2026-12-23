# Bead: sase-24a — sase-bob: a launch can use a day-old answer that its project is private

[Bead Pages](../README.md) / sase-24a

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-241.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-241.1.land/README.md) · **Size:** small
**Created:** 2026-12-23 18:45:52 EST

## Description

Proposed by epic phase sase-241.1.5 (note #1) and checked by the sase-241.1 land agent at sase-bob 654edd4.

sase-bob checks that a task's output stores are private again before every draft and launch. That recheck can use an answer up to a day old, so it cannot see a project that has just turned public.

Root cause: `VisibilityResolver` (`src/bob_sase/visibility.py`) keeps each `gh repo view` answer for `CACHE_TTL = timedelta(days=1)`. `sase repo list --json` has no visibility field, so every store goes through that cache. `for_store` and `_lookup` accept `fresh=True`, but `for_stores`, `qualify_exposure` and `recheck_destination` (`src/bob_sase/scan.py`) never pass it.

This predates sase-241.1: `private_sources` has always worked this way. It matters more now, because the private-only rule for email tasks (`gmail_private_required`) relies on the same check. `docs/dispatch.md#email-tasks` states the limit.

Suggested fix: at the recheck just before a launch, ask `gh` again for an email task or a private-source task, at most once per store per tick. A failed answer must stay `unknown`, which refuses. Keep the cache for scans and previews. Then update the sentence in `docs/dispatch.md`.

---

\## Bug

- **Location:** `sase-bob src/bob_sase/visibility.py CACHE_TTL, src/bob_sase/scan.py recheck_destination`

1. With a private project, tag an email task (or a task in a `private_sources` note) so its stores are looked up and cached in `store_visibility.json`.
2. Make the project's agents or beads repo public on GitHub.
3. Approve the launch within 24 hours. The recheck reads the cached `private` answer and the task launches.


A worker's output, which may quote a private email or note, could be written to a repo that has just become public.

## Lineage

```mermaid
flowchart TD
    n0["sase-24a: sase-bob: a launch can use a day-old answer that its project is private [open]"]
```

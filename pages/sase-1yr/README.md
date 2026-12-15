# Bead: sase-1yr — Codex catalog misses gpt-6.2-sol/gpt-6.2-astra/gpt-6.1-terra/gpt-6-sol and still ships gpt-5.6-sol/terra, which retire 2026-12-23

[Bead Pages](../README.md) / sase-1yr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1mr--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mr.md) · **Size:** large
**Created:** 2026-12-14 22:21:15 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| derives-from | [plan:202612/astra_6_3.md][1] | filed as the GPT-6.3-Astra plan's out-of-scope Codex catalog refresh follow-up |
| related | [bead:sase-1l0][2] | Adjacent stale Codex tier mapping (small tier codex-mini-latest); a catalog refresh should coordinate with it |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/astra_6_3.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1l0/README.md

<!-- sase:links:end -->

## Description

The shipped Codex catalog in `src/sase/llm_provider/models.yml` has drifted from what
the Codex CLI now serves. Found while implementing plan:202612/astra_6_3.md (which added
`gpt-6.3-astra` and moved `tiers.large`, `@large`, and `@xlarge` to it).

Per the local Codex CLI v0.177.4 model cache (`~/.codex/models_cache.json`, fetched
2026-12-15):

- Codex lists `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6.1-terra`, and `gpt-6-sol`; sase
  catalogs none of them, so they get no picker row, short alias, or bare-name routing
  (a bare name routes to the default provider, Claude).
- `gpt-5.6-sol` and `gpt-5.6-terra` are hidden and retire on 2026-12-23, with Codex
  upgrade targets `gpt-6.2-sol` and `gpt-6.1-terra`. sase still catalogs both and uses
  them in test fixtures, docs examples, and the `test_codex_provider_explicit_legacy_sol_override_passes_through` test.

Remediation: reconcile the Codex `models` / `short_aliases` lists with the live CLI
catalog, decide whether retired models are dropped or kept as by-name legacy entries,
move fixtures/examples off retiring IDs, and run `just fix` to regenerate the model
tables. Keep the `decisions:size-alias-effort-ladder` invariants if any alias member
changes.

---

\## Bug

- **Location:** `src/sase/llm_provider/models.yml (providers.codex.models / short_aliases)`

Compare the Codex entries in src/sase/llm_provider/models.yml with the slugs and retirement dates in ~/.codex/models_cache.json (codex-cli 0.177.4): gpt-6.2-sol, gpt-6.2-astra, gpt-6.1-terra, gpt-6-sol are listed by Codex but absent from sase; gpt-5.6-sol and gpt-5.6-terra are hidden and retire 2026-12-23 but are still catalogued.

Users cannot pick or bare-name the newer Codex models, and after 2026-12-23 any sase route, fixture, or user config still pinned to gpt-5.6-sol/terra fails at invoke time.

## Lineage

```mermaid
flowchart TD
    n0["sase-1yr: Codex catalog misses gpt-6.2-sol/gpt-6.2-astra/gpt-6.1-terra/gpt-6-sol and still ships gpt-5.6-sol/terra, which retire 2026-12-23 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mr--code][1] | Verify which link/status steps landed after a command timeout | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mr.md

<!-- sase:referenced-by:end -->

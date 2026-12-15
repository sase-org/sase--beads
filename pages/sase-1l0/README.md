# Bead: sase-1l0 — Codex small tier maps to codex-mini-latest, which codex-cli 0.162.1 rejects with HTTP 400 on ChatGPT-account auth

[Bead Pages](../README.md) / sase-1l0

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1ko.land` · **Size:** small
**Created:** 2026-10-14 09:50:28 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1yr][1] | Adjacent stale Codex tier mapping (small tier codex-mini-latest); a catalog refresh should coordinate with it |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1yr/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/llm_provider/models.yml codex.tiers.small`

Proposed by sase-1ko.8 (note #3) during the E3 Codex acceptance probes.

`src/sase/llm_provider/models.yml` maps the Codex `small` tier to `codex-mini-latest`
(`codex.tiers.small`). Codex CLI 0.162.1 on this host authenticates with a ChatGPT
account and rejects `codex-mini-latest` with HTTP 400, so every small-tier Codex
invocation (`CodexProvider.resolve_model_name("small")` -> `provider_tier_model("codex", "small")`)
fails before the first turn. The sase-1ko.8 phase had to switch its harness probes to
`gpt-6-luna`, which succeeded in both flag states; the sase-1ko.10 acceptance record also
lists `gpt-6-luna` as the cheapest working Codex model. The size aliases in
`default_config.yml` / `models.yml` already route `@xsmall`/`@small`/`@medium` Codex
work to `gpt-6-luna`, so only the legacy `small` tier is stale.

Repro: `codex exec --model codex-mini-latest ...` under ChatGPT-account auth on
codex-cli 0.162.1 returns HTTP 400; `--model gpt-6-luna` succeeds.
Fix: point `codex.tiers.small` at a model the ChatGPT-account CLI accepts (likely
`gpt-6-luna`), and update any test pinning the old tier value.


Any SASE path that resolves the Codex `small` tier (no explicit model or size alias) fails with HTTP 400 on ChatGPT-account hosts.

## Lineage

```mermaid
flowchart TD
    n0["sase-1l0: Codex small tier maps to codex-mini-latest, which codex-cli 0.162.1 rejects with HTTP 400 on ChatGPT-account auth [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mr--code][1] | Check whether the Codex small-tier task overlaps the catalog refresh | 1 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mr.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->

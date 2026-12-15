# Bead: sase-1l4 — Reconcile shipped agy catalog with live agy models (1.3.5 vs models.yml)

[Bead Pages](../README.md) / sase-1l4

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +2
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.10f--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.10f.md) · **Size:** large
**Created:** 2026-10-14 11:03:16 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| derives-from | [plan:202610/gemini_4_argon.md][1] | filed as the Argon plan's explicit catalog-drift follow-up |
| related | [bead:sase-1lz][2] | Adjacent agy work: reconciling the shipped agy catalog with live agy models |
| related | [bead:sase-1st][3] | Effort base-slug support and catalog reconciliation touch the same agy manifest; preserve compatibility. |
| related | [bead:sase-1sv][4] | Operational stale pins are separate from catalog membership policy; coordinate supported replacement choices. |
| related | [bead:sase-1sw][5] | Home selector migration should follow accessible catalog slugs without duplicating catalog reconciliation. |
| related | [bead:sase-1sx][6] | Optional-model eligibility and default promotion are distinct from reconciling already-supported catalog families. |
| related | [bead:sase-wl][7] | same static agy catalog vs live agy models drift; sase-wl was the narrower 3.5 Flash retirement |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202610/gemini_4_argon.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1lz/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1st/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sv/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sw/README.md
[6]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sx/README.md
[7]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wl/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/llm_provider/models.yml` (`providers.agy`)

On 2026-10-14, `agy --version` reports `1.3.5` and `agy models` prints only:

\```
gemini-3.8-flash-{high,medium,low}
claude-opus-5-5-{low,medium,high}
claude-sonnet-5-5-{low,medium,high}
gpt-oss-120b-medium
\```

The shipped catalog still lists Gemini 3.7/3.6/3.5 Flash, Gemini 3.1 Pro, `claude-sonnet-4-6`, and `claude-opus-4-6-thinking`, plus (after Gemini 4 Argon landing) `gemini-4-argon-{high,medium,low}`. It does not list the live Claude 5.5 families.

This host cannot use Argon or the older Gemini families through `agy --model`; headless `agy` exits 1 rather than falling back. Official Antigravity docs list Argon, so the drift may be account-dependent (Google AI Ultra vs this install) rather than a simple stale-slug cleanup.

Related closed task sase-wl tracked only retired Gemini 3.5 Flash slugs on agy 1.1.26, when 3.7/3.6/3.1 Pro were still live. Do not treat this as that narrower removal.

Investigate whether the catalog should track account-visible models, keep a superset, add a doctor/parity check (`agy models` vs `models.yml`), and how to add Claude 5.5 without breaking accounts that do not see those slugs.

Anyone picking a catalog slug this `agy` does not serve gets a failed launch. Anyone looking for Claude 5.5 in the picker will not find the live slugs.

---

\## Bug

- **Location:** `src/sase/llm_provider/models.yml (providers.agy)`

agy --version
agy models
python -c "from sase.llm_provider.model_manifest import provider_model_names; print('\n'.join(provider_model_names('agy')))"


Picker and %model completion offer slugs this host's agy rejects, omit live Claude 5.5 variants, and the agy large/small tier default gemini-3.7-flash-* is not in local agy models.

## +1 Evidence

> **+1** by `sase-1ss.land` · 2026-11-13 20:23:54 EST
> **Observed since:** 2026-11-13 20:13:38 EST
>
> Independent landing reproduction for sase-1ss.1 PROPOSED FOLLOW-UP note #2: at sase cf7a09f15b and agy 1.5.8, agy models lists six Claude Opus/Sonnet 5.5 variants that models.yml omits, while the shipped catalog retains 3.7/3.6/3.5 Flash, 3.1 Pro, and Claude 4.6 variants absent from this account. Hydrogen and Argon now appear, and this epic repaired the 3.8 Flash tiers, so those historical portions of this task are already addressed. Remaining catalog reconciliation is the same root cause, not a new bug. The accepted research also records scheduled 2026-11-18 Claude 4.6/GPT-OSS removal; reverify upstream timing when implementing rather than removing them early. Evidence was independently collected by the land agent; proposing bead sase-1ss.1.
>
> **References:** file:explicit:f2c9f2cf6efe4975f5e36cbb

> **+1** by `1eo` · 2026-11-20 16:34:53 EST
> **Observed since:** 2026-11-20 16:25:45 EST
>
> Independent repro 2026-11-20 on agy 1.5.13 (athena): `agy models` lists gemini-4-neon-{high,xhigh,medium,low}, gemini-4-argon-{medium,high,low}, gemini-4-hydrogen-{high,xhigh,medium,low}, gemini-pro-orchestrator-neon, gemini-pro-orchestrator-g1-pro, gemini-3.8-flash-{high,medium,low}, claude-opus-5-5-{low,medium,high}, claude-sonnet-5-5-{low,medium,high}, gpt-oss-120b-medium. Still absent vs models.yml: Gemini 3.7/3.6/3.5 Flash, 3.1 Pro, claude-sonnet-4-6, claude-opus-4-6-thinking; Claude 5.5 still uncatalogued. New urgency: the Antigravity 'Choose a model' docs page says Claude Sonnet 4.6, Claude Opus 4.6, and GPT-OSS-120b 'Will be removed on November 30, 2026'. Gemini 4 Neon itself is being catalogued by the separate Neon/research-swarm epic proposed today, so exclude it here.

## References

- file:explicit:f2c9f2cf6efe4975f5e36cbb

## Lineage

```mermaid
flowchart TD
    n0["sase-1l4: Reconcile shipped agy catalog with live agy models (1.3.5 vs models.yml) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1mr--code][1] | Check type and scope of a similar catalog-reconcile task | 1 |
| read-by | [agent:sase-1ss.land][2] | Need to triage sase-1ss.1 follow-up 2 for catalog reconciliation overlap | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1mr.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ss.land/README.md

<!-- sase:referenced-by:end -->

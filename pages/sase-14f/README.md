# Bead: sase-14f — Decide and pin the alias-pool counterpart to the tier-mapping advisory guard

[Bead Pages](../README.md) / sase-14f

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.15.w0--code` · **Size:** large
**Created:** 2026-09-20 14:56:49 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-14e][1] | The doctor check's blind spot is what makes the missing alias-pool guard material: the only consent surface for the Muse Contributor pool member fires only when the cursor sits on it. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-14e/README.md

<!-- sase:links:end -->

## Description

Follow-up from plan `202609/muse_contributor_size_aliases.md`.

`tests/llm_provider/test_model_advisories.py::test_tier_mapping_never_routes_to_an_advisory_model`
guards one of the two automatic routes to an advisory-flagged model: a provider's tier
map. The other route — membership in a shipped size-alias pool in
`src/sase/llm_provider/model_alias_defaults.yml` — has no counterpart. After that plan
lands, `@xsmall`, `@small`, and `@medium` deliberately include
`muse/muse-spark-1.3-contributor` (Meta trains on its inputs and outputs), and nothing in
the test suite or any decision record says whether that was an allowed exception, a
one-off, or the new norm. The asymmetry exists by accident, not by decision.

Related: `sase-14e` (the doctor check only sees the selected pool member).

---

\## Feature proposal

Decide, then record and enforce, the rule for advisory-flagged models in shipped alias
pools. The credible options are: (a) an explicit allowlist test that names each
advisory-flagged model permitted in a shipped pool, so adding one is a reviewed, visible
edit; (b) a required acknowledgement field in the pool entry that the loader and a test
insist on; or (c) an explicit decision that there is no rule, written down so the
asymmetry with the tier-map guard is deliberate. Whichever is chosen should land as a
test (a, b) and/or an immutable decision record (all three).


The plan that surfaced this was scoped to adding the Muse member to the three pools, and
its own text tells the implementer not to soften the change or widen it. Choosing an
allowlist-versus-acknowledgement-versus-nothing policy is a project-level decision (and,
if it lands as a decision record, a memory change), not part of a docs/YAML/tests edit.

## Lineage

```mermaid
flowchart TD
    n0["sase-14f: Decide and pin the alias-pool counterpart to the tier-mapping advisory guard [ready]"]
```

# Bead: sase-1su — Complete concrete catalog models in shell --model and --next-model values

[Bead Pages](../README.md) / sase-1su

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ss.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ss.land/README.md) · **Size:** medium
**Created:** 2026-11-13 20:24:34 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-12o][1] | Concrete model candidate expansion must preserve the loader and grammar freshness guarantees of this active epic. |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-12o/README.md

<!-- sase:links:end -->

## Description

Proposing bead: sase-1ss.1, PROPOSED FOLLOW-UP note #3. Root cause is explicit: src/sase/completion/candidates/catalog_build.py::model_candidates returns _BUILTIN_MODEL_ALIASES only, and model_source_path returns None. The existing test pins exactly five aliases; this is an intentional feature extension, not a regression from Hydrogen. Project packaged models.yml with importlib.resources.files("sase").joinpath("llm_provider", "models.yml") without importing sase.llm_provider or sase.macro in the shell fast path. Retain all five aliases; offer concrete bare and provider-qualified values, including agy/Hydrogen and all other providers. Supply model_source_path cache invalidation, and classify --next-model as ValueKind.MODEL in the authoritative shared option taxonomy. Follow the Rust backend boundary if the classification belongs in core, including pin update when a binding changes. Cover lazy imports, candidates, cache invalidation, both options, and shell parity; regenerate affected grammar snapshots. Active sase-12o and its phase .1 cover loader/grammar freshness and preserve the candidate fast path; this distinct candidate-set expansion is not caused by that epic. Medium because the static-five-candidate root cause and implementation boundary are bounded.

---

\## Feature proposal

Extend shell model candidates from five aliases to manifest-backed concrete models and classify --next-model for model completion.

Epic sase-1ss explicitly excludes shell completion design changes and promises manifest-driven surfaces only.

## References

- file:explicit:f2c9f2cf6efe4975f5e36cbb

## Lineage

```mermaid
flowchart TD
    n0["sase-1su: Complete concrete catalog models in shell --model and --next-model values [ready]"]
```

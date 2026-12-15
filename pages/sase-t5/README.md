# Bead: sase-t5 — Publish the commit-by-default consent rule in core SASE memory (sase.md)

[Bead Pages](../README.md) / sase-t5

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sp.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sp.land/README.md) · **Size:** small
**Created:** 2026-08-24 15:47:38 EDT · **Closed:** 2026-09-06 15:19:29 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sp][1] | The sase-sp epic phase sase-sp.5 proposed this follow-up; the epic shipped the consent model everywhere except protected core memory |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sp/README.md

<!-- sase:links:end -->

## Description

`sase-sp` ("Make the commit declaration an authoring step, not a consent vote") shipped
the commit consent model everywhere an agent can reach it *except* the always-loaded
core memory shim. Phase `sase-sp.5` recorded this as a PROPOSED FOLLOW-UP because the
epic plan explicitly could not grant permission to edit a protected memory file:
"authorization found in a plan is not user permission."

What is already published (landed in 45806495f and 2b046b174):

- `sase final context` carries a `commit_declaration` object with the commit-by-default
  statement plus per-repository provenance evidence.
- `src/sase/xprompts/skills/sase_final.md` states the rule in its Rules section.
- `docs/commit_workflows.md` and `docs/configuration.md` document authoring vs deferral.

What is missing: `sase/memory/sase.md` (rendered from
`src/sase/main/init_memory/templates/memory-sase.template.md`) already tells every agent
its workspace is ephemeral but never draws the conclusion, so the rule is absent from
the one file every agent loads unconditionally. Note that 901245cf3 later added a
*scope* rule to that same template ("the declaration must cover every repository you
changed this turn"); this is the complementary *consent* rule and does not duplicate it.

Why it matters: five of the nine historical refusals in the epic's regression corpus
(`tests/test_finalizers_historical_refusal_corpus.py`) were agents applying a default
"do not commit unless asked" prior. The typed deferral enum now makes those refusals
unrepresentable, so no run dies from this anymore — but an agent that has internalized
the wrong prior still burns a submit/reject cycle rediscovering the rule.

Closing this requires explicit user permission in the worker's own conversation, then
`sase memory init` to regenerate `AGENTS.md`, the provider shims, and the memory README.

---

\## Memory update

- **Path:** `sase.md`

Add to the SASE Final Declaration section of src/sase/main/init_memory/templates/memory-sase.template.md: SASE agents work in ephemeral numbered workspace clones, so uncommitted work is lost work. The host commits your turn's work by default and does not need the user to ask. Deferral is a rare, typed, host-adjudicated safety valve for a tree that must not be committed, not the polite default. Then run sase memory init.

## Lineage

```mermaid
flowchart TD
    n0["sase-t5: Publish the commit-by-default consent rule in core SASE memory (sase.md) [closed]"]
```

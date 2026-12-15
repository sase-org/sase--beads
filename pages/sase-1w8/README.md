# Bead: sase-1w8 — Fill composer placeholders without launching

[Bead Pages](../README.md) / sase-1w8

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1it](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1it.md) · **Assignee:** `sase-1w8.land`
**Created:** 2026-12-01 17:10:29 EST · **Closed:** 2026-12-01 21:38:52 EST
**Plan:** [202612/composer\_placeholder\_fill.md](https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202612/composer_placeholder_fill.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 1 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202612/composer_placeholder_fill.md

<!-- sase:links:end -->

## Description

Values typed for raw <placeholder> tags can be written back into the live composer draft without launching agents, either by pressing Ctrl+S in the Prompt Inputs panel or by opening that panel in fill mode from the composer. A partially resolved prompt can then be re-stashed with the ordinary Ctrl+S / gs stash chords.

## Notes

[2026-12-02T02:38:52Z · sase-1w8.land] Landing verification for sase-1w8 (master 458090dfcd).

Step 1, verify: all 5 phases are closed, and their commits are f761d80e01 (.2 chooser-alias), 3064121206 (.3 panel-contract), 82bb79ecb4 (.1 pane-lifecycle), 5292014f75 (.4 panel-apply), and 458090dfcd (.5 composer-fill). The source matches the plan:
- PromptSubmissionOrigin is set on prompt-mode Submitted, and consume_submitted_pane runs after _accept_resolved_launch, so cancel, PromptInputError, and project-tag preflight keep the pane.
- The chooser's Ctrl+S is a hidden no-op.
- InputCollectionModal returns a tagged PromptInputsResult, with opt-in Apply, fill mode, and partial-fill rules (non-empty, non-literal, verbatim).
- apply_raw_placeholder_values substitutes raw tags only and never renders Jinja.
- PromptTextArea.apply_prompt_text is the single whole-buffer edit path shared with gf.
- Apply has no launch, history, or stash side effects, and a stale origin shows a recovery toast.
- g< / Ctrl+G < (decision opener_key=lt) opens fill mode over every agent pane, ignores collect_raw_placeholders, and shows its hint only for live tags.
- Docs and help rows were added.
- Decision composer_glossary=yes was honored: only glossary:prompt-composer changed, docs/reference/glossary.md was regenerated, and `sase memory init --check` is clean.

Checks:
- 245 targeted tests passed (modal, launch, apply, fill, stack submit/cancel/todo, g-prefix hints, help).
- Prompt-inputs, prompt-stack, and help-panel PNG goldens passed (26 tests).
- just fmt-check passed.
- just lint passed every stage except toobig, which fails only on tests/llm_provider/test_agy_stream.py from sase-1w3 and not on any file this epic touched.
- epic-symbols: none.

Step 2, integrate: the only commit since the epic started that isn't the epic's own is 650adbf3db (sase-1w3 agy streaming, llm_provider only). Both InputCollectionModal callers use the tagged result, and the hijack path still unmounts the whole bar. Nothing needed changing.

Follow-ups:
(a) sase-1w8.2's PROPOSED FOLLOW-UP (expired FlagTriage extend fixture) duplicates sase-1w5. I reproduced it independently on 458090dfcd and recorded a +1.
(b) Ready bug sase-1w4 (g<enter> + Prompt Inputs cancel loses the pane) is exactly what sase-1w8.1 fixed. I closed it as superseded and cited the regression tests.
(c) The toobig violation discovered during landing became new task sase-1wc (ci, small), linked to sase-1w3.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1w8.1](sase-1w8.1.md) | Defer selected-pane removal until launch acceptance | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w8.2](sase-1w8.2.md) | Retire the submit chooser's Ctrl+S Submit-all alias | ✓ closed | small | 2026-12-01 | 1 | 1 |
| [sase-1w8.3](sase-1w8.3.md) | Prompt Inputs panel apply action, fill mode, and tagged result | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w8.4](sase-1w8.4.md) | Write applied values back into the composer from the submit path | ✓ closed | medium | 2026-12-01 | 1 | 1 |
| [sase-1w8.5](sase-1w8.5.md) | Composer opener that fills placeholders across the stack | ✓ closed | medium | 2026-12-01 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1w8: Fill composer placeholders without launching [closed]"]
    n1["sase-1w8.1: Defer selected-pane removal until launch acceptance [closed]"]
    n2["sase-1w8.2: Retire the submit chooser's Ctrl+S Submit-all alias [closed]"]
    n3["sase-1w8.3: Prompt Inputs panel apply action, fill mode, and tagged result [closed]"]
    n4["sase-1w8.4: Write applied values back into the composer from the submit path [closed]"]
    n5["sase-1w8.5: Composer opener that fills placeholders across the stack [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1w8.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.1.md) | [sase-1w8.1](sase-1w8.1.md) | 1 |
| [bbugyi200.athena.sase-1w8.2](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.2.md) | [sase-1w8.2](sase-1w8.2.md) | 1 |
| [bbugyi200.athena.sase-1w8.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.3/README.md) | [sase-1w8.3](sase-1w8.3.md) | 1 |
| [bbugyi200.athena.sase-1w8.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.4/README.md) | [sase-1w8.4](sase-1w8.4.md) | 1 |
| [bbugyi200.athena.sase-1w8.5](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w8.5.md) | [sase-1w8.5](sase-1w8.5.md) | 1 |
| [bbugyi200.athena.sase-1w8.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md) | [sase-1w8](README.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`f761d80`](https://github.com/sase-org/sase/commit/f761d80e01a8d7fc7bc97feeb5a911f0d8ce0754) | fix(tui): retire prompt chooser Ctrl+S submit alias | [sase-1w8.2](sase-1w8.2.md) | 2026-12-01 18:03:10 EST |
| sase | [`3064121`](https://github.com/sase-org/sase/commit/3064121206e25f1331d2b8f6bce21af24c971a5e) | feat(agy): prompt inputs panel apply action, fill mode, tagged result for sase-1w8.3 | [sase-1w8.3](sase-1w8.3.md) | 2026-12-01 18:03:49 EST |
| sase | [`82bb79e`](https://github.com/sase-org/sase/commit/82bb79ecb4abb445f1042aef6ec4e69067735482) | feat(tui): defer selected-pane removal until launch acceptance | [sase-1w8.1](sase-1w8.1.md) | 2026-12-01 18:36:33 EST |
| sase | [`5292014`](https://github.com/sase-org/sase/commit/5292014f753242476ba93a2c65751e596a2d0359) | feat(prompt-inputs): apply placeholder values back to composer panes | [sase-1w8.4](sase-1w8.4.md) | 2026-12-01 20:41:49 EST |
| sase | [`458090d`](https://github.com/sase-org/sase/commit/458090dfcd3c0bd720a1a06e323332a8f100413a) | feat(tui): add g\< opener to fill composer placeholders | [sase-1w8.5](sase-1w8.5.md) | 2026-12-01 21:24:55 EST |
| sase--plans | [`sase--plans@b78ed5d`](https://github.com/sase-org/sase--plans/commit/b78ed5d01ac2f08329b42e40b28c06f54f2bd2f2) | chore(plans): mark composer\_placeholder\_fill plan done after sase-1w8 landing | [sase-1w8](README.md) | 2026-12-01 21:40:41 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1w8.land][1] | Confirm closed status and absence of parent bead | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->

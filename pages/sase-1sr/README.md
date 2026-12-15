# Bead: sase-1sr — Notification-gate word/agent schemas still allow any non-whitespace

[Bead Pages](../README.md) / sase-1sr

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1ca--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ca.md) · **Size:** medium
**Created:** 2026-11-13 18:41:59 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1sq][1] | same sase-1sb.4 incomplete-audit gap: #gh word vs gate schema ^\S+ |
| related | [bead:sase-1uw][2] | sase-1sr edits the same notification-gates.md page for a schema correction; coordinate the split to avoid collisions |
| related | [bead:sase-1uy][3] | The schema correction also edits notification-gates.md, so coordinate page edits. |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1sq/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uw/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1uy/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/notification_gates/model_inputs.py` (`_TYPE_SCHEMA_FRAGMENTS` for `InputType.WORD` and `InputType.AGENT`)

Notification-gate form schemas still compile `word` and `agent` fields to `^\S+` (any non-whitespace), while `InputArg.validate_and_convert` now enforces `[A-Za-z0-9._-]+` (plus an optional leading `@` for `agent`). The module comment requires the two layers to agree; they no longer do after sase-1sb.4 (`22e1ef1249`).

A gate option whose command consumes a `word` input therefore accepts values such as `owner/repo` or `foo:bar` at schema validation, then the command layer rejects them. Non-Python clients that honor the compiled JSON Schema inherit the looser pattern.

This is the same incomplete-audit gap as plan:202611/fix_gh_owner_repo_refs.md (the `#gh` macro kept `word` after the charset narrowing). Align the compiled `pattern` with `_WORD_RE` / `_AGENT_RE` in `src/sase/macro/models.py`, keep the `(?![\s\S])` end-of-input anchor, and update `docs/reference/automation/notification-gates.md` if its `word` row still says "no whitespace". Cross-client schema change: Telegram / TUI / any stored gate `input_schema` that already compiled the old pattern needs a compatibility story.

\## Repro

1. Compile a `GateInputField` with `type=word` (or inspect `_TYPE_SCHEMA_FRAGMENTS[InputType.WORD]["pattern"]`).
2. Validate `"owner/repo"` against that JSON Schema fragment: it matches `^\S+(?![\s\S])`.
3. Call `InputArg(name="x", type=InputType.WORD).validate_and_convert("owner/repo")`: it raises `MacroValidationError`.

\## Impact

Gate forms and the typed macro/workflow binder disagree on the same `word`/`agent` value. Clients can submit values the schema accepts and the command then rejects; stored compiled schemas stay on the pre-hardening charset until recompiled.

---

\## Bug

- **Location:** `src/sase/notification_gates/model_inputs.py _TYPE_SCHEMA_FRAGMENTS WORD/AGENT`

Compile a word GateInputField and validate owner/repo: JSON Schema accepts it; InputArg.validate_and_convert rejects it.

Gate forms accept values the typed binder then rejects; stored compiled schemas stay on the pre-hardening charset until recompiled.

## References

- [plan:202611/fix\_gh\_owner\_repo\_refs.md](https://github.com/sase-org/sase--plans/blob/main/202611/fix_gh_owner_repo_refs.md)

## Lineage

```mermaid
flowchart TD
    n0["sase-1sr: Notification-gate word/agent schemas still allow any non-whitespace [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1uu.1][1] | Check whether existing notification-gate work tracks the unchanged docs word-budget failure from this phase check | 1 |
| read-by | [agent:sase-1ux.land][2] | Check for concurrent edits to notification-gates.md before fixing epic-caused terminology regression | 1 |
| read-by | [agent:toobig-ai.test_admission.0][3] | Check whether the stale terminology test failure duplicates or relates to the same-page schema correction. | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1uu.1/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ux.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-ai.test_admission.0/README.md

<!-- sase:referenced-by:end -->

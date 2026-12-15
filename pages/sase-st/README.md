# Bead: sase-st — xprompts.md Invoke section documents \[\[ ... \]\] text blocks without the closing rule or the structural shorthand binding

[Bead Pages](../README.md) / sase-st

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sn.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sn.land/README.md) · **Size:** small
**Created:** 2026-08-24 09:55:49 EDT · **Closed:** 2026-09-26 08:10:55 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-sn][1] | Epic sase-sn defined the closing rule and updated docs/xprompt.md; this note is the memory-file counterpart it could not edit |

_Plus 3 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sn/README.md

<!-- sase:links:end -->

## Description

The Invoke section of `sase/memory/xprompts.md` documents `[[ ... ]]` multi-line
text as an argument form but never states when the block closes, so an agent
reading only the memory note cannot tell whether a `]]` inside prose ends the
argument. Epic sase-sn made that rule canonical and shared across every Python
and Rust argument scanner, and it also changed how shorthand free text is bound,
which the note does not mention either.

Recorded as a PROPOSED FOLLOW-UP on sase-sn.6. The epic plan's "Out of scope"
section deliberately did not touch it, because memory files must not be edited
without explicit user permission in the conversation that requests it.

Closing this requires the project owner's explicit permission plus a
`sase memory init` run to regenerate `AGENTS.md` and the provider instruction
shims.

---

\## Memory update

- **Path:** `xprompts.md`

\## Proposed change

In the Invoke bullet list, replace the bare
"`[[ ... ]]` multi-line text" mention with a wording that states the closing
rule and the shorthand binding, for example:

- Args: `#name(a, b)`, `#name(k=v)` (positional first), quoted comma/special
  values, `[[ ... ]]` multi-line text. A `[[` block closes at the first `]]`
  whose next non-whitespace character is an argument terminator (`,`, `)`, `}`,
  `|`, or end of the argument region); a `]]` anywhere else is content. A `]]`
  that must be followed by a terminator needs an explicit quoted argument
  instead.
- Shorthand free text (`#name: text`, `#name:: text`, `#name(args): text`) is
  bound structurally, not rewritten into `#name([[...]])` and re-lexed, so
  commas, `]]`, `+`, and unbalanced parens in prose stay inside the value.
  `+` decodes to a space only on the bare unquoted `#name:a,b` colon form.

Exact wording is the owner's call; `docs/xprompt.md` (Text Blocks section,
updated by this epic) is the authoritative long form to mirror.

## Notes

[2026-09-26T12:10:55Z · sase-1ae.2] Applied audit A3. Verified against docs/xprompt.md:741-757. Regenerated; sase validate green.

## Lineage

```mermaid
flowchart TD
    n0["sase-st: xprompts.md Invoke section documents [[ ... ]] text blocks without the closing rule or the structural shorthand binding [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.d.grk][1] | Audit pending memory beads for valid update recommendations | 1 |
| read-by | [agent:research.d.mus][2] | Auditing open memory beads for valid memory update recommendations | 1 |
| read-by | [agent:sase-1ae.2][3] | reference phase needs task state | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.d.mus/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ae.2/README.md

<!-- sase:referenced-by:end -->

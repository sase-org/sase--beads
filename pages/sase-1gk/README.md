# Bead: sase-1gk — Add a Directive glossary strand for % directive invocations

[Bead Pages](../README.md) / sase-1gk

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ▤ memory
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1eq.11.w0](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1eq.11.w0.md) · **Size:** small
**Created:** 2026-10-05 09:21:58 EDT

## Description

Add a Directive glossary strand naming one `%name` use of a prompt directive in prompt text (with its arguments and modifiers), parallel to the Macro Invocation (smack) strand. `%` is the only prompt sigil whose instance lacks a strand: `#` maps to Macro Invocation, `@` maps to Artifact Reference, `+` maps to Project Tag. Research for the smack plan deliberately left this out of scope. Follow the strand conventions: keyword plus aliases, no `type:` key, body free of terminology-guard tripwords, then `sase memory init --no-commit`, roster allowlist update in tests/_macro_terminology_docs.py if the roster rewraps, and matcher-probe verification.

---

\## Memory update

- **Path:** `glossary/directive.md`

Add sase/memory/glossary/directive.md naming one %name directive use, regenerate roster/shims, update guard allowlist.

## Lineage

```mermaid
flowchart TD
    n0["sase-1gk: Add a Directive glossary strand for % directive invocations [ready]"]
```

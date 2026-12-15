# Bead: sase-ss — sase-core still rejects '+' in clan summaries and aborts colon-arg completion on '+', assuming xprompt decoding always makes it a space

[Bead Pages](../README.md) / sase-ss

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-sn.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-sn.land/README.md) · **Size:** small
**Created:** 2026-08-24 09:55:17 EDT · **Closed:** 2026-09-18 12:14:03 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-rj][1] | The colon-arg completion abort lives in the directive/xprompt completion surface that epic sase-rj owns |
| related | [bead:sase-sn][2] | Epic sase-sn narrowed + decoding to bare colon args, which is what made these two sase-core guards stale |
| related | [bead:sase-so][3] | sase-so.2 routes real chop clan summaries through validate_literal_clan_summary at dispatch, so this guard bites toobig_split chops |
| related | [bead:sase-sr][4] | Both stem from stale assumptions about the shared argument grammar; sase-ss must not re-diverge the scanners sase-sr unifies |
| related | [bead:sase-vj][5] | Both involve stale assumptions in colon-form directive argument handling, but this task is about comma-space wait lists being offered then runtime-truncated |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-rj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sn/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-so/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-sr/README.md
[5]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-vj/README.md

<!-- sase:links:end -->

## Description

Two places in sase-core still assume that xprompt argument decoding always
rewrites `+` to a space. Epic sase-sn (phase sase-sn.4 in sase, sase-sn.5 in
sase-core) narrowed that substitution to the bare, unquoted `#name:a,b` colon
argument form, so the assumption is now false for `[[...]]` text blocks, quoted
values, and paren arguments.

1. `validate_literal_clan_summary` (crates/sase_core/src/axe_chop/validation.rs)
   rejects any clan summary containing `+` with
   `unrepresentable_clan_summary: clan summary must not contain '+', which
   xprompt argument decoding changes to a space`. Clan summaries are emitted by
   `AgentUnitWire::format_clan_directive` as `summary=[[{summary}]]`, a text
   block, which is exactly the form that is no longer `+`-decoded. The guard is
   obsolete and now blocks legitimate summaries such as "Split the C++ modules".

   The sibling `]]` guard on the same function is a different story: it is still
   partly needed. The terminator-position closing rule means a summary
   containing `]]` survives only when that `]]` is not followed by an argument
   terminator, so `Use ]] here, ok` still closes early. Relax the `]]` guard to
   the genuinely unrepresentable shape (a `]]` followed, ignoring whitespace, by
   `,`, `)`, `}`, or `|`) rather than removing it outright, or leave it and say
   so.

2. `colon_arg_context` (crates/sase_core/src/editor/completion.rs:3009) returns
   `None` when the typed colon-argument suffix contains `+`, so no completion is
   offered while typing a legitimate bare colon argument such as
   `#open:Application+Support`. The bare colon form is precisely the one form
   where `+` still means space, so aborting there is a UX gap, not a safety
   requirement.

Both were recorded as a PROPOSED FOLLOW-UP on sase-sn.5 by that phase's worker.
The root cause is shared and both live in sase-core, so one worker fixes both in
one release. The fix also needs a `sase-core-rs` floor bump in the sase repo's
pyproject.toml, matching the existing ratchet convention.

---

\## Bug

- **Location:** `sase-core crates/sase_core/src/axe_chop/validation.rs validate_literal_clan_summary; crates/sase_core/src/editor/completion.rs colon_arg_context`

\## Repro

Clan-summary guard, in the linked sase-core checkout
(`sase repo open sase-core`) at afd1f87:

\```bash
sed -n '/fn validate_literal_clan_summary/,/^}/p' crates/sase_core/src/axe_chop/validation.rs
\```

shows the unconditional `if value.contains('+')` rejection. The paired test
`crates/sase_core/src/axe_chop/tests.rs:378` pins
`(json!("one+two"), "unrepresentable_clan_summary")`.

That a `+` now round-trips through the text-block form is verified from a sase
workspace with sase-core-rs 0.31.11:

\```bash
./.venv/bin/python -c "
import sase_core_rs as c
p = '%clan(research.x, summary=[[Split the C++ modules]], tribe=research)\nbody'
u = c.plan_typed_launch_units(p, 'multi_prompt', 'sase')['units'][0]['payload']
print(repr(u['clan_summary']))
"
\# 'Split the C++ modules'  -- the + survives; the validator would still refuse it
\```

Editor completion gap:

\```bash
sed -n '3000,3015p' crates/sase_core/src/editor/completion.rs
\```

`colon_arg_context` bails on `value.contains('+')` before it can resolve the
active input.


\## Impact

A chop proposal whose clan summary contains an ordinary `+` (for example
"Split the C++ modules") is rejected at validation with a reason that is no
longer true, so the chop cannot dispatch. Users typing a bare colon argument
containing `+` get no completion. Neither is a regression -- both behaved this
way before epic sase-sn -- but both are now unnecessary restrictions on the
repaired grammar.

## Lineage

```mermaid
flowchart TD
    n0["sase-ss: sase-core still rejects '+' in clan summaries and aborts colon-arg completion on '+', assuming xprompt decoding always makes it a space [closed]"]
```

# Bead: sase-us — Migrate the four private selector alphabets onto the shared jump-hint allocator

[Bead Pages](../README.md) / sase-us

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-uk.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-uk.land.md) · **Size:** medium
**Created:** 2026-08-27 10:11:05 EDT · **Closed:** 2026-09-06 15:18:17 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-h1][1] | sase-h1 consolidated the entry-jump state machines onto PaneEntryJumpMixin; this is the alphabet half of the same consolidation, over a different set of four modals |
| related | [bead:sase-uk][2] | proposed by this epic's land agent while landing the link-traversing pager |
| related | [bead:sase-wi][3] | Same root file (jump_hints.py): sase-us migrates the private selector alphabets onto the shared allocator; a perf fix here could collide with that migration |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-h1/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-uk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wi/README.md

<!-- sase:links:end -->

## Description

Proposed by epic land agent sase-uk.land after landing epic sase-uk (A link-traversing
SASE pager). The epic's plan names this explicitly under "Out of scope for v1":
"Migrating the four private selector alphabets ... onto the shared allocator. Worth
doing, unrelated risk; file it as a follow-up from `land`." Not a defect and not caused
by that epic: all four predate it.

sase-uk extended `build_jump_hint_maps` in
`src/sase/ace/tui/actions/navigation/jump_hints.py` with an opt-in prefix-free
variable-width mode over an alphabet with characters excluded, plus the
`PAGER_RESERVED_JUMP_COMMAND_KEYS` constant. Existing fixed-width callers are byte-for-
byte unaffected. That is the allocator these four should be using:

  - `src/sase/ace/tui/modals/runners_modal.py:49`
    `_HINT_CHARS = "123456789abcdefghijklmnopqrstuvwxyz"`
  - `src/sase/ace/tui/modals/agent_neighbor_modal.py:25`
    `_SELECTOR_KEYS = "abcdefghijklmnopqrstuvwxyz"`
  - `src/sase/ace/tui/modals/property_picker_modal.py:24`
    `_FALLBACK_ACCELERATORS = "1234567890abcdefghijklmnopqrstuvwxyz"`
  - `src/sase/ace/tui/modals/agent_workspace_tmux_modal.py:72`
    an inline lowercase/digit list filtered by `_RESERVED_LOWER`

Each hand-rolls its own ordering, its own reserved-key exclusion, and its own overflow
behavior (mostly: run out of keys and stop labeling). Consolidating gives all four the
same digits-first ordering, prefix-free overflow past the single-key budget, and one
place to fix a key-collision bug.

Scope: move each modal onto `build_jump_hint_maps` with its own excluded set, preserving
each modal's existing visible key sequence where the tests assert it, and treat any
behavior difference as a migration bug. Verify with each modal's existing test file plus
`just check`.

Related but not a duplicate: `bead:sase-h1` consolidated three bespoke *entry-jump state
machines* onto `PaneEntryJumpMixin`; this is the *alphabet* half, and it names a
different set of four modals.

---

\## Feature proposal

Move runners_modal, agent_neighbor_modal, property_picker_modal, and agent_workspace_tmux_modal off their private hint alphabets onto build_jump_hint_maps, which sase-uk extended with excluded keys and prefix-free overflow.

Epic sase-uk's plan lists this under 'Out of scope for v1' and directs its land agent to file it: the four modals predate the epic and carry unrelated risk.

## Lineage

```mermaid
flowchart TD
    n0["sase-us: Migrate the four private selector alphabets onto the shared jump-hint allocator [closed]"]
```

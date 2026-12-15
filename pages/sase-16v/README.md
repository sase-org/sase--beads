# Bead: sase-16v — sase-telegram test\_telegram\_submits\_a\_shell\_backed\_gate calls create\_gate with a rowless shell block, refused since c6807d24c

[Bead Pages](../README.md) / sase-16v

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-16n.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-16n.land.md) · **Size:** small
**Created:** 2026-09-23 08:44:03 EDT · **Closed:** 2026-10-26 13:56:44 EDT

## Description

Proposed by phase bead sase-16n.9 (PROPOSED FOLLOW-UP note #1) and triaged by the sase-16n land agent. In the linked sase-telegram repo, tests/test_gate_shell_settlement.py::test_telegram_submits_a_shell_backed_gate fails on a clean tree (sase-16n.9 reproduced with its changes stashed). Root cause: the test builds a custom-kind spec with a shell block (_spec(..., shell=True)) and passes it straight to sase.notification_gates.service.create_gate. Host commit c6807d24c (fix(gate): refuse rowless shell-block custom gates) made validate_gate_spec (src/sase/notification_gates/validation.py:67-70) raise missing_gate_shell_row for any custom spec with a shell block that lacks shell_row_managed=True, which only the gate-shell transaction sets. Fix the test to create the gate through the supported gate-shell path (sase.gate_shell create_gate_shell / transaction) or set shell_row_managed explicitly when it builds its own member row with _make_gate_shell_member; do not weaken the host guard. Then run the sase-telegram check recipe via sase tool run check.

---

\## CI failure

- **Node:** `tests/test_gate_shell_settlement.py::test_telegram_submits_a_shell_backed_gate`

Deterministic host validation refusal: every run of create_gate with a rowless custom shell spec raises missing_gate_shell_row; sase-16n.9 saw it fail identically on a clean sase-telegram tree.

## Notes

[2026-09-27T10:34:49Z · sase-1ab.9] Renamed identifiers (epic sase-1ab): the rowless shell block is now a rowless turn block; create_gate_turn_member / GateTurnSpec / spec["turn"] with turn_row_managed=True.

[2026-09-27T11:21:11Z · sase-1ab.9--1] sase-1ab.9 audit-deploy rename note: create_gate_shell is now create_gate_turn (src/sase/gate_turn/transaction.py:95); _make_gate_shell_member is _make_gate_turn_member; shell_row_managed is turn_row_managed; route specs through sase.gate_turn, not sase.gate_shell. The sase-telegram test path tests/test_gate_shell_settlement.py keeps its pre-rename name.

[2026-10-26T17:56:44Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-telegram 5deb9e0 (2026-09-23) marked the shell spec row-managed, and 0106dc9 renamed the file to tests/test_gate_turn_settlement.py. Against sase HEAD that file passes (with test_custom_gates.py: 37 passed in a throwaway venv layered on the sase venv), and telegram CI is green at af65e20 (3.12/3.13).

## Lineage

```mermaid
flowchart TD
    n0["sase-16v: sase-telegram test_telegram_submits_a_shell_backed_gate calls create_gate with a rowless shell block, refused since c6807d24c [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1ab.6][1] | Check if rowless-block task bead still open per telegram phase | 2 |
| read-by | [agent:sase-1ab.9--1][2] | audit-deploy: need bead body to note renamed turn identifiers | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1ab.6/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ab.9.md

<!-- sase:referenced-by:end -->

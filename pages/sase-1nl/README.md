# Bead: sase-1nl — Sudo receipt credential-shape check rejects command output containing token=

[Bead Pages](../README.md) / sase-1nl

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.134--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.134.md) · **Size:** large
**Created:** 2026-10-23 10:53:26 EDT · **Closed:** 2026-12-12 21:48:31 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1nm][1] | Both are recovery follow-ups from plan:202610/sudo_large_ledger_settlement.md: one unblocks settlement of a completed ledger, the other avoids rerunning after a preserved ledger exists. |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1nm/README.md

<!-- sase:links:end -->

## Description

\## Bug

- **Location:** `src/sase/sudo/models.py::contains_credential_shape` via `validate_sudo_receipt`

A completed sudo runner ledger is rejected with `credential_field_rejected` when any `output_tail` string contains a `password=`, `passwd=`, `passphrase=`, `secret=`, or `token=` substring. The check is correct for argv/env, but it also walks the whole receipt, including command output.

Reproduce by settling a valid `outcome=completed` ledger whose tails include a line such as `token=abc` (common in nft/iptables/ss dumps). Fitting the ledger for the 64 KiB gate budget does not help: validation still refuses, the gate stays pending, and the reviewed commands have already run.

Impact: a successful privileged batch cannot settle, so the successor never sees the ledger and Bryan is left with a pending sudo gate after the work already happened.

---

\## Bug

- **Location:** `src/sase/sudo/models.py::contains_credential_shape`

Settle a completed sudo ledger whose output_tail contains a line such as token=abc; validate_sudo_receipt raises credential_field_rejected and the gate stays pending.

A successful privileged batch cannot settle, so the successor never receives the ledger.

## Notes

[2026-12-13T02:48:31Z · sase-1xe.land] Phase 8, 335ada5f52, plus gap 2 here: credential-shaped output is redacted and the receipt still fits

## Lineage

```mermaid
flowchart TD
    n0["sase-1nl: Sudo receipt credential-shape check rejects command output containing token= [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.3a.cld][1] | Assess validity and impact of candidate task bead for top-10 ranking | 1 |
| read-by | [agent:research.6j.cld][2] | Evaluating bug task beads for ranked fix list | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.3a.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->

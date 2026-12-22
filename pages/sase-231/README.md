# Bead: sase-231 — Gateway audit log records the pairing code when a client swaps the pairing ID and code

[Bead Pages](../README.md) / sase-231

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-230](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-230/README.md) · **Size:** small
**Created:** 2026-12-22 09:11:33 EST

## Description

`pair_finish` in `sase-core` `crates/sase_gateway/src/routes/mobile_handlers.rs` audits a
rejected or expired attempt with `target_id = payload.pairing_id`, copied unchecked from
an unauthenticated request. When a client sends the pairing code in the ID field, the code
is written to `<sase_home>/mobile_gateway/audit.jsonl`. The reference page
`docs/reference/integrations/mobile-gateway.md` says audit records avoid pairing codes.

Root cause: the handler never checks that the value has the shape of an issued ID
(`pair_` plus 32 hex characters, from `crates/sase_core/src/mobile_pairing/crypto.rs`).
Suggested fix: record `target_id` only when it has that shape, else `null`, with a
handler test for a swapped attempt. That also bounds what an unauthenticated caller can
write into the log.

Severity is low: a code expires after five minutes and is useless without its 128-bit
pairing ID. Found while working on sase-230, which fixes the Obsidian form that swapped
the two values.

---

\## Bug

- **Location:** `sase-core crates/sase_gateway/src/routes/mobile_handlers.rs pair_finish`

Start sase_gateway with a throwaway --sase-home, run sase mobile gateway pair against it, then POST /api/v1/session/pair/finish with the code as pairing_id and the ID as code. audit.jsonl gains a pairing_rejected record whose target_id is the six-digit code. Reproduced on gateway 0.46.14 on 2026-12-22.

Pairing codes reach audit.jsonl, against the documented promise. Low severity: codes are short-lived and need their pairing ID.

## Lineage

```mermaid
flowchart TD
    n0["sase-231: Gateway audit log records the pairing code when a client swaps the pairing ID and code [open]"]
```

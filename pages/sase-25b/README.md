# Bead: sase-25b — Remote attention answers report 'applied' when the owner has only accepted them

[Bead Pages](../README.md) / sase-25b

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-25a.final](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.research.sase-25a.final/README.md) · **Size:** small
**Created:** 2026-12-26 19:36:00 EST

## Description

`sase machine attention answer|approve` and the TUI's remote answer path can report success for an answer the owning machine has only accepted, not carried out.

`_result_from_receipt` in `src/sase/dispatch/attention.py` uses `receipt.get("outcome") or "applied"`. A receipt with `state: accepted` and no outcome therefore becomes `applied`. `submit_remote_attention_answer` also reuses stored `accepted` intents through the same function, so retrying with the same key repeats the false success.

Root cause is that one default. An accepted receipt with no outcome should map to a pending or uncertain result, `applied` should need `state: settled` with an explicit outcome, and a stored `accepted` intent needs a way to refresh. Found by research report cdx for sase-25a and reproduced by the lead.

---

\## Bug

- **Location:** `src/sase/dispatch/attention.py:302 (_result_from_receipt); reuse path at line 137`

In the installed sase 0.19.0 environment (code unchanged at ca55737):

    from sase.dispatch.attention import _result_from_receipt as r
    x = r("apollo", {"state": "accepted", "outcome": None}, decision="", reason="")
    print(x.outcome, "|", x.message)

Prints `applied | answer on apollo applied`. Expected a pending or uncertain outcome.


Anyone answering a remote gate from the CLI or TUI can be told an approval took effect when it is still pending or later fails.

## References

- file:explicit:5d45a696b621e7632a7216b8

## Lineage

```mermaid
flowchart TD
    n0["sase-25b: Remote attention answers report 'applied' when the owner has only accepted them [open]"]
```

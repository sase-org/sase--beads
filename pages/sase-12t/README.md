# Bead: sase-12t — sase monitor start --model accepts models the provider rejects; failure surfaces only after the starter is dead, with no inherited-model retry

[Bead Pages](../README.md) / sase-12t

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.research.5.final` · **Size:** medium
**Created:** 2026-09-18 08:26:46 EDT

## Description

'sase monitor start --model codex/gpt-5' (copied from the sase_monitor skill doc's example list) was accepted without validation; the follow-up agent then failed at launch with '400 ... The gpt-5 model is not supported when using Codex with a ChatGPT account' (sase-124.8.4.3.2--1, 2026-09-18 03:10 EDT). A bad model name cannot be fixed by retrying the same request but could be fixed by retrying once with the starter's inherited route (gpt-5.5@xhigh); no such retry exists, and the 03:12 'Wait dependency can never self-resolve' notification is passive. The sase-124 epic chain stalled for the rest of the night. Fix: validate --model against the provider's live catalog and account restrictions while the starter is alive; on a non-retryable launch failure relaunch once with the inherited model; remove codex/gpt-5 from the skill doc examples (use @small).

---

\## Bug

- **Location:** `src/sase/monitor/start.py --model handling; src/sase/xprompts/skills sase_monitor doc --model examples`

sase monitor start --model 'codex/gpt-5' on a ChatGPT-account codex host; starter dies, follow-up 400s at 03:10 EDT with no recovery (artifact ace-run 202609/18, family sase-124.8.4.3.2)

One bad string stalls an entire epic chain overnight; sase-124.8.4.3 is still open with its land waiter gone

## References

- file:explicit:1eb45f0014c7519cc6731e74

## Lineage

```mermaid
flowchart TD
    n0["sase-12t: sase monitor start --model accepts models the provider rejects; failure surfaces only after the starter is dead, with no inherited-model retry [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md

<!-- sase:referenced-by:end -->

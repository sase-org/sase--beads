# Bead: sase-1ek — sase-listen: per-narrator max\_chars config key for OpenAI-compatible (Kokoro-FastAPI) voices

[Bead Pages](../README.md) / sase-1ek

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ✦ feature
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** `bbugyi200.apollo.sase-1e3.land` · **Size:** small
**Created:** 2026-10-01 19:29:41 EDT

## Description

Proposed by sase-1e3.5 (engines phase, PROPOSED FOLLOW-UP #2) and triaged by the sase-1e3 land agent on 2026-10-01. The epic plan's engines contract says the OpenAI adapter's max_chars (default 3,500) is overridable per narrator for Kokoro-FastAPI. The adapter takes a per-call override, but NarratorConfig in src/sase_listen/config.py has no max_chars key, so users cannot set it under narrators.<name>.max_chars. Add the key (positive int, optional), thread it from narrator resolution into EngineLimits for chunk planning, document it in docs/narrators.md (Kokoro profile) and docs/configuration.md, and add config plus planning tests.

---

\## Feature proposal

Add narrators.<name>.max_chars to sase-listen config, threaded into OpenAI-compatible engine limits and pipeline chunk planning, so Kokoro-FastAPI and similar backends can lower the 3,500-char ceiling

Deploying Kokoro is explicitly out of scope for epic sase-1e3 (plan Design decision 8), and the config schema was owned by the scaffold phase, so the engines phase deferred the key

## Lineage

```mermaid
flowchart TD
    n0["sase-1ek: sase-listen: per-narrator max_chars config key for OpenAI-compatible (Kokoro-FastAPI) voices [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1g7.land][1] | Check whether existing narrator chunk-size proposal duplicates content-blocked recovery | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1g7.land/README.md

<!-- sase:referenced-by:end -->

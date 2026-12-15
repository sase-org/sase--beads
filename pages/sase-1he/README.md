# Bead: sase-1he — Host finalizer git-push 500 matches claude retry pattern 'Internal server error' and re-runs the whole agent

[Bead Pages](../README.md) / sase-1he

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0xz](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0xz.md) · **Size:** large
**Created:** 2026-10-07 14:06:41 EDT · **Closed:** 2026-11-19 15:37:05 EST

## Description

Provider retry classification runs over the entire workflow step error string, and that string includes stderr from host-owned finalizers such as `sase stitch create --resume` and git push. Generic provider retry patterns therefore match non-provider failures and trigger full in-process agent re-runs.

Root cause: `handle_workflow_error` passes `str(exc)` for any step failure to `is_retryable_error` / `find_retry_config_for_error`, which do case-insensitive substring matching. Nothing separates a provider/LLM-invocation failure from a host finalizer failure inside the same `Step 'main' failed: …` error.

Possible directions (the worker should choose): classify host finalizer/commit-publish failures with a typed exception or marker that provider retry matching never sees, and let the finalizer's own durable retry (`--resume`) handle it; or scope provider retry matching to provider-invocation output only. Keep real Claude API "Internal server error" retries working.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_exec_retry.py:handle_workflow_error + src/sase/llm_provider/retry_config.py:is_retryable_error (default_config.yml llm_provider.retry.claude.error_patterns)`

Observed 2026-10-07 on `research.3x.final` (project gh_bobs-org__bob-cli, artifacts dir `~/.sase/projects/gh_bobs-org__bob-cli/artifacts/ace-run/202610/07/20261007100742`):

1. Attempt 1 finished its work, then the host commit finalizer failed: `Step 'main' failed: Error: sase stitch create --resume failed for research: ❌ finalize_commit created local commit 99e35dd… but failed before publishing it … git push failed after rebase retries: remote: Internal Server Error … ! [remote rejected] main -> main (Internal Server Error)` (see `attempts/01/attempt_meta.json` → `error_full`).
2. `handle_workflow_error` (`src/sase/axe/run_agent_exec_retry.py`) matched that string against provider retry configs. `is_retryable_error` (`src/sase/llm_provider/retry_config.py`) does a case-insensitive substring match over the whole step error, and the shipped claude retry pattern `"Internal server error"` (`src/sase/default_config.yml`, `llm_provider.retry.claude.error_patterns`) matched GitHub's `remote: Internal Server Error`.
3. The runner waited 60s (claude `wait_times[0]`), snapshotted attempt 1 into `attempts/01/`, and re-ran the entire agent turn in-process with `_RETRY_CONTINUATION_NUDGE` ("Your previous attempt hit a model context limit or transient provider failure…"). `retry_started_at` in `agent_meta.json` records it.

Repro sketch: run `is_retryable_error(<the error_full above>, <merged claude ProviderRetryConfig>)` → True; or unit-test `handle_workflow_error` with a `RuntimeError` whose text contains a finalizer push failure with "Internal Server Error".


A transient host-side publish failure (GitHub 500 on push), which `sase stitch create --resume` could retry by itself, instead costs a full extra LLM agent turn (an Opus turn here, ~5 minutes) and feeds the agent a misleading "provider failure" nudge. The re-run also made the run a retried run, which exposed the separate continuation-replay `missing_parent` fork bug: `research.3x.image` (`#fork:research.3x.final`) then failed at launch. Any provider retry pattern that is a generic HTTP phrase ("Internal server error", "rate limit", "Too Many Requests") can match git/gh/finalizer stderr in the same way.

## Notes

[2026-11-19T20:37:05Z · sase-1tc.land] Fixed by epic sase-1tc phase sase-1tc.2 in 07aedfc8ca: is_host_finalizer_failure (src/sase/llm_provider/retry_config.py:137; typed exception-chain walk over sase.finalizers.* plus host-phrase text fallback) gates handle_workflow_error (src/sase/axe/run_agent_exec_retry.py:347) before retry and usage-limit classification, returning raise with no retry wait or attempt snapshot. Finalizer push-500 and rate-limit stderr no longer retry; a genuine provider 500 still retries. Evidence (sase-1tc.2 notes #1/#3): 5 handle_workflow_error regressions + 9 predicate tests, 4 of 5 fail pre-fix; neighbouring retry suites 53 passed. Lander sase-1tc.land confirmed the code at afb070580a and that later finalizer errors (03a48ab7fc/bd8616817d FinalizerDeclarationError) live under sase.finalizers.* and are covered by construction.

## Lineage

```mermaid
flowchart TD
    n0["sase-1he: Host finalizer git-push 500 matches claude retry pattern 'Internal server error' and re-runs the whole agent [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.4a.cdx][1] | Compare data-integrity and systemic throughput alternatives against the priority shortlist | 1 |
| read-by | [agent:research.4a.gem][2] | candidate evaluation for 7 highest impact task beads | 1 |
| read-by | [agent:research.4a.mus][3] | research next-7 ranking: candidate detail | 1 |
| read-by | [agent:sase-1tc.2][4] | read task bead for retry_scope defect details | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.cdx/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.gem/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.4a.mus/README.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1tc.2/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-1wf — Named workflow retry fallback leaves live model identity at the launch model

[Bead Pages](../README.md) / sase-1wf

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1wd.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1wd.land.md) · **Size:** medium
**Created:** 2026-12-02 10:34:58 EST

## Description

Proposed by sase-1wd.4 note #1 and explicitly deferred by plan:202612/capacity_row_models.md. At master 9c3ca52d9b, handle_workflow_error switches SASE_MODEL_OVERRIDE and writes RetryState/retry_started_at, but does not update the live model/llm_provider/reasoning_effort identity in agent_meta. A local isolated invocation with max_retries=0, a matching synthetic transient error, launch identity claude/opus@xhigh, and fallback agy/gemini-3.8-flash-high returned continue with the agy override while agent_meta still contained opus/claude/xhigh. Continuation capture, usage-limit side effects, and workspace preparation were stubbed; the real fallback branch and metadata writer ran. Named multi-step workflows keep this stale display identity until finalize; anonymous invocation reconciliation is separate. Update the recorded effective identity through the existing launch-selection/metadata writer when the fallback actually switches, keeping model/provider/effort and alias provenance coherent and preserving exec_llm_provider attribution, retry guards, and immutable attempt history. Add a named-workflow fallback regression that observes metadata before finalization and an anonymous-path regression. Scope is medium: known omission at one retry transition plus invocation/finalization parity. Duplicate searches across statuses and the last-week sweep found no matching task; active sase-n4.5.2 owns execution-provider error attribution and sase-1tc.2 owns host-error retry guards, not this omission. Blame dates the unchanged fallback assignment to March 27, before those epics.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_exec_retry.py:handle_workflow_error fallback branch (lines 542-563 at 9c3ca52d9b)`

Use tests._axe_run_agent_exec_retry_helpers.make_ctx/make_state in a temporary directory. Seed agent_meta with model=opus,llm_provider=claude,reasoning_effort=xhigh. RetryTracker uses ProviderRetryConfig(max_retries=0,error_patterns=[transient test failure],wait_times=[0],fallback_model=agy/gemini-3.8-flash-high). Stub continuation capture and usage-limit/staged-handoff side effects; call the real handle_workflow_error(RuntimeError(transient test failure),...). It returns continue and sets SASE_MODEL_OVERRIDE=agy/gemini-3.8-flash-high, but reading agent_meta still yields opus/claude/xhigh.

Live model labels and capacity views misidentify named multi-step workflow retries until finalization, hiding the fallback cost/provider.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wf: Named workflow retry fallback leaves live model identity at the launch model [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Evaluating bug task beads for ranked fix list | 2 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->

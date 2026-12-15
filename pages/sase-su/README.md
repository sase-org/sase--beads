# Bead: sase-su — Drain stranded agents when an LLM provider is disabled

[Bead Pages](../README.md) / sase-su

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0ce](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0ce.md) · **Assignee:** `sase-su.land`
**Created:** 2026-08-24 10:29:12 EDT · **Closed:** 2026-08-24 16:34:33 EDT
**Plan:** [202608/provider\_drain.md](https://github.com/sase-org/sase--plans/blob/main/202608/provider_drain.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/provider_drain.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/provider_drain.md

<!-- sase:links:end -->

## Description

Disabling a provider — automatically on a usage limit or by hand in Launch Control — relaunches the agents that provider stranded, and says exactly what moved and what did not.

## Notes

[2026-08-24T15:50:21Z · 0ci] DISCOVERED ISSUE: just check fails at lint (symvision) on a clean master tree (HEAD 1b2381366) unrelated to this epic's own diff. The Justfile's _lint-symvision recipe still passes --epic-symbol "sase-su.2(plan_provider_drain)" and --epic-symbol "sase-su.2(execute_provider_drain)" (lines 338-339), but symvision now reports: "symbol 'plan_provider_drain' is already properly used. Remove this unnecessary --epic-symbol entry." and the same for execute_provider_drain. Unlike the closed-bead stale-entry pattern (sase-o7), sase-su.2 is still IN_PROGRESS — these two symbols were apparently already wired up to a real non-test consumer by phase sase-su.1's landing commit (bf3206b8f), making the phase-2 exemption entries redundant from the start. Reproduced with: just install && SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop <full --epic-symbol whitelist from Justfile>. I hit this while implementing an unrelated approved plan (202608/coder_xprompt_plan_ref.md); confirmed via git status/git log that I did not touch the Justfile. Whichever phase (sase-su.2) actually consumes plan_provider_drain/execute_provider_drain should drop these two now-unnecessary --epic-symbol entries from the Justfile before it or the epic closes.

[2026-08-24T20:34:33Z · sase-su.land] LANDED epic sase-su (provider drain) at HEAD ad9ed74af.

VERIFIED (step 1). Read all five phase beads, every note, the linked plan
(plan:202608/provider_drain.md), and the five epic commits (bf3206b8f engine,
f13361ca3 CLI, d06d268ea auto-drain, 54ede7fa5 ACE prompt, ad9ed74af docs+e2e),
then read the shipped source rather than trusting the phase reports. Confirmed
against the plan's acceptance list:

- Engine (sase.agent.provider_drain + _drain_types/_drain_selection/
  _drain_planning/_drain_execute) is read-only in planning and never raises for
  one bad row. Selection honours effective-provider precedence
  (exec_llm_provider else listed llm_provider), the 300s FAILED grace window
  gated on detect_usage_limit(), least-progress-first ordering, and drops
  monitor / QUESTION-ANSWERED / caller rows as reported skips.
- Route classification really does go through plan_launch_units(), which
  resolves with consume=False and so does not advance a pooled cursor.
  plan_agent_restart() rebuilds from raw_xprompt.md, so an alias-spelled prompt
  reroutes and a pinned provider/model prompt is honestly reported stranded
  instead of guessed onto a substitute.
- `sase agent drain` matches the plan's exit contract (0 drained/previewed,
  2 refused with nothing changed, 1 at least one move failed after execution
  started); --help confirms -j/-l/-m/-n/-y plus the -Q/-R operation sidecars.
- Exactly one notification per disable window in both paths: _notify_or_drain()
  notifies inline unless flag+relaunch+hard, and falls back to the inline
  notification when submit_proc_request raises; the drain proc sends its one
  enriched notification from run_agents_drain's finally-block report_fn.
- ACE prompt computes its preview off the event loop in the provider-routing-write
  worker, stays silent on an empty preview / soft disable / flag off, and
  re-plans inside the proc rather than acting on the stale preview. Its
  concurrency key provider-drain:<provider> matches the automatic path's, so the
  two dedup against each other; the site is registered in the proc-producer
  inventory.
- Flag provider_drain is a real beta flag with removal bead sase-sx (left open
  by design). No new durable state: results live in the proc result envelope.
- Ran the drain suites myself: 115 tests across
  test_agent_provider_drain_{selection,plan,execute}, test_agent_drain_cli,
  test_agent_drain_usage_limit_report, test_ops_agent_drain_notify,
  test_llm_provider_usage_limit_disable, test_models_panel_provider_modal and
  ace/tui/test_provider_drain_prompt_panel -- all pass.
- The epic bead's own DISCOVERED ISSUE (redundant sase-su.2 --epic-symbol
  entries) was addressed: f13361ca3 removed both Justfile lines, and
  `sase bead epic-symbols sase-su` reports no entries.

INTEGRATED (step 2). Reviewed all 20 non-epic commits that landed between
bf3206b8f~1 and HEAD and every file they touch that intersects the drain's
surface. Findings, all already-integrated with no code change required:

- b59b04651 (reserve pooled alias selections at launch) is the only one that
  could have broken the drain. It does not: launch_guard._resolve_candidate
  calls resolve_launch_selection(consume=False), so drain planning still never
  consumes a pool cursor, and the reservation now published in agent_meta.json
  makes a STARTING/WAITING row's provider MORE reliable for _matches_provider,
  not less.
- 1b2381366 (deterministic family-root kill-and-edit name reuse) changed
  sase.agent.names, which the drain reaches only through plan_agent_restart;
  the restart refusal set is unchanged (not_found, no_prompt, multi_segment,
  fanout, container, identity, name_not_reusable, preflight) and the drain
  passes every reason through verbatim, so the fix is inherited.
- aeae0bb8f (base_env through standalone proc launch runtime) and 2a139761e
  (suppress clean proc admission notifications) both act on the generic proc
  path the drain submits into; the drain benefits with no drain-specific
  branch. tests/test_launch_proc_runtime.py + the direct-typed-launch node all
  pass here.
- No non-epic commit touched notifications/senders.py after d06d268ea, and the
  soft-enable path in _launch_provider_guard.py still writes only soft
  disables, so it correctly never prompts.
- Nothing landed that duplicates the drain or that should now call it.

COMBINED-TREE VERIFICATION. `just check`: every gate green through terminology,
then RED at lint (symvision) -- see below. `sase validate`: all seven checks ok.
Full `just test` on this tree: 2 failed, 36822 passed, 13 skipped (24m24s).
Neither failure is this epic's.

FOLLOW-UP OUTCOMES (every PROPOSED FOLLOW-UP from the child beads, plus what I
found myself):

1. sase-su.2 and sase-su.4 both proposed "repair home memory init drift"
   (init memory --check wanting 7 refreshes + unreferenced
   sase/memory/obsidian.md). DECLINED -- no longer reproducible.
   `.venv/bin/sase validate` now reports `ok init memory --check` along with
   every other SASE validation check. Nothing to file.
2. sase-su.2 proposed triaging full-suite fallout: plan-approval scheduling
   failures (already passed on its own rerun) and
   tests/test_core_finalizer_facade.py::test_finalizer_facade_round_trips_deferred_instance_result
   against a linked-core/Python deferred-result schema skew. DECLINED --
   verified fixed: tests/test_core_finalizer_facade.py is 4 passed here.
3. sase-su.3 proposed a flake/ci triage for the 7 tests/test_launch_proc_runtime.py
   nodes plus tests/test_direct_typed_launch.py::test_isolated_direct_bash_proc_settles_without_agent
   ("proc supervisor died without acknowledging startup"). DECLINED -- verified
   fixed: all 11 of those nodes pass here. It was the environment flakiness that
   phase suspected, and it has cleared.
4. sase-su.5 proposed triaging its 3 full-run failures. Two are gone: both
   tests/completion/test_snapshot.py drift nodes now pass (5 passed), so no CLI
   completion drift survives the epic's parser change. The third,
   tests/test_config_schema.py::test_default_config_matches_public_schema
   ("finalizers.instances.commit.refusal: 'defer' is not one of ['fail']"),
   still fails -- but it is not ours: 2b046b174 set `refusal: defer` in
   default_config.yml without widening the enum in
   src/sase/config/sase.schema.json, and d06d268ea's schema edit was a
   different subtree that landed before it. NOT FILED as a new task: it is
   already recorded as a DISCOVERED ISSUE on active epic sase-sp (note by 0cq,
   2026-08-24T18:41:35Z), which owns the deferral/refusal config schema.
5. Found myself: `just check` is red at lint (symvision) on this tree with three
   unused public symbols -- AuthenticatedFinalizerPlan in
   src/sase/finalizers/plan.py, configured_instance_from_json and
   configured_instance_to_json in src/sase/finalizers/config.py -- introduced by
   the non-epic commit 43f4538f8. NOT FILED: task sase-t4 already covers it
   exactly and was closed done by sase-sp.land at 19:52Z with a fix; that fix is
   simply not pushed to master yet. It is also a DISCOVERED ISSUE note on
   sase-sp (0cw, 19:12:55Z). Adding a third record would be noise. No sase-su
   symbol appears in the symvision failure and
   `sase bead epic-symbols sase-su` is empty, so the epic's own whitelist
   obligation is discharged.
6. Found myself and FILED: task sase-t7 (flake, small, ready) --
   tests/test_provider_disable.py::test_facade_try_disable_one_winner_under_process_contention
   failed once in the full parallel lane and passed 5/5 serially on this exact
   tree. sase-su changes no provider-disable code (that module and its test were
   last touched by 4d945b1cd). Root cause recorded on the bead: the test gates
   six spawned interpreters on a 2s start-file poll and a 10s communicate
   timeout, neither of which survives concurrent load. Linked related to
   sase-n4.5.4, whose phase .1 owns the first-writer facade the test covers.

REMAINING WORK: none for this epic. Both still-red gates are owned elsewhere
(sase-sp for the symvision and schema failures, sase-t7 for the flake), so no
child epic was planned.

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-su.1](sase-su.1.md) | Provider-drain planning and execution engine | ✓ closed | medium | 2026-08-24 | 1 | 1 |
| [sase-su.2](sase-su.2.md) | sase agent drain command and durable operation | ✓ closed | medium | 2026-08-24 | 1 | 1 |
| [sase-su.3](sase-su.3.md) | Automatic drain on a usage-limit disable | ✓ closed | medium | 2026-08-24 | 1 | 2 |
| [sase-su.4](sase-su.4.md) | Launch Control relaunch prompt after a manual disable | ✓ closed | medium | 2026-08-24 | 1 | 1 |
| [sase-su.5](sase-su.5.md) | End-to-end drill and reference documentation | ✓ closed | small | 2026-08-24 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-su: Drain stranded agents when an LLM provider is disabled [closed]"]
    n1["sase-su.1: Provider-drain planning and execution engine [closed]"]
    n2["sase-su.2: sase agent drain command and durable operation [closed]"]
    n3["sase-su.3: Automatic drain on a usage-limit disable [closed]"]
    n4["sase-su.4: Launch Control relaunch prompt after a manual disable [closed]"]
    n5["sase-su.5: End-to-end drill and reference documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n2
    n2 -.-> n3
    n2 -.-> n4
    n3 -.-> n5
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-su.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.1/README.md) | [sase-su.1](sase-su.1.md) | 1 |
| [bbugyi200.athena.sase-su.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.2/README.md) | [sase-su.2](sase-su.2.md) | 1 |
| [bbugyi200.athena.sase-su.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.3/README.md) | [sase-su.3](sase-su.3.md) | 2 |
| [bbugyi200.athena.sase-su.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-su.4/README.md) | [sase-su.4](sase-su.4.md) | 1 |
| [bbugyi200.athena.sase-su.5](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-su.5.md) | [sase-su.5](sase-su.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`bf3206b`](https://github.com/sase-org/sase/commit/bf3206b8f02c7f5ced964c93ff8574c2d734b5d4) | feat(agent): add provider-drain planning and execution engine | [sase-su.1](sase-su.1.md) | 2026-08-24 11:31:49 EDT |
| sase | [`f13361c`](https://github.com/sase-org/sase/commit/f13361ca35d7d996580e1d481582ef237ab83202) | feat(agent): add provider drain command | [sase-su.2](sase-su.2.md) | 2026-08-24 12:19:57 EDT |
| sase | [`d06d268`](https://github.com/sase-org/sase/commit/d06d268ea6a49822adbe4bebd81518690c667431) | feat(llm): auto-drain a hard-disabled provider on a usage-limit trip | [sase-su.3](sase-su.3.md) | 2026-08-24 13:17:49 EDT |
| sase--agents | [`sase--agents@bfcb50f`](https://github.com/sase-org/sase--agents/commit/bfcb50f4f509d99d47972851c0b624a842b22cf7) | chore(agents): archive sase-su.3 turn prompt record | [sase-su.3](sase-su.3.md) | 2026-08-24 13:18:52 EDT |
| sase | [`54ede7f`](https://github.com/sase-org/sase/commit/54ede7fa5d078fcdd51ace041b04e5bcfdf530b5) | feat(ace): prompt provider drain relaunch after disable | [sase-su.4](sase-su.4.md) | 2026-08-24 13:27:57 EDT |
| sase | [`ad9ed74`](https://github.com/sase-org/sase/commit/ad9ed74aff241bc7101a8014210b5acb2e8cefde) | docs(ace,llms): document provider drain end-to-end and add fakey e2e drain tests | [sase-su.5](sase-su.5.md) | 2026-08-24 15:27:05 EDT |

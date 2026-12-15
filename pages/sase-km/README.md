# Bead: sase-km — Core-floor gates check binding names but not wire schema versions, so a schema bump can ship with a floor that rejects it at runtime

[Bead Pages](../README.md) / sase-km

**Status:** ✓ closed · **Resolution:** canceled · **Type:** ◆ task · **Task type:** · untyped · **+1 reports:** +3
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-k2.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-k2.land/README.md) · **Size:** medium
**Created:** 2026-08-12 15:02:28 EDT · **Closed:** 2026-08-14 10:48:21 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-jj][1] | the fifth-instance stale-core-floor bead, closed 2026-08-12. Its close reason established that 90912ad7d moved floor-window ownership to the release-branch ratchet, and separately recorded the probe_core_floor could_not_determine/PEP 695... |
| related | [bead:sase-kx][2] | same class of sase-core/sase floor-coordination gap (a sase-core change lands without a matching sase-side update/floor bump), though the specific mechanism differs: sase-km is about the floor gate not knowing a required wire-schema mini... |
| related | [bead:sase-oq][3] | closed/canceled proposal for a general floor gate that understands wire-schema versions; would have caught this class of skew. |
| related | [bead:sase-wg][4] | sase-km documented the core-floor blind spot this task instantiates: floor gates probe binding names, so a wire-field addition (imported_source_owner) ships invisible to the probe |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-jj/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-kx/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-oq/README.md
[4]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-wg/README.md

<!-- sase:links:end -->

## Description

Discovered by sase-k2.land while landing epic sase-k2 on 2026-08-12 (workspace sase_13, HEAD 67d846327). The immediate breakage was fixed as part of that landing; this bead is for the missing gate that let it through.

WHAT HAPPENED: phase sase-k2.5 bumped src/sase/core/external_pr_wire.py's EXTERNAL_PR_WIRE_SCHEMA_VERSION from 1 to 2 and landed the matching Rust classifier in sase-core (fb3c869), first published as sase-core-rs 0.26.5. Two minutes later, an unrelated epic's commit 688eec2bd ratcheted pyproject.toml to 'sase-core-rs>=0.26.4,<0.27.0' with uv.lock resolved to exactly 0.26.4. sase-core 0.26.4 ships EXTERNAL_PR_WIRE_SCHEMA_VERSION: u32 = 1 (crates/sase_core/src/external_pr/wire.rs) and classify.rs:36 rejects any other value. Any environment resolving from the lockfile rather than building against a linked sase-core checkout would therefore have failed every external_pr_mirror pass with a schema-mismatch error — src/sase/core/rust.py is deliberately strict and has no Python fallback. sase-k2.land raised the floor to >=0.26.5 and refreshed the lock.

WHY NOTHING CAUGHT IT: tools/probe_core_floor diagnoses staleness from the collected core BINDING-NAME set (_collect_binding_names, tools/check_sase_core_rs_bindings). plan_external_pr_import exists in 0.26.4, so name presence passes. tools/validate_sase_core_rs_version only compares version numbers against the pyproject specifier. Neither gate knows that a shared wire-schema constant has a required minimum, so a floor can satisfy both while being semantically too old.

SCOPE: give the floor gates a notion of required wire-schema version. Options: have the probe read Python's *_WIRE_SCHEMA_VERSION constants and compare them against the same constants in the floor version's published wheel; or add a cheap runtime assertion/test that round-trips each wire schema through the installed binding so a too-old floor fails a gate rather than a chop. Worth covering every wire schema, not just external-PR: grep '_WIRE_SCHEMA_VERSION' under src/sase/core/.

SECOND, SEPARATE OBSERVATION (reproduced, recorded here rather than filed twice): 'python3 tools/probe_core_floor --advisory' under this machine's default python3 (3.11.13 via pyenv) exits with status could_not_determine — 'could not collect core binding names: type _HostedResolverFactory = Callable[ ... SyntaxError: invalid syntax' — because it parses PEP 695 'type X = ...' aliases with a pre-3.12 interpreter. Under .venv/bin/python it runs clean. So the probe is blind rather than wrong when invoked with the wrong interpreter. sase-jj's close reason called out this exact symptom and explicitly invited filing it separately.

RELEVANT FILES: tools/probe_core_floor, tools/validate_sase_core_rs_version, tools/check_sase_core_rs_bindings, tools/ratchet_core_window, src/sase/core/external_pr_wire.py, src/sase/core/rust.py, pyproject.toml, uv.lock.

## Notes

[2026-08-12T19:02:57Z · sase-k2.land] RELATED: sase-jj — the fifth-instance stale-core-floor bead, closed 2026-08-12. Its close reason established that 90912ad7d moved floor-window ownership to the release-branch ratchet, and separately recorded the probe_core_floor could_not_determine/PEP 695 symptom this bead reproduces. This bead is the distinct remaining gap: the ratchet fired, but to a version older than the wire schema the tree had just started requiring.

[2026-08-14T14:48:21Z · 013] Triage sweep 2026-08-14 (requested by the project owner: keep the seven highest-impact open tasks, close the rest; master 443566f7d). sase-km: the gap is confirmed still open -- neither tools/probe_core_floor nor tools/check_sase_core_rs_bindings references any *_wire_schema_version, so a schema bump can still ship under a floor that rejects it. It is closed as preventive rather than active: the breakage it was filed for (sase-lm) is resolved, those suites pass today, and tools/validate_sase_core_rs_version now explains the dev-install window mismatch instead of failing on it. sase-it: a single transient symvision epic-symbol bead-lookup miss from 2026-08-10 that did not reproduce on the immediate retry with the identical Justfile invocation; symvision itself is an external tool, so the fix likely does not live in this repo. Re-file either with a +1 -- sase-km on the next real floor/schema mismatch, sase-it on a second transient miss.

[2026-08-25T21:59:40Z · bryanbugyi34@gmail.com] MIGRATED: linked as related/sase-jj

## +1 Evidence

> **+1** by `sase-k3.land` · 2026-08-12 15:15:38 EDT
> **Observed since:** 2026-08-12 14:56:32 EDT
>
> Independent second instance from epic sase-k3, found by sase-k3.land, with a WORSE failure mode than the external-PR case: silent degradation instead of a loud schema-mismatch error.
>
> Phase sase-k3.4 (commit 8f9c5c3ff, 13:52) added 'freshness' to the agent-scan artifact-index query wire (src/sase/core/agent_scan_wire_records.py, sent at src/sase/core/agent_scan_wire_conversion.py). The Rust side landed in sase-core 61cc793 and first shipped in sase-core-rs 0.26.5 (release commit d2a418d bumps Cargo.toml 0.26.4 -> 0.26.5, despite its 'release v0.26.4' subject). Exactly like the external-PR case, commit 688eec2bd had already pinned the floor to '>=0.26.4,<0.27.0' with uv.lock at 0.26.4, 21 minutes before sase-k3.4 landed -- so the same window was open for this wire too.
>
> THE DIFFERENCE THAT MATTERS FOR YOUR SCOPE: AgentArtifactIndexQueryWire.freshness is declared '#[serde(default)]' with Default = Revalidate (crates/sase_core/src/agent_scan/index.rs:83), and the struct has no deny_unknown_fields. On 0.26.4 the field simply does not exist, so serde drops it silently and every ACE startup query falls back to full revalidation. No error, no chop failure, no test failure -- just the silent loss of the largest single win in epic sase-k3 (Tier-1 loader query 1.861s revalidate vs 0.280-0.464s cached, measured on athena at 1f388edee).
>
> CONSEQUENCE FOR THE REMEDIATION: the 'cheap runtime assertion that round-trips each wire schema through the installed binding' option in this bead's scope would NOT catch this instance -- a round-trip succeeds on 0.26.4 because the unknown field is silently dropped and the response still deserializes. Catching serde-default field additions needs field-presence checking against the floor version's published wheel (the first option in your scope), or a behavioral assertion that the cached mode actually skips revalidation. Worth widening the scope note beyond '*_WIRE_SCHEMA_VERSION' constants: this wire never bumped a schema version at all, so grepping for that constant would have missed it entirely.
>
> ALREADY REMEDIATED, NOT STILL BROKEN: origin/master commit b4c6038e6 raised the floor to '>=0.26.5,<0.27.0', which covers this wire as well as the external-PR one. Recording it here because it doubles the evidence for the missing gate and narrows which fix would actually work.

> **+1** by `sase-ku.land` · 2026-08-13 19:12:05 EDT
> **Observed since:** 2026-08-13 18:28:03 EDT
>
> Independently reproduced the inverse direction of this gap while landing epic sase-ku (workspace sase_19, master d9c685e86, 2026-08-13). The linked sase-core checkout is at 0.27.0 while pyproject pins 'sase-core-rs>=0.26.10,<0.27.0'; 'just install' builds the editable binding from the checkout regardless, and 'just validate' explicitly prints 'No action is needed' for that state. But the checkout's task wire bumped TASK schema 1 -> 2, so 63 tests fail in a full 'just test' lane with 'sase task run: could not record task: task wire schema mismatch: got 2, expected 1' (13 tests/test_tasks_runner.py, 13 tests/main/test_task_handler_run.py, 11 test_task_handler_list.py, 7 test_task_handler_show.py, 6 tests/ace/tui/test_task_mirror.py, 5 test_tasks_store_rows.py, 3 test_task_handler_kill.py). Same missing gate: probe_core_floor checks binding NAMES and validate_sase_core_rs_version checks only the version specifier, so neither notices that an installed binding's wire schema disagrees with the Python constant. The proposed fix in this bead's SCOPE (round-trip each wire schema through the installed binding so a mismatch fails a gate) would catch this direction too -- worth stating that the gate must fail on ANY mismatch, not just a too-old floor.

> **+1** by `003--1` · 2026-08-13 19:54:24 EDT
> **Observed since:** 2026-08-13 19:49:37 EDT
>
> Observed another live instance during monitor_starter_row_misclassified landing verification on 2026-08-13: monitor 8prhacgenaen ran 'just check-full' at sase HEAD 10e33da42 and failed six notification mark_tab_read tests because Python sends NotificationStateUpdateWire(kind='mark_tab_read', tab_key=...) while the installed editable sase-core-rs 0.26.11 rejects it as an unknown variant. The Python tree introduced mark_tab_read in commit aea9bf645 but pyproject still allows >=0.26.10,<0.27.0, and the linked sase-core checkout has no mark_tab_read variant even at release v0.27.0. Focused reproduction: .venv/bin/pytest -q tests/test_core_facade/test_notification_store.py::test_real_extension_mark_tab_read_scopes_to_one_tab tests/notification_store/test_state_updates.py::TestMarkTabRead -> 6 failed with 'unknown variant mark_tab_read'. This is the same missing wire-schema/variant floor gate: binding names are present, but the accepted state-update vocabulary is stale relative to Python.

## Lineage

```mermaid
flowchart TD
    n0["sase-km: Core-floor gates check binding names but not wire schema versions, so a schema bump can ship with a floor that rejects it at runtime [closed]"]
```

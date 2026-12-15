# Bead: sase-1sb — Security and robustness audit fixes

[Bead Pages](../README.md) / sase-1sb

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1bk](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1bk.md) · **Assignee:** `sase-1sb.land`
**Created:** 2026-11-11 17:38:52 EST · **Closed:** 2026-11-12 20:26:28 EST
**Plan:** [202611/security\_bug\_audit\_fixes.md](https://github.com/sase-org/sase--plans/blob/main/202611/security_bug_audit_fixes.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202611/security_bug_audit_fixes.md][1] | derived from the plan's `bead_id:` frontmatter field |

_Plus 5 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--plans/blob/main/202611/security_bug_audit_fixes.md

<!-- sase:links:end -->

## Description

Verified injection, traversal, privilege-gap, and state-corruption bugs from the codebase audit are fixed with regression tests

## Notes

[2026-11-12T10:30:31Z · sase-1sb.2.1.land] DISCOVERED ISSUE: Triaged PROPOSED FOLLOW-UP from sase-1sb.2.1.3 note #1 through /sase_new_task. The reported test_concurrent_edit_lock_acquisition_has_one_owner flake has a deterministic production race in phase sase-1sb.5's acquire_edit_lock: O_EXCL publishes an empty inode before os.write fills PID/token; a second contender reads None, treats that in-flight publication as stale, unlinks it, and acquires its own inode. Delaying only the first writer until the second acquisition returns yields ['first:owner', 'second:owner'] on ea4121387b. No real project state touched. Reproduction source/output: file:explicit:f7ff68994727a64108f4cdd2. Same-type and all-type searches and last-week task sweeps found no duplicate. This active epic has a direct causal link via .5, so no standalone task was created. Reject quarantine/retry as the remedy; fix atomic ownership publication/stale reclamation and cover the deterministic interleaving. The trust child .2.1 does not own this lock repair; leave it for this security epic's landing.

[2026-11-12T22:26:11Z · sase-1sb.land] LANDING AUDIT + FOLLOW-UP TRIAGE (sase-1sb.land): NOT READY TO CLOSE. Two epic-caused defects remain; a tale will fix them and close the epic.

Verified: all 7 phases plus nested child epic sase-1sb.2.1 (4 phases) are closed; every child note was read. All three DECISIONS are honored: provenance (SASE_PROMPT_AUTHORSHIP gate in preprocess_prompt_late, macros still expand); digest_trust (sase-1sb.2.1, sunset flag local_config_command_trust, retire task sase-1sc); autoquote (shlex-quoting Jinja env with a | raw opt-out, WORD [A-Za-z0-9._-]+, AGENT allows a leading @). Source checks: linked/sidecar clone dirs use require_safe_path_component and the five log helpers use sase_project_dir; CheckoutMarker validates its fields; git revisions are validated and push uses --end-of-options; AGENT_ENV_VARS includes SASE_AGENT_NAME; MRU/hook/command/axe JSON writes are atomic, with flock on the MRU and append_error; the chat-catalog cache re-raises OperationalError and uses a 5s busy timeout; _migrate_issue_types drops _issues_new first; init_db closes its connection on failure. The test_db_migrations split (51466616d2) kept the restart regression in test_db_migrations_rebuild.py. epic-symbols: none.

REMAINING EPIC WORK:
(1) sase-1sb.5 edit-lock ownership race (DISCOVERED ISSUE note #1) is still on master 2b53bb0c7f. A deterministic probe that delays the first writer's os.write until a second acquire returns gives ['first:owner', 'second:owner']: an O_EXCL file is visible empty, _read_edit_lock returns None, and the contender reclaims it as stale. release_edit_lock also unlinks unconditionally, so a reclaimed owner can delete its successor's lock.
(2) sase-1sb.1 regression: render_prompt_template replaces only the first occurrence of each placeholder (str.find), so a prompt template that interpolates {{ step._raw }} twice leaves a literal __SASE_MODEL_OUTPUT_<nonce>_0__ token in the prompt. Verified by probe.

INTEGRATION: reviewed every non-epic commit since 6cdb74c3e6, including d0dc942c16's siblings, 1087ccd7f1 continuation provenance, the auto-restart launcher resubmit (7665654aaa/d237c84204), a49dac15ca monitor follow-up, and the processor/config/loader/migration-test splits. 1087ccd7f1 tracks authored-request capture text, not command-substitution authorship, so there is no conflict. The healer relaunch passes origin=generated, so with_launch_provenance stamps authorship=agent (fail-closed; accepted). No new multi-writer state or project-dir joins bypass the epic's helpers. No core drift affects the epic.

FOLLOW-UPS:
- sase-1sb.5 note #1 (TUI x-row lifecycle flake): duplicate of sase-1sg (same test, same line-274 signature, confirmed in ToolRun 9fc932a5 stdout). +1 recorded, no new task.
- sase-1sb.7 note #1 (sase-core issue_type_migration_sql lacks the DROP guard): verified at schema.rs:92 (sase-core 3416e4e2) and reproduced ("table _issues_new already exists"). Not epic-caused, and no causal active epic, so new task sase-1sm (bug, small, ready).
- sase-1sb.2.1.3 note #1 (edit-lock flake): previously routed to this epic as DISCOVERED ISSUE note #1; it is remaining work item (1). Quarantine/retry declined because the race is real.
- Landing discovery: structured prompt-step outputs, _data, loop join:text, and step outputs carrying agent-writable state (e.g. sync.yml's branch_name) still reach host $(cmd) in human-launched workflows. Probe: field/_data/loop executed, _raw protected. This predates the epic and is outside the audited _raw/_response scope, and fixing it needs a design that keeps prompt_part macro expansion (with_q_and_a/with_feedback) and Jinja conditionals working, so new task sase-1sn (bug, large, ready). The placeholder conditional/filter semantics are recorded there as design context.
- Plan out-of-scope item (sase-github _run_shell / ext:: remotes): already filed as sase-1sa; nothing new.
- No parent bead on sase-1sb.

[2026-11-13T00:14:39Z · sase-1sd.land] DISCOVERED ISSUE (corroboration from the sase-1sd landing): phase sase-1sd.1--1 (note #6) saw tests/ace/changespec/test_edit_lock.py::test_concurrent_edit_lock_acquisition_has_one_owner fail once in full check run cdb14e97a0880c9de1127a1bd78bcdf6 on base ea4121387b. The failure was the busy.wait(timeout=2) bound under full-lane load, and the whole file passed 15/15 in isolation. The sase-1sd.1 diff touched only patch_sync.py, workspace_handler_context.py, and test_project_ref_canonicalization.py. This is the same node this epic already owns as remaining work item (1), the acquire_edit_lock O_EXCL empty-inode race from sase-1sb.5 (6cdb74c3e6). No new task was created.

[2026-11-13T01:26:28Z · sase-1sb.land--2] Landing closeout: audit verified all 7 phases plus nested child epic sase-1sb.2.1 closed with DECISIONS honored (provenance, digest_trust, autoquote). Fixed (1) sase-1sb.5 edit-lock ownership race in src/sase/ace/patch/locking.py — atomic publish via temp-file + os.link (O_EXCL fallback), unparseable-lock sentinel with 5s grace, owner-only release; regression tests in tests/ace/changespec/test_edit_lock.py cover deterministic interleave and stale-reclamation. Fixed (2) render_prompt_template placeholder leak in src/sase/macro/workflow_executor_utils.py — replace all occurrences per placeholder (was first-only); regression test in tests/test_prompt_authorship_safety.py covers repeated placeholder interpolation. Passing check: b719f65305c62c1597e15a96bd3e6579 (just check, exit 0). Triage: verdict pass, KIND none, KNOWN 0, FLAKY 0. epic-symbols: none (empty, added none keyed to sase-1sb).

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-1sb.1](sase-1sb.1.md) | Stop $(cmd) execution in agent-authored prompt text | ✓ closed | medium | 2026-11-11 | 1 | 1 |
| [sase-1sb.2](sase-1sb.2.md) | Trust-gate command-bearing project-local config | ✓ closed | large | 2026-11-11 | 0 | 0 |
| [sase-1sb.3](sase-1sb.3.md) | Path-component validation for repo clone dirs and project log paths | ✓ closed | medium | 2026-11-11 | 1 | 1 |
| [sase-1sb.4](sase-1sb.4.md) | Shell-quote workflow interpolations, validate git refs, fix agent-guard parity | ✓ closed | medium | 2026-11-11 | 1 | 1 |
| [sase-1sb.5](sase-1sb.5.md) | Fix patch-lock fd double close and edit-lock acquisition races | ✓ closed | small | 2026-11-11 | 1 | 1 |
| [sase-1sb.6](sase-1sb.6.md) | Atomic writes and locking for MRU, history, and axe error state | ✓ closed | medium | 2026-11-11 | 1 | 1 |
| [sase-1sb.7](sase-1sb.7.md) | Chat-catalog cache lock handling and bead migration idempotency | ✓ closed | small | 2026-11-11 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-1sb: Security and robustness audit fixes [closed]"]
    n1["sase-1sb.1: Stop $(cmd) execution in agent-authored prompt text [closed]"]
    n2["sase-1sb.2: Trust-gate command-bearing project-local config [closed]"]
    n3["sase-1sb.2.1: Digest-pinned trust for project-local commands [closed]"]
    n4["sase-1sb.2.1.1: Define the Rust local-command trust contract [closed]"]
    n5["sase-1sb.2.1.2: Persist trust and add human acknowledgment commands [closed]"]
    n6["sase-1sb.2.1.3: Enforce trust for merged config and file hooks [closed]"]
    n7["sase-1sb.2.1.4: Enforce trust for local macro workflows and finish integration [closed]"]
    n8["sase-1sb.3: Path-component validation for repo clone dirs and project log paths [closed]"]
    n9["sase-1sb.4: Shell-quote workflow interpolations, validate git refs, fix agent-guard parity [closed]"]
    n10["sase-1sb.5: Fix patch-lock fd double close and edit-lock acquisition races [closed]"]
    n11["sase-1sb.6: Atomic writes and locking for MRU, history, and axe error state [closed]"]
    n12["sase-1sb.7: Chat-catalog cache lock handling and bead migration idempotency [closed]"]
    n0 --> n1
    n0 --> n2
    n2 --> n3
    n3 --> n4
    n3 --> n5
    n3 --> n6
    n3 --> n7
    n0 --> n8
    n0 --> n9
    n0 --> n10
    n0 --> n11
    n0 --> n12
    n4 -.-> n5
    n5 -.-> n6
    n6 -.-> n7
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-1sb.1](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.1/README.md) | [sase-1sb.1](sase-1sb.1.md) | 1 |
| [bbugyi200.athena.sase-1sb.2.1.1](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.1.md) | [sase-1sb.2.1.1](sase-1sb.2.1.1.md) | 3 |
| [bbugyi200.athena.sase-1sb.2.1.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.2.1.2/README.md) | [sase-1sb.2.1.2](sase-1sb.2.1.2.md) | 2 |
| [bbugyi200.athena.sase-1sb.2.1.3](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.3.md) | [sase-1sb.2.1.3](sase-1sb.2.1.3.md) | 1 |
| [bbugyi200.athena.sase-1sb.2.1.4](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.2.1.4/README.md) | [sase-1sb.2.1.4](sase-1sb.2.1.4.md) | 1 |
| [bbugyi200.athena.sase-1sb.2.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.2.1.land/README.md) | [sase-1sb.2.1](sase-1sb.2.1.md) | 3 |
| [bbugyi200.athena.sase-1sb.3](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.3/README.md) | [sase-1sb.3](sase-1sb.3.md) | 1 |
| [bbugyi200.athena.sase-1sb.4](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.4.md) | [sase-1sb.4](sase-1sb.4.md) | 1 |
| [bbugyi200.athena.sase-1sb.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.5/README.md) | [sase-1sb.5](sase-1sb.5.md) | 1 |
| [bbugyi200.athena.sase-1sb.6](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sb.6/README.md) | [sase-1sb.6](sase-1sb.6.md) | 1 |
| [bbugyi200.athena.sase-1sb.7](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.7.md) | [sase-1sb.7](sase-1sb.7.md) | 1 |
| [bbugyi200.athena.sase-1sb.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.land.md) | [sase-1sb](README.md) | 2 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`6cdb74c`](https://github.com/sase-org/sase/commit/6cdb74c3e673c786a5d345985b1a9e9816e270d2) | fix(ace): make patch and edit locks race-safe | [sase-1sb.5](sase-1sb.5.md) | 2026-11-11 20:53:32 EST |
| sase | [`6a6549c`](https://github.com/sase-org/sase/commit/6a6549cf65140a1aac54083c45836ff0bcc1a33c) | fix(state): make history and axe JSON writes atomic | [sase-1sb.6](sase-1sb.6.md) | 2026-11-11 20:54:47 EST |
| sase | [`b9572a8`](https://github.com/sase-org/sase/commit/b9572a8d59b73123199c256c7da7be473bf41ccb) | fix(history): keep catalog cache on lock and make bead type migration restartable | [sase-1sb.7](sase-1sb.7.md) | 2026-11-11 21:18:13 EST |
| sase | [`22e1ef1`](https://github.com/sase-org/sase/commit/22e1ef1249059503a29749c548564dbf01da0825) | fix(sase-1sb.4): repair shell-arg-hardening regressions found by check | [sase-1sb.4](sase-1sb.4.md) | 2026-11-11 21:33:39 EST |
| sase | [`b366ab0`](https://github.com/sase-org/sase/commit/b366ab0b60bedce6fc2147f2dfd16c4d40b89801) | fix(paths): contain clone dirs and project log paths | [sase-1sb.3](sase-1sb.3.md) | 2026-11-11 21:57:03 EST |
| sase-core | [`sase-core@e7647bf`](https://github.com/sase-org/sase-core/commit/e7647bf7a37c53ddce11726024c69a55ec877760) | feat(config): add digest-pinned local-command trust contract and bindings | [sase-1sb.2.1.1](sase-1sb.2.1.1.md) | 2026-11-11 22:01:54 EST |
| sase | [`2e7ce5c`](https://github.com/sase-org/sase/commit/2e7ce5cea11b8cd5509d3b90e5567be7a1356852) | feat(config): add local-command trust projection adapter and contract tests | [sase-1sb.2.1.1](sase-1sb.2.1.1.md) | 2026-11-11 22:03:16 EST |
| sase | [`181b213`](https://github.com/sase-org/sase/commit/181b213e8c58f8c90357d1e56cf910b5c727c0ea) | fix(trust-policy): whitelist local-trust adapter in symvision and terminology guard | [sase-1sb.2.1.1](sase-1sb.2.1.1.md) | 2026-11-11 22:53:14 EST |
| sase | [`d0dc942`](https://github.com/sase-org/sase/commit/d0dc942c16b2da6cb3ddb6a38abee394ef1d10a3) | fix(prompts): prevent command substitution in agent text | [sase-1sb.1](sase-1sb.1.md) | 2026-11-12 01:03:32 EST |
| sase-core | [`sase-core@233cb41`](https://github.com/sase-org/sase-core/commit/233cb41d6bb7186a711e75999394570e9ad9943e) | feat(config): persist digest-pinned local command trust | [sase-1sb.2.1.2](sase-1sb.2.1.2.md) | 2026-11-12 01:29:04 EST |
| sase | [`7710dd0`](https://github.com/sase-org/sase/commit/7710dd0bc61b2b079886b0c8d8f632a18aba0b7d) | feat(config): add human-reviewed local command trust CLI | [sase-1sb.2.1.2](sase-1sb.2.1.2.md) | 2026-11-12 01:30:27 EST |
| sase | [`021cd73`](https://github.com/sase-org/sase/commit/021cd73021b62e9f92ccd6829c9ded59c80ed7cd) | feat(config): enforce trust for merged config and file hooks | [sase-1sb.2.1.3](sase-1sb.2.1.3.md) | 2026-11-12 04:21:44 EST |
| sase | [`ea41213`](https://github.com/sase-org/sase/commit/ea4121387b21bf727b021eb80e746a6054811ff4) | feat(config): enforce local-command trust for config macros | [sase-1sb.2.1.4](sase-1sb.2.1.4.md) | 2026-11-12 05:14:43 EST |
| sase | [`681de35`](https://github.com/sase-org/sase/commit/681de3542bdd024f8aa3ccfe247a9f1aa4b42ef2) | fix(config): enforce local command trust provenance | [sase-1sb.2.1](sase-1sb.2.1.md) | 2026-11-12 11:06:29 EST |
| sase | [`2b53bb0`](https://github.com/sase-org/sase/commit/2b53bb0c7fc2a9f6dba7805b16778efd49cf3323) | fix(macro): keep trusted sparse project overrides out of prompt-only macros | [sase-1sb.2.1](sase-1sb.2.1.md) | 2026-11-12 16:56:30 EST |
| sase--plans | [`sase--plans@035ca1a`](https://github.com/sase-org/sase--plans/commit/035ca1a75ea67e5c8ac311012227dd30a5af2136) | chore(plans): mark local-command digest trust epic and repair tale done | [sase-1sb.2.1](sase-1sb.2.1.md) | 2026-11-12 16:57:59 EST |
| sase | [`4a4ee98`](https://github.com/sase-org/sase/commit/4a4ee98c651bbbb1e1c6e8417891de83dd827777) | fix(sase-1sb): atomic edit-lock publish and replace-all placeholder rendering with regression tests | [sase-1sb](README.md) | 2026-11-12 20:31:39 EST |
| sase--plans | [`sase--plans@e80fe7e`](https://github.com/sase-org/sase--plans/commit/e80fe7e300b617ed6a065517d13cb0a0b75026a8) | docs(sase-1sb): mark security\_bug\_audit\_fixes plan status done | [sase-1sb](README.md) | 2026-11-12 20:32:59 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:1ca--code][1] | Need whether the hardening epic is still in progress so the gate schema gap can be noted there | 1 |
| read-by | [agent:sase-1sb.2.1.land][2] | Confirm edit-lock follow-up disposition recorded by earlier lander | 1 |
| read-by | [agent:sase-1sb.2.1.land--3][2] | Need phase notes and documented lock-race disposition for approved closeout | 1 |
| read-by | [agent:sase-1sb.land--2][3] | Need plan path for sase-1sb landing closeout | 2 |
| read-by | [agent:sase-1sd.land][4] | Read edit-lock flake disposition notes | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1ca.md
[2]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.2.1.land.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1sb.land.md
[4]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1sd.land/README.md

<!-- sase:referenced-by:end -->

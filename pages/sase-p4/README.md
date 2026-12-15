# Bead: sase-p4 — Raise an EpicResume gate when a failed phase agent stalls an epic

[Bead Pages](../README.md) / sase-p4

**Status:** ✓ closed · **Resolution:** done · **Type:** ▸ plan · **Tier:** epic
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.05e](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.05e.md) · **Assignee:** `sase-p4.land`
**Created:** 2026-08-17 18:53:39 EDT · **Closed:** 2026-08-18 01:49:42 EDT
**Plan:** [202608/epic\_resume\_gate.md](https://github.com/sase-org/sase--plans/blob/main/202608/epic_resume_gate.md)

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| implemented-by | [plan:202608/epic_resume_gate.md][1] | derived from the plan's `bead_id:` frontmatter field |

[1]: https://github.com/sase-org/sase--plans/blob/main/202608/epic_resume_gate.md

<!-- sase:links:end -->

## Description

When an epic's phase agent fails and the epic stops making progress, SASE raises exactly one human-only EpicResume gate whose single option relaunches that epic with `sase bead work <epic_bead_id> --yes-to-all`, and reconciliation cancels the gate as soon as the epic resumes or closes.

## Notes

[2026-08-18T03:09:43Z · sase-p2.land--1] DISCOVERED ISSUE: closed phase sase-p4.3 left four stale Justfile --epic-symbol entries behind, and they are currently failing the lint (symvision) gate repo-wide on clean master fd2d71afc:
  --epic-symbol "sase-p4.3(active_epic_resume)"
  --epic-symbol "sase-p4.3(build_epic_resume_argv)"
  --epic-symbol "sase-p4.3(epic_resume_origin_from_gate_source)"
  --epic-symbol "sase-p4.3(submit_epic_resume_task)"
Symvision error per entry: "bead 'sase-p4.3' is closed. Remove this stale --epic-symbol entry and clean up the symbol."

REPRODUCTION: 'just check-full' (or 'just _lint-symvision' alone) on master. sase-p4.3 closed 2026-08-18T03:01:48Z; a 'just check' on this same tree passed symvision green about two minutes earlier, so the close is the trigger. Because symvision sits at Justfile line 680, the failure also aborts check-full before its remaining six gates (toobig, SASE validation, core-floor probe, committed plans, test cost, flake baseline) run, so every agent on this repo currently gets both an unrelated red and an incomplete verification.

STATE I VERIFIED: all four symbols are still genuinely unconsumed -- each appears only inside src/sase/bead/epic_resume_launch.py (definition, in-file call sites, and __all__), with no importer elsewhere in src/. So the exemption is still needed and deletion would be wrong; per the Symvision epic-whitelist policy this is the re-key case. Open phase sase-p4.4 'The epic_resume chop and its feature flag' is the obvious consumer -- the chop is what would call submit_epic_resume_task/build_epic_resume_argv/active_epic_resume and map a gate source via epic_resume_origin_from_gate_source -- so re-keying all four to sase-p4.4 looks correct, but I left the final call to this epic's agents rather than editing another epic's whitelist blind.

ACTION NEEDED BY THIS EPIC: re-key the four lines to sase-p4.4 (or to whichever open phase actually consumes them), or resolve the symbols if the design changed.

Reported by sase-p2.land. Also corroborated on task sase-o7 (+8), the systemic bead for stale epic-symbol entries -- with the note that this is the PHASE-close variant, which sase-o7's current epic-close-only fix candidates would not catch.

[2026-08-18T03:27:28Z · sase-p8.land] DISCOVERED ISSUE (reported by the sase-p8 land agent, 2026-08-18): 'just check' is red repo-wide at the _lint-flags gate — 'rule 8: live flag bead sase-pa has no definition (key epic_resume_gate)'. Reproduced on a CLEAN master tree (c033ca4c4) with all local edits stashed, so it is not caused by the reporting tree. Flag bead sase-pa ('Retire epic_resume_gate') was created 2026-08-17T23:19:01 EDT by agent sase-p4.4, whose phase is still IN_PROGRESS, while the epic_resume_gate flag definition has not landed in configuration yet; the flags gate treats a live flag bead with no definition as an error. This is transient in-flight state that sase-p4.4's own commit should close, but until it lands every other agent's mandatory 'just check' fails at a gate unrelated to its diff. Recording it here rather than as a task bead because the causal link to this epic is direct.

[2026-08-18T04:42:39Z · sase-p1.land] DISCOVERED ISSUE (corroborating the sase-p8.land note above, from the sase-p1 land agent): still red at master d4594a416 on 2026-08-18, roughly 4.5 hours after flag bead sase-pa was created. 'just check' on a clean tree fails at _lint-flags with "rule 8: live flag bead 'sase-pa' has no definition (key 'epic_resume_gate')" and, because _lint-flags sits at Justfile line 320, aborts before the remaining nine gates run. Every other lint gate, 'just validate', 'just validate-committed-plans', and a full 'just test' (32958 passed, 12 skipped) are green on that same tree, so this is the only thing standing between master and a green check. No action taken by sase-p1; recording the continued duration because sase-p4.4 is the only bead that can land the definition.

[2026-08-18T05:49:42Z · sase-p4.land] VERIFIED (sase-p4 land agent, 2026-08-18, clean master 66b884434).

ALL 5 PHASES LANDED AND READ IN SOURCE, not just taken from their notes:
- sase-p4.1 → 567605a8f: src/sase/bead/epic_stall_policy.py. stalled_epic() enforces all four plan conditions (epic_open, >=1 outcome=='failed', no live member, newest failure older than settle_seconds); killed/stopped never qualify; epic_stall_fingerprint() digests project/epic_id/clan_generation/sorted failed (agent_name, artifact_dir) and deliberately excludes stalled_since; latest_generation_snapshot() picks the newest generation. Pure functions, no chop/gate/scanner imports, as the plan required.
- sase-p4.2 → ebdddf18f: src/sase/bead/epic_resume_launch.py. build_epic_resume_argv() returns exactly ['sase','bead','work',<id>,'--yes-to-all']; submit_epic_resume_task() takes the epic-resume-submit lock, returns an in-flight resume instead of double-submitting, then goes through acquire_operational_lease(workflow='epic-resume')/submit_via_lease with cwd=lease.checkout_dir and tags ('epic','resume'); active_epic_resume() is public for the chop's defer path.
- sase-p4.3 → d04a5d710: the four private modules plus the epic_resume_gate.py facade, kind_validation/epic_resume{,_payload}.py, dispatch in validation.py, the GateAdapter(kind='epic_resume', auto_policy='forbidden', neutral_only=True, generic_form=True) entry, the apply_side_effects branch that translates the response, calls resume_stalled_epic and writes epic_resume_task_id back via atomic_write_json, 'EpicResume' in notifications/priority.py _PRIORITY_ACTIONS, and '🔁' in notification_gates/debug.py.
- sase-p4.4 → 11fddd525: src/sase/scripts/sase_chop_epic_resume.py implements every reconciliation branch the plan specified (dry_run, flag_disabled, project inventory, epic-tribe clan grouping to newest generation, epic bead resolution, stall evaluation, resume_in_flight defer, settled/unchanged/changed/missing-bundle fingerprint cases, epic_resumed/epic_closed/epic_vanished cancels, sweep pruning) with deterministic epic-resume-{fingerprint[:12]}-g{generation} request ids; plus the epic_resume_gate beta flag in feature_flags/registry.py (bead sase-pa), bead.epic_resume.settle_seconds in config.py + default_config.yml + sase.schema.json, the checks-lumberjack registration, and the pyproject.toml console-script entry point.
- sase-p4.5 → d23a269e0: docs/notifications.md (Panel row, priority list, sender/event table, new stalled-epic section, action field table, kind/action/producer table), docs/axe.md (chop table row + prose), docs/beads.md cross-reference, docs/configuration.md (settle_seconds + how to enable the beta).

BOTH DISCOVERED ISSUES ON THIS EPIC ARE RESOLVED:
- The four stale sase-p4.3 --epic-symbol entries reported by sase-p2.land are gone. 'sase bead epic-symbols sase-p4' reports none, no sase-p4* entry remains in the Justfile (only sase-n4*), and 'lint (symvision)' is green.
- The 'live flag bead sase-pa has no definition' failure reported by sase-p8.land and sase-p1.land is gone: 11fddd525 landed the FeatureFlag.epic_resume_gate definition, and 'lint (feature flags)' is green.

INTEGRATION with the 24 non-epic commits that landed since 567605a8f: the only shared files are registration surfaces, and each merged correctly. The PluginsRequired gate (e4f28dd57, landed ~2 minutes before the gate commit) and EpicResume coexist in adapters.py, priority.py, validation.py, kind_validation/__init__.py and both parametrized suites. Per-type triage thresholds (66b884434) and the task-type catalog work touch task_triage/stale_cleanup only and share nothing with epic_resume. _bead_gate_projects.py's docstring already names epic_resume as its third consumer. No duplicate stall detection or resume path exists elsewhere: the only other --yes-to-all argv builders are task_launch.py and epic_launch.py, both for different flows. Nothing needs the epic's new symbols but misses them — every generic surface (pending_actions, the mobile bridge, notification tag routing) derives from registered_gate_kinds()/the presentation panel field and picks the kind up automatically, and the gate correctly stays out of _GATE_TAB_ACTIONS because it declares panel: 'beads', matching BeadSnooze.

VERIFICATION RUN: 'just check' green on every lint gate (fmt python/markdown, keep-sorted, ruff, mypy, feature flags, pyscripts, test waits, changelog, patch/stitch terminology, symvision, toobig), SASE validation, and committed plans; the scoped lane escalated to the full suite and ran 33003 passed / 13 skipped with 2 failures, both in tests/test_axe_chop_external_issue_mirror.py and both caused by 118a60836 (task-types epic sase-p3), recorded there. Targeted suites all pass: test_epic_stall_policy.py, test_bead/test_epic_resume_launch.py, test_epic_resume_gate.py, test_axe_chop_epic_resume.py, test_notification_gates.py, test_notification_priority.py, test_axe_lumberjack_config.py (180 passed). 'sase axe chop run epic_resume' is discoverable and returns 'gated=0 ... reason=flag_disabled', the correct off-by-default behavior. The plan's final manual soak (enable the beta, stall a throwaway epic, answer the gate) is deliberately left to the owner — that is what the beta flag is for.

INCIDENTAL REPAIR, no repo change: this workspace's venv held a dangling editable install of sase-research-artifacts whose linked checkout was absent, which failed doctor config.file_hooks and aborted 'just check' at SASE validation before any test ran. Fixed locally with 'sase repo open sase-research-artifacts'; the underlying tooling defect is filed as sase-pj.

FOLLOW-UPS from child PROPOSED FOLLOW-UP notes, every outcome recorded:
- FILED sase-pj (medium, ready) — just install silently accepts a dangling editable plugin install when the linked repo checkout is absent. New root cause, no duplicate; RELATED notes added for sase-o6 and sase-jw.
- +1 sase-o0 (now +2) — the two unfiled tests/completion/test_snapshot.py nodes from sase-p4.3's flak

… and 1752 more characters

## Phases

| Bead | Title | Status | Size | Created | Agents | Commits |
|---|---|---|---|---|---:|---:|
| [sase-p4.1](sase-p4.1.md) | Epic stall detection policy | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p4.2](sase-p4.2.md) | Detached epic resume launch | ✓ closed | small | 2026-08-17 | 1 | 1 |
| [sase-p4.3](sase-p4.3.md) | The EpicResume gate kind | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p4.4](sase-p4.4.md) | The epic\_resume chop and its feature flag | ✓ closed | medium | 2026-08-17 | 1 | 1 |
| [sase-p4.5](sase-p4.5.md) | User-facing documentation | ✓ closed | small | 2026-08-17 | 1 | 1 |

## Lineage

```mermaid
flowchart TD
    n0["sase-p4: Raise an EpicResume gate when a failed phase agent stalls an epic [closed]"]
    n1["sase-p4.1: Epic stall detection policy [closed]"]
    n2["sase-p4.2: Detached epic resume launch [closed]"]
    n3["sase-p4.3: The EpicResume gate kind [closed]"]
    n4["sase-p4.4: The epic_resume chop and its feature flag [closed]"]
    n5["sase-p4.5: User-facing documentation [closed]"]
    n0 --> n1
    n0 --> n2
    n0 --> n3
    n0 --> n4
    n0 --> n5
    n1 -.-> n4
    n2 -.-> n3
    n3 -.-> n4
    n4 -.-> n5
```

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.athena.sase-p4.1](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p4.1.md) | [sase-p4.1](sase-p4.1.md) | 1 |
| [bbugyi200.athena.sase-p4.2](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p4.2/README.md) | [sase-p4.2](sase-p4.2.md) | 1 |
| [bbugyi200.athena.sase-p4.3](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p4.3.md) | [sase-p4.3](sase-p4.3.md) | 1 |
| [bbugyi200.athena.sase-p4.4](https://github.com/sase-org/sase--agents/blob/main/families/bbugyi200.athena.sase-p4.4.md) | [sase-p4.4](sase-p4.4.md) | 1 |
| [bbugyi200.athena.sase-p4.5](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-p4.5/README.md) | [sase-p4.5](sase-p4.5.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase | [`ebdddf1`](https://github.com/sase-org/sase/commit/ebdddf18fa4af17a6ff4a1520e2996e48ef5fd86) | feat(bead): add the detached epic-resume launch helper | [sase-p4.2](sase-p4.2.md) | 2026-08-17 20:24:22 EDT |
| sase | [`567605a`](https://github.com/sase-org/sase/commit/567605a8fba6c157337d689c6f862be025f642ab) | feat(bead): add shared epic stall detection policy | [sase-p4.1](sase-p4.1.md) | 2026-08-17 21:03:00 EDT |
| sase | [`d04a5d7`](https://github.com/sase-org/sase/commit/d04a5d7103389a147943d34b5a5453ce1f21292a) | feat(gates): register the EpicResume gate kind | [sase-p4.3](sase-p4.3.md) | 2026-08-17 23:07:38 EDT |
| sase | [`11fddd5`](https://github.com/sase-org/sase/commit/11fddd525d0379a5052ec1b7eba60e22ad907fe1) | feat(bead): add the epic\_resume chop and its feature flag | [sase-p4.4](sase-p4.4.md) | 2026-08-18 00:58:27 EDT |
| sase | [`d23a269`](https://github.com/sase-org/sase/commit/d23a269e0dad75cdd8d4c154d5744e079b651986) | docs: document the EpicResume gate, epic\_resume chop, and its config | [sase-p4.5](sase-p4.5.md) | 2026-08-18 01:13:30 EDT |

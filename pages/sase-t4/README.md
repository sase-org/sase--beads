# Bead: sase-t4 — just check symvision: unused public AuthenticatedFinalizerPlan/configured\_instance\_from\_json/configured\_instance\_to\_json in finalizers

[Bead Pages](../README.md) / sase-t4

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0cu](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0cu.md) · **Size:** small
**Created:** 2026-08-24 15:18:38 EDT · **Closed:** 2026-08-24 15:52:20 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-tg][1] | Earlier instance of the same symvision unused-public rule after a landed epic, different symbols and files; useful precedent for the delete-vs-privatize decision |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tg/README.md

<!-- sase:links:end -->

## Description

just check fails at lint (symvision) on a clean master checkout (verified via git stash on commit d88994bd8, no other changes applied) with: 'Unused public functions/classes... AuthenticatedFinalizerPlan in src/sase/finalizers/plan.py, configured_instance_from_json in src/sase/finalizers/config.py, configured_instance_to_json in src/sase/finalizers/config.py'. Discovered while running just check for an unrelated Admin Center Config tab rename (rename_config_misc_to_all). Likely introduced by a recent finalizers commit (e.g. 43f4538f8 'feat(finalizers): seal config snapshot into authority artifact and report live drift as diagnostics') or related finalizer work. These symbols should be made private if only used within their own file, deleted if unused, or added to the symvision epic whitelist if intentionally public for an in-progress epic (e.g. sase-rr 'Retire the pluggable finalizers beta and legacy controller' or sase-sp 'Make the commit declaration an authoring step, not a consent vote').

---

\## Bug

- **Location:** `src/sase/finalizers/plan.py (AuthenticatedFinalizerPlan), src/sase/finalizers/config.py (configured_instance_from_json, configured_instance_to_json)`

On a clean master checkout run: SASE_SYMVISION_BEAD_STATUS_ONLY=1 BD_COMMAND=tools/sase_bead .venv/bin/symvision src/sase --exclude-decorator gate_command_entrypoint --exclude-decorator builtin_chop --epic-symbol "sase-n4(get_usage_limit_config)"  -- fails with the three unused-public-symbol errors above. Equivalently: just check (or just _lint-symvision).

Blocks just check / just check-full for every agent touching src/sase, since the symvision gate runs whole-repo and fails before the test lane even starts.

## Notes

[2026-08-24T19:52:20Z · sase-sp.land] Fixed during the sase-sp epic landing. The three symbols came from 43f4538f8 (seal config snapshot into authority artifact); none had a non-test consumer outside its own file. AuthenticatedFinalizerPlan is now _AuthenticatedFinalizerPlan (it is only named inside plan.py; controller.py and executor.py consume it by attribute access through the still-public authenticate_resolved_finalizer_plan_full), and its dead agent_meta_projection method — no caller anywhere, tests included — was deleted. configured_instance_to_json and configured_instance_from_json are now _-prefixed; both are used only by finalizer_config_to_json/from_json in the same file. All three dropped from their modules' __all__. just _lint-symvision is clean and the 364 finalizer tests pass.

## Lineage

```mermaid
flowchart TD
    n0["sase-t4: just check symvision: unused public AuthenticatedFinalizerPlan/configured_instance_from_json/configured_instance_to_json in finalizers [closed]"]
```

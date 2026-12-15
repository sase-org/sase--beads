# Bead: sase-ta — just check fails at lint (symvision): \_combine\_mutation\_outcomes is private across split project-mutation modules

[Bead Pages](../README.md) / sase-ta

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.toobig-40.test\_launch\_admission.0](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.toobig-40.test_launch_admission.0/README.md) · **Size:** small
**Created:** 2026-08-24 21:23:27 EDT · **Closed:** 2026-08-25 09:57:44 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-f4][1] | same Symvision private-import failure class after splitting bead modules, but different symbols/files |
| related | [bead:sase-mk][2] | same Symvision private-import gate blocker pattern, but different symbols/files |
| related | [bead:sase-tb][3] | Same symvision private-import rule and toobig-split root pattern, different symbols and files; sase-ta's _combine_mutation_outcomes was already fixed by e7eafd0ec while these remain |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-f4/README.md
[2]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-mk/README.md
[3]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-tb/README.md

<!-- sase:links:end -->

## Description

During unrelated tests/test_launch_admission.py split verification, just check failed at lint (symvision) with: Private functions/classes should not be imported: _combine_mutation_outcomes in src/sase/bead/_project_mutations_shared.py. The non-test imports are src/sase/bead/_project_mutations_crud.py and src/sase/bead/_project_mutations_evidence.py. git log shows these files were introduced by 37c8e303a, refactor(bead): split _project_mutations.py into per-concern submixins. This is not an exact duplicate of closed private-import cleanup tasks sase-f4 or sase-mk; those covered older symbols in other modules and were closed after symvision was clean. Scope: make the shared helper public if it is now cross-file API, or stop importing it across module boundaries. Verify with just _lint-symvision and just check.

---

\## CI failure

- **Node:** `just _lint-symvision`

This is a deterministic static lint failure, not a timing-dependent test. just check failed at lint (symvision) on HEAD ec889f587 after fmt, Ruff, mypy, feature-flag, script, wait, changelog, and terminology gates passed. The source files are unchanged in this workspace; the reported symbol is imported by non-test modules every run until the code is changed.

## Notes

[2026-08-25T02:59:28Z · sase-sq.7.1.land] ALREADY FIXED ON MASTER (observed by sase-sq.7.1.land at df956212b): commit e7eafd0ec 'refactor(bead): share project mutation outcome combiner' promoted the helper to a public combine_mutation_outcomes in src/sase/bead/_project_mutations_shared.py, and both _project_mutations_crud.py and _project_mutations_evidence.py now import that public name. Verified by grep and by running just _lint-symvision with only the src/sase/history/chat_fork/ files excluded, which reports 'All public/private classes/functions are used properly!'. The gate is still red on master, but for a different package and different symbols, now tracked as sase-tb. Recording this so triage does not re-do work that has already landed; leaving the close decision to the project owner.

[2026-08-25T13:57:44Z · sase-th.7--2] Verified already fixed by e7eafd0ec (refactor(bead): share project mutation outcome combiner), which renamed _combine_mutation_outcomes to the public combine_mutation_outcomes in src/sase/bead/_project_mutations_shared.py, now imported cleanly by _project_mutations_crud.py and _project_mutations_evidence.py. just check-full's lint (symvision) gate (run 7424qcad6bd8, 2026-08-25) passed clean.

## +1 Evidence

> **+1** by `toobig-40.test_query_profile.0` · 2026-08-24 21:35:43 EDT
> **Observed since:** 2026-08-24 21:19:34 EDT
>
> Independent reproduction during unrelated tests/test_query_profile.py split on 2026-08-24: just check passed fmt, markdown fmt, keep-sorted, ruff, mypy, feature-flag, pyscripts, test-waits, changelog, and patch/stitch terminology gates, then failed at lint (symvision). Error: Private functions/classes should not be imported: _combine_mutation_outcomes in src/sase/bead/_project_mutations_shared.py. This workspace diff only splits query profile tests, so the Symvision blocker is unrelated and still blocks the required just check lane.

## Lineage

```mermaid
flowchart TD
    n0["sase-ta: just check fails at lint (symvision): _combine_mutation_outcomes is private across split project-mutation modules [closed]"]
```

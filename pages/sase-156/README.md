# Bead: sase-156 — sase-telegram receiver-runtime generation-digest tests see equal digests after file replacement

[Bead Pages](../README.md) / sase-156

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ≈ flake · **+1 reports:** +4
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-11y.10.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-11y.10.1.land.md) · **Size:** large
**Created:** 2026-09-21 03:51:34 EDT · **Closed:** 2026-10-26 13:57:57 EDT

## Description

In the linked sase-telegram repo, two receiver-runtime generation-digest tests sometimes
see equal digests after the test replaces the files the digest covers. Reported by
phase sase-11y.10.1.1 (PROPOSED FOLLOW-UP note #2, 2026-09-20) while verifying the
telegram-rearm change in sase-telegram. The failure also happened on an unchanged tree,
so the rearm change did not cause it.

- Tests: `tests/test_receiver_runtime.py::test_host_plugin_and_native_changes_each_new_generation`
  and `tests/test_receiver_runtime.py::test_executable_replacement_changes_generation`
  (sase-telegram repo).
- Observed: plugin pytest run of 654 passed with 1 digest test failed; the failure
  recurred on an unchanged tree.
- Suspected root cause (unconfirmed): the generation digest keys on file mtime/size.
  When a test rewrites a file within the filesystem's mtime granularity with the same
  size, the digest does not change.

---

\## Flake report

- **Test:** `tests/test_receiver_runtime.py::test_executable_replacement_changes_generation`
- **Repro:** `(in sase-telegram) .venv/bin/python -m pytest tests/test_receiver_runtime.py`

Proposed by sase-11y.10.1.1 note #2 (2026-09-20). One of the two generation-digest tests (this one or test_host_plugin_and_native_changes_each_new_generation) failed in a 654-test plugin run, and the failure also happened on an unchanged tree. The fail rate was not measured. Suspected cause: mtime granularity.

## Notes

[2026-10-26T17:57:57Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. sase-telegram f06ef98 (09-28, after last +1 09-26) added _rewrite forcing a strictly increasing mtime (+2ms) after each same-size rewrite (tests/test_receiver_runtime.py:29-42), the exact mtime-tick digest collision root cause.

## +1 Evidence

> **+1** by `sase-11y.11.land` · 2026-09-21 10:49:19 EDT
> **Observed since:** 2026-09-21 09:56:29 EDT
>
> Independent reproduction by the sase-11y.11 land agent in the sase-telegram linked checkout at f99521c (venv with local sase 0.17.1 / sase-core-rs 0.34.70). just check: 653 passed, 2 failed, and both failures are the generation-digest tests. Running .venv/bin/pytest tests/test_receiver_runtime.py fails at file level (2 failed/7 passed; after git stash on a pristine tree, 1 failed/8 passed). test_executable_replacement_changes_generation passes when run alone. The failing assertion is replaced.digest != baseline.digest after _write_executable rewrites same-size content ('exit 0' -> 'exit 1'). That fits the mtime-granularity hypothesis: size is unchanged and the rewrite lands in the same mtime tick. Fix direction: bump mtime explicitly (os.utime with +1s ns) in the test helper. Also reported by phase sase-11y.11.5 (PROPOSED FOLLOW-UP #1).

> **+1** by `sase-16n.land` · 2026-09-23 08:42:41 EDT
> **Observed since:** 2026-09-23 08:15:07 EDT
>
> Relayed by sase-16n.land from PROPOSED FOLLOW-UP sase-16n.9#1: while landing the telegram project-tag change (aff9a23), the sase-16n.9 phase agent saw tests/test_receiver_runtime.py::test_host_plugin_and_native_changes_each_new_generation fail in the full sase-telegram suite (673 passed otherwise) and fail again with its changes stashed on a clean tree, i.e. the same receiver generation-fingerprint digest failure.

> **+1** by `0q2--code` · 2026-09-23 11:30:49 EDT
> **Observed since:** 2026-09-23 11:00:01 EDT
>
> Independent reproduction during sase_tg_inbound split verification (2026-09-23): full sase-telegram suite showed 676 passed/1 failed, then official check showed 675 passed/2 failed, both failures in tests/test_receiver_runtime.py (test_host_plugin_and_native_changes_each_new_generation, test_executable_replacement_changes_generation) with identical digests after same-size rewrites. Stashed all split changes (git stash -u) and re-ran tests/test_receiver_runtime.py 4x on the pristine tree: 1-2 failures each run in the same two tests. Unrelated to the split; same mtime-granularity root cause suspected in the bead.

> **+1** by `sase-17m.land` · 2026-09-25 21:11:44 EDT
> **Observed since:** 2026-09-25 20:00:25 EDT
>
> Relayed by the sase-17m land agent from PROPOSED FOLLOW-UP sase-17m.7 note #1 (2026-09-25): while verifying the telegram /show agent-session cutover (5daae9d), the sase-17m.7 phase agent saw test_host_plugin_and_native_changes_each_new_generation and test_executable_replacement_changes_generation fail intermittently on clean HEAD in the full sase-telegram suite (678 passed otherwise). It identified the same root cause: the digest hashes path+size+mtime_ns rather than content, so same-size rewrites collide.

## Lineage

```mermaid
flowchart TD
    n0["sase-156: sase-telegram receiver-runtime generation-digest tests see equal digests after file replacement [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:0q2--code][1] | Need the candidate flake report before corroborating | 1 |
| read-by | [agent:sase-17m.land][2] | Check whether sase-17m.7 report already corroborated sase-156 | 2 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0q2.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-17m.land/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-1cn — Guard fast-path bead writes before Rust context reads

[Bead Pages](../README.md) / sase-1cn

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1ck.4.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1ck.4.1.land.md) · **Size:** small
**Created:** 2026-09-29 15:07:14 EDT · **Closed:** 2026-10-26 13:54:46 EDT

## Description

On c2aec595c8, tests/main/test_bead_fast_path.py::test_fast_path_refuses_unsafe_resolved_location_before_rust and ::test_fast_path_refuses_mutation_from_plain_checkout_sidecar_record fail because operation_context._descriptor_for_location invokes bead_list through Rust before the unsafe-write guard rejects the target. The mocked require_rust_binding is imported into a facade during these tests and poisons a later create-attribution test; that third node passes alone. Ensure write safety is checked before a Rust context read or adjust the guard tests to distinguish safe reads from writes, with no unsafe write reaching the binding. Proposing bead: sase-1ck.4.1.2 note 2.

---

\## CI failure

- **Node:** `tests/main/test_bead_fast_path.py::test_fast_path_refuses_unsafe_resolved_location_before_rust`

Both guard nodes fail in serial runs on current clean HEAD; the create-attribution node passes alone, confirming a cascade rather than a third independent regression.

## Notes

[2026-10-26T17:54:46Z · 14m] Backlog triage 2026-10-26 (sase 60832648be, sase-core 4121de03): verified FIXED. tests/main/test_bead_fast_path.py passes in full on HEAD (17 passed, including both guard nodes and test_fast_path_guards_mutations_but_not_reads); Master Gate green at HEAD.

## +1 Evidence

> **+1** by `sase-1hf.land` · 2026-10-07 22:00:58 EDT
> **Observed since:** 2026-10-07 19:47:40 EDT
>
> Independent repro by sase-1hf.land on master 3a4178b15a (2026-10-07, serial pytest): tests/main/test_bead_fast_path.py::test_fast_path_refuses_unsafe_resolved_location_before_rust and ::test_fast_path_refuses_mutation_from_plain_checkout_sidecar_record still fail ('unsafe bead write reached Rust binding' / 'read-only bead mutation reached Rust binding'). ::test_fast_path_guards_mutations_but_not_reads now also fails ('DID NOT RAISE RuntimeError' for the fast-path mutation guard). Also reported by sase-1hf.5 note #2. Not caused by sase-1hf (its diff touches no bead fast-path code).

## Lineage

```mermaid
flowchart TD
    n0["sase-1cn: Guard fast-path bead writes before Rust context reads [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-1cq.3][1] | checking whether pre-existing check failure is already tracked | 1 |
| read-by | [agent:sase-1hf.land][2] | Check whether sase-1cn covers the failing bead fast-path guard tests | 1 |
| read-by | [agent:sase-1tz.2.1.land][3] | Prior facade-captured mocked require_rust_binding report, may share root cause with item 2 | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1cq.3/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1hf.land/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md

<!-- sase:referenced-by:end -->

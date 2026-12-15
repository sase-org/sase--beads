# Bead: sase-1w5 — FlagTriage extend happy-path test expires on 2026-12-01

[Bead Pages](../README.md) / sase-1w5

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1w3.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1w3.land.md) · **Size:** small
**Created:** 2026-12-01 16:58:26 EST

## Description

At master 5c1291d83d on 2026-12-01, .venv/bin/python -m pytest -q tests/test_bead/test_flag_gate.py::test_flag_triage_extend_command_happy_path fails with returncode 2. The test sends until=2026-12-01 into a real subprocess; resolve_flag_triage_extend calls parse_snooze_request, whose parse_snooze_until rejects midnight today as not in the future. Root cause is an unpinned absolute fixture date, not agy streaming. Use a future date derived from the configured clock and assert that same date, or a subprocess-visible frozen clock; do not merely move the literal forward. Scope is this fixture and neighboring date-dependent FlagTriage command tests. No duplicate found across task types or the recent-task sweep; active sase-rt concerns durable preference controls and did not introduce this old fixture.

---

\## CI failure

- **Node:** `tests/test_bead/test_flag_gate.py::test_flag_triage_extend_command_happy_path`

Both proposing phases reproduced it without their changes; the lander reproduced it on current master. The fixed date is now past the validation clock and will fail on every later run.

## +1 Evidence

> **+1** by `sase-1w8.land` · 2026-12-01 21:35:24 EST
> **Observed since:** 2026-12-01 21:26:09 EST
>
> Reproduced independently on master 458090dfcd (2026-12-01 21:35 EST) while landing epic sase-1w8: pytest tests/test_bead/test_flag_gate.py::test_flag_triage_extend_command_happy_path fails with returncode 2 (parse_snooze_until rejects the fixed until date). Same root cause as this bead; also proposed as a follow-up by sase-1w8.2 (note #1), whose phase check hit the same clean-base failure. Unrelated to sase-1w8's composer-placeholder work.

## References

- file:explicit:3bc65282f02451a54bf8daa3

## Lineage

```mermaid
flowchart TD
    n0["sase-1w5: FlagTriage extend happy-path test expires on 2026-12-01 [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.cld][1] | Confirm whether reported CI reds still reproduce | 1 |
| read-by | [agent:research.6j.grk][2] | Need CI-blocking and correctness bug evidence for ranking | 1 |
| read-by | [agent:sase-1w8.land][3] | sase-1w8.2 proposed follow-up names sase-1w5 for the FlagTriage extend fixture | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.cld/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-1w8.land/README.md

<!-- sase:referenced-by:end -->

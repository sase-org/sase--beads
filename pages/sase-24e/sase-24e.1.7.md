# Bead: sase-24e.1.7 — Prompt, claim, mirror and preview in sase-bob

[Bead Pages](../README.md) / [sase-24e.1](sase-24e.1.md) / sase-24e.1.7

**Status:** ✓ closed · **Resolution:** done · **Type:** ↳ phase
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.apollo.research.sase-24e.plan](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.apollo.research.sase-24e.plan.md) · **Assignee:** `sase-24e.1.7` · **Size:** medium
**Created:** 2026-12-23 21:52:34 EST · **Closed:** 2026-12-24 04:59:51 EST
**Plan:** [202612/bob\_agent\_instructions.md](https://github.com/sase-org/sase--plans/blob/main/202612/bob_agent_instructions.md)

## Description

bridge-surfaces: carry the instructions into `#bob` prompts, `sase bob claim`, `sase bob mirror` and `sase bob preview`, and prove the whole path end to end.

## Notes

[2026-12-24T09:59:42Z · sase-24e.1.7] For the land agent: sase bob mirror -f json has the new key agent_instructions ({text, warnings[]}), and sase bob preview -f json has instructions_from (note names, broadest first; schema_version stays 1). To rerun the end-to-end proof, run tests/e2e/test_real_sase_instructions.py in sase-bob with BOB_E2E_BIN set to a debug bob; it takes about 65 seconds. The six gateway e2e tests did not run, because no SASE_GATEWAY_BIN was set.

[2026-12-24T09:59:51Z · sase-24e.1.7] The #bob prompt, sase bob claim, sase bob mirror and sase bob preview now carry inherited agent_instructions, in sase-bob on base 7c9e8b5. A new e2e case with a real debug bob (bob-cli 380623569), source sase and a temporary vault passes: property set, mirror, preview, drafted bead, sase bead read, research swarm brief, claim and #bob prompt, with #plan, %m:opus and $(...) left unexpanded in both prompts. The other real-binary e2e tests passed (93), except 6 gateway tests that need SASE_GATEWAY_BIN. Guarded check: lint and mypy clean, 2445 passed, coverage 91%, 14 failed. The same 14 fail on clean 7c9e8b5 and are already tracked in sase-22t, sase-22k and sase-22u. After that check I changed only the new e2e helper, then reran it, lint and mypy.

## Dependencies

- **Depends on:** [sase-24e.1.5](sase-24e.1.5.md) ✓ · ⧖ 2026-12-23

## Agents

| Agent | Bead | Commits |
|---|---|---:|
| [bbugyi200.apollo.sase-24e.1.7](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.7/README.md) | [sase-24e.1.7](sase-24e.1.7.md) | 1 |

## Commits

| Repo | Commit | Subject | Bead | Committed |
|---|---|---|---|---|
| sase-bob | [`sase-bob@f4851c6`](https://github.com/bobs-org/sase-bob/commit/f4851c67bf73d9a8f62a8969ff08db84505b7631) | feat(bob): show inherited instructions in prompts, claim, mirror and preview | [sase-24e.1.7](sase-24e.1.7.md) | 2026-12-24 05:00:54 EST |

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:sase-24e.1.5][1] | Know what the next phase owns | 1 |
| read-by | [agent:sase-24e.1.6][2] | Check whether bridge-surfaces depends on anything this row reports | 1 |
| read-by | [agent:sase-24e.1.7][3] | Need the phase scope and design file | 3 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.5/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.6/README.md
[3]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.apollo.sase-24e.1.7/README.md

<!-- sase:referenced-by:end -->

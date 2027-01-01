# Bead: sase-2ao — sase-research-artifacts: test\_conflicting\_blocks\_are\_refused expects the old identity message

[Bead Pages](../README.md) / sase-2ao

**Status:** ○ open · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-29t.1.land](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-29t.1.land/README.md) · **Size:** xsmall
**Created:** 2027-01-01 07:17:48 EST

## Description

Found by the `sase-29t.1` land agent while checking a docs-only change in `sase-research-artifacts`.

`tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused` fails for the block `%id(!mine)\n#research_swarm`. The test expects the word "reserved". The compiler now says: "SASE manages agent identities. Remove identity directives from the SASE block."

sase-core 75afad7c (`dev-4f.1.3`, Dec 30) changed that message on purpose. The block is still refused with the code `user_identity_directive`, so only the test is out of date.

**Fix:** match the code `user_identity_directive` instead of the wording.

---

\## CI failure

- **Node:** `tests/test_bead_swarm_launch.py::test_conflicting_blocks_are_refused[%id(!mine)\n#research_swarm-reserved]`

It fails every time: in ToolRun 475f6ff1b3f92fb488e9d4e7612d406e and again alone on an unmodified copy of 9891ee5. The message it expects no longer exists in sase-core.

## Lineage

```mermaid
flowchart TD
    n0["sase-2ao: sase-research-artifacts: test_conflicting_blocks_are_refused expects the old identity message [open]"]
```

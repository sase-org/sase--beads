# Bead: sase-1nb — Agent cleanup cannot serialize EpicFollowView entries in wait\_epic\_follows

[Bead Pages](../README.md) / sase-1nb

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⨯ bug · **+1 reports:** +1
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.12g](https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md) · **Size:** medium
**Created:** 2026-10-20 10:27:24 EDT · **Closed:** 2026-10-20 14:04:35 EDT

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-104][1] | Different serialization failure at the same cleanup boundary; sase-104 concerns oversized corpus payloads |

_Plus 2 automatic references — see [Referenced By](#referenced-by)._

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-104/README.md

<!-- sase:links:end -->

## Description

Pure in-memory reproduction on workspace 1592f4dbc; serializer unchanged versus installed 2648c7cdd. The serializer encodes certain field types but passes the nested list of EpicFollowView dataclasses through unchanged. Add an explicit schema-preserving encoder for these entries and a corresponding round-trip decoder. Preserve target/state/epic_ids/added_bead_ids/members/since/reason/detail/resume_command/skipped_epic_ids. Do not default=str or drop the field. Cover empty and populated entries plus complete cleanup request JSON encoding. sase-104 is adjacent (request size), not the same cause. Medium scope because the broken boundary and minimal reproduction are known.

---

\## Bug

- **Location:** `src/sase/ace/tui/models/agent_bundle.py:agent_state_to_bundle_dict; src/sase/ace/tui/actions/cleanup_payload.py:serialize_agent`

Apollo ~/.sase/logs/tui.log records four agent.cleanup submission failures on 2026-10-20 (10:26:00, 11:00:59, 11:07:37, 11:35:45 raw logger time). Construct an Agent with start_time=datetime(...), wait_epic_follows=[EpicFollowView(target="fixture.land", state="following", epic_ids=("fixture-1",))]; json.dumps(agent_state_to_bundle_dict(agent)) and json.dumps(serialize_agent(agent)) both raise TypeError: Object of type EpicFollowView is not JSON serializable.

Cleanup/dismissal for affected agents fails before the durable operation starts. Bundle persistence shares the broken encoder.

## Notes

[2026-10-20T18:04:35Z · sase-1nf.4] Verified: reproduced TypeError (Object of type EpicFollowView is not JSON serializable) in both agent_state_to_bundle_dict and serialize_agent on a populated wait_epic_follows entry; after the fix, empty and populated entries (launching/following/blocked, all ten fields) round-trip equal through agent bundle dict + JSON and serialize_agent + JSON + agent_from_json; bulk-kill payload with a waiting agent among others encodes; full dismiss through _dismiss_through_cleanup_subprocess succeeds with a waiting agent in agents_with_children; cleanup harness now round-trips AGENT_CLEANUP payloads through JSON; sase tool run check verdict pass.

## +1 Evidence

> **+1** by `9b` · 2026-10-20 12:28:39 EDT
> **Observed since:** 2026-10-20 12:01:55 EDT
>
> Reproduced on apollo at sase master 9188cc5733: both serialize_agent and agent_state_to_bundle_dict raise TypeError for a populated wait_epic_follows. The blast radius is wider than one agent. Kill and dismiss payloads also serialize the whole agents_with_children snapshot (_kill_procs.py:96 and :187, _dismissing.py:282 and :439). So while any loaded agent has an epic follow (apollo currently has 95.w1 with wait_for_epics_of=['95']), kill and dismiss likely fail for every agent in that TUI. Details: research:202610/athena_apollo_audit_triage.md.
>
> **References:** file:explicit:56d4cfee82043e7780893450

## References

- file:explicit:ad1e7ce90193b27acc2942c4
- file:explicit:56d4cfee82043e7780893450

## Lineage

```mermaid
flowchart TD
    n0["sase-1nb: Agent cleanup cannot serialize EpicFollowView entries in wait_epic_follows [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:12g][1] | Verify newly recorded repair tasks before marking them ready | 1 |
| read-by | [agent:9b][2] | Check status of follow-up tasks filed by the athena/apollo operational log audit to triage which issues remain open | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.12g/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.9b/README.md

<!-- sase:referenced-by:end -->

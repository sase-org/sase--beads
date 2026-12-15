# Bead: sase-1wo — Agent runner bootstrap takes ~24s median before the booting phase (extract\_directives\_and\_write\_meta)

[Bead Pages](../README.md) / sase-1wo

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.1kh](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.1kh.md) · **Size:** large
**Created:** 2026-12-06 08:34:50 EST

## Description

Agent runner bootstrap is slow on athena. For n=175 agents (Dec 4-6 2026, all projects), the time from `agent_meta.json` `booted_at` to the first `booting` lifecycle phase was: median 23.7 s, p90 41.6 s, p95 48.0 s, p99 60.4 s, max 94.0 s. 141 of 175 took longer than 20 s.

Per-file mtimes for two concurrent launches on 2026-12-06 show where the time goes. In both, the runner reached `finalizer_baseline.json` about 1-2 s after boot. Then it spent the remaining 17-24 s inside `extract_directives_and_write_meta` (`src/sase/axe/run_agent_directives_extract.py`) before writing the named `agent_meta.json`:

- `bob-cli-us.land`: baseline at 08:22:06.7, `booting` at 08:22:30.7.
- `bob-cli-us.1--4`: baseline at 08:21:31.5, still not named when it was killed at 08:21:49.

The hijack-recovery dispatch path (dispatching → launched in the admission journal) also took about 14 s before the spawn.

Root cause is unknown. Candidates to profile:
- `ensure_historical_auto_name_migration()`;
- name reservation in `resolve_agent_identity` against the 50 MB `~/.sase/agent_name_registry.json` under the allocation lock, including contention between concurrent launches;
- fork-reference and wait resolution (`resolve_wait_state`);
- clan summary resolution;
- the 381 MB `agent_artifact_index.sqlite`.

Found while diagnosing a hijack Escalate failure. That failure's correctness fix (recovery must not kill a slow-booting successor) is planned separately in `sase_plan_hijack_recovery_ack_timeout`. This bead covers only the latency.

---

\## Bug

- **Location:** `src/sase/axe/run_agent_directives_extract.py::extract_directives_and_write_meta`

Run this with the sase interpreter:

\```python
import json, glob, datetime as dt
rows = []
for p in glob.glob('/home/bryan/.sase/projects/*/artifacts/ace-run/202612/0[4-6]/*/agent_meta.json'):
    m = json.load(open(p)); b = m.get('booted_at')
    boot = [x for x in (m.get('lifecycle_phases') or []) if x.get('phase') == 'booting']
    if b and boot:
        t0 = dt.datetime.fromisoformat(b.replace('Z', '+00:00'))
        t1 = dt.datetime.fromisoformat(boot[0]['at'].replace('Z', '+00:00'))
        rows.append((t1 - t0).total_seconds())
rows.sort(); print(len(rows), rows[len(rows)//2], rows[int(.9*(len(rows)-1))], rows[-1])
\```

Then profile one launch, for example with `py-spy record` on a fresh `sase run` runner, between the finalizer baseline write and the `booting` phase.


Every agent launch waits about 24 s (median) of bootstrap before it can queue or run. Any fixed bootstrap deadline is fragile because of it: hijack recovery's 20 s ack wait killed the Escalate successor of `bob-cli-us.1--3`.

## Lineage

```mermaid
flowchart TD
    n0["sase-1wo: Agent runner bootstrap takes ~24s median before the booting phase (extract_directives_and_write_meta) [ready]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:research.6j.grk][1] | Need full evidence for highest-impact candidate real-bug task beads | 1 |
| read-by | [agent:research.6j.mus][2] | Review task beads for real bugs for epic ranking | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.grk/README.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.research.6j.mus/README.md

<!-- sase:referenced-by:end -->

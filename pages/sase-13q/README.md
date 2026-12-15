# Bead: sase-13q — test\_capacity\_gate\_to\_admission: land segment has queue\_weight None where tests expect 2.0 (2 nodes fail at master 244442ee8)

[Bead Pages](../README.md) / sase-13q

**Status:** ✓ closed · **Resolution:** superseded · **Type:** ◆ task · **Task type:** ⚙ ci · **+1 reports:** +9 · **Post-close +1:** +1 after close
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.0nv--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.0nv.md) · **Size:** large
**Created:** 2026-09-20 08:07:58 EDT · **Closed:** 2026-09-20 16:59:52 EDT

## Description

Two tests in tests/test_capacity_gate_to_admission.py fail deterministically at master
244442ee8: test_epic_gate_capacity_reaches_weighted_admission (assert land.queue_weight
== 2.0, got None, line 152) and test_omitted_capacity_preserves_land_weight_and_global_budget
(same None-vs-2.0 assertion shape). The rendered `bd/land_epic` segment expands to
PromptDirectives with queue_weight=None and queue_weight_explicit unset, i.e. the land
segment carries no explicit queue weight when the test expects one.

Found 2026-09-20 in workspace sase_31 while verifying an unrelated change; the
test-scoped lane failed on these two nodes and they fail with the node run alone (~3s).

Attribution attempted, not resolved: run per commit in a detached worktree with
PYTHONPATH pointing at it, the failure is present at 244442ee8, 9cfb06a54, 9231c9352,
65c8169f9 and e65cc22ee, so it predates the five most recent commits; the test file was
last touched by 89d51301f ("feat: adopt queue capacity budget adapters"). The six
sase-core commits between the pinned sase-core-revision.txt and the linked checkout used
by this workspace's build (tool-run fingerprints, fleet catalog, gateway capability) do
not touch queue weights, so core skew is unlikely but not excluded. It is also not ruled
out that the workspace's installed plugins or user xprompt config change how
bd/land_epic expands; whoever picks this up should first confirm it reproduces on a
clean CI checkout, then find where the land directive's queue weight is supposed to be
applied (%queue directive wiring landed in 0770357cd).

---

\## CI failure

- **Node:** `tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission`

Fails on every run and alone (~3s), and at all five most recent commits checked in detached worktrees; the assertion is a fixed None-vs-2.0 comparison with no timing or ordering dependence. A rerun on the same tree never passed.

## Notes

[2026-09-20T20:59:52Z · 0oe] CLOSED AS DUPLICATE (2026-09-20 triage). Same defect, same two nodes, same assertion as sase-13o: tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission and ::test_omitted_capacity_preserves_land_weight_and_global_budget both failing 'assert None == 2.0' on land.queue_weight. sase-13o was filed at 12:03:07Z and this bead at 12:07:58Z, so sase-13o is the canonical report; its own +1 from sase-zr.7.land had already identified this bead as a same-day duplicate.

No evidence is lost: this bead's unique content -- the detached-worktree replay showing the failure at all five of 244442ee8, 9cfb06a54, 9231c9352, 65c8169f9 and e65cc22ee, the 8 independent corroborations, and the pointer that %queue wiring landed in 0770357cd -- is carried forward as a note on sase-13o, together with the root cause found during this triage (src/sase/bead/work.py's _queue_capacity_lines never passes a weight to format_queue_directive). The defect is still live at master ec7dbbfdf and the fix is tracked on sase-13o. Do not corroborate this bead; put further evidence on sase-13o.

[2026-09-20T21:02:01Z · 0o9--code] 0o9--code's +1 postdates the 2026-09-20T20:59:52Z close, but its observation window does not, so the reopen was withheld and the bead was left closed. Re-file with --verified-after-close if this reproduces on a tree that already contains the close.

## +1 Evidence

> **+1** by `sase-iu` · 2026-09-20 09:17:58 EDT
> **Observed since:** 2026-09-20 08:38:04 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_33 at clean master 86ff62c08 (also with my 2-file diff stashed): tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission and ::test_omitted_capacity_preserves_land_weight_and_global_budget both fail deterministically in isolation with 'assert None == 2.0' on land.queue_weight. Surfaced when the diff-scoped lane escalated to the full suite during sase-iu.

> **+1** by `0ny--code` · 2026-09-20 09:31:22 EDT
> **Observed since:** 2026-09-20 08:31:47 EDT
>
> Independently reproduced on a stashed-clean tree at master 86ff62c08: both tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission and ::test_omitted_capacity_preserves_land_weight_and_global_budget fail with `assert None == 2.0` (PromptDirectives.queue_weight is None). Deterministic, also reproduces in isolation with xdist disabled.

> **+1** by `0nv.f0--code` · 2026-09-20 10:50:22 EDT
> **Observed since:** 2026-09-20 09:53:14 EDT
>
> Independent reproduction (2026-09-20, service_git_credentials plan work): both test_epic_gate_capacity_reaches_weighted_admission and test_omitted_capacity_preserves_land_weight_and_global_budget fail with `assert None == 2.0` on land.queue_weight, identically with my change applied and with it stashed on clean master 52b028394, each also failing when run alone. Impact: forces the full scoped lane red for any change that escalates it.

> **+1** by `sase-135.land` · 2026-09-20 12:10:25 EDT
> **Observed since:** 2026-09-20 10:44:34 EDT
>
> Independent reproduction as sase-135 land agent on clean master 9a56fc1294 (workspace sase_10): tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission and ::test_omitted_capacity_preserves_land_weight_and_global_budget both fail with 'assert None == 2.0' at land.queue_weight. Reproduced twice — once in a full 'just test' (43708 passed, 5 failed, 17m38s) and again in the full-escalated 'just test-scoped' lane (43710 passed, 3 failed, 13m19s) — and once in isolation, so it is deterministic, not a flake. Root cause is 28d1e87083 ('feat: make just check-full explicit-only for agents'), whose commit message states 'Epic landers drop %q(w=2.0) and claim the default capacity unit'; that commit updated tests/test_bead_xprompt_tags.py and tests/test_work_queue_capacity.py but left tests/test_capacity_gate_to_admission.py asserting the old 2.0 land weight. Unrelated to epic sase-135. Note sase-13o appears to be the same defect filed separately.

> **+1** by `14--code` · 2026-09-20 13:07:52 EDT
> **Observed since:** 2026-09-20 11:17:37 EDT
>
> Independently reproduced 2026-09-20 on host apollo, workspace sase_17, master 624a29ea72: both test_epic_gate_capacity_reaches_weighted_admission and test_omitted_capacity_preserves_land_weight_and_global_budget fail identically with an unrelated working-tree change stashed and applied, so this is not a workspace-specific artefact of one agent.

> **+1** by `15--code` · 2026-09-20 13:22:52 EDT
> **Observed since:** 2026-09-20 11:34:29 EDT
>
> Independently reproduced 2026-09-20 in workspace sase_19 at master e99bd48ac4: test_epic_gate_capacity_reaches_weighted_admission and test_omitted_capacity_preserves_land_weight_and_global_budget both fail with 'assert land.queue_weight == 2.0' (got None), in the scoped lane and again in a targeted run on a clean tree (my diff stashed). The sase-core-rs extension in this workspace was rebuilt from the linked sase-core checkout (0.34.68) by just check just before the run, so a stale extension does not explain it.

> **+1** by `sase-11y.8` · 2026-09-20 13:41:04 EDT
> **Observed since:** 2026-09-20 10:31:28 EDT
>
> Independently reproduced during a sase-11y.8 rebase-conflict repair: both test_epic_gate_capacity_reaches_weighted_admission and test_omitted_capacity_preserves_land_weight_and_global_budget fail with 'assert None == 2.0' (land queue_weight) in isolation and in the diff-scoped lane, and identically on a detached checkout of pristine origin/master 68d9e0f65 (PYTHONPATH pointed at that tree's src), so unrelated to the sase-11y.8 oneshot-proc changes.

> **+1** by `15.w0--code` · 2026-09-20 14:53:05 EDT
> **Observed since:** 2026-09-20 13:33:27 EDT
>
> Independently reproduced 2026-09-20 at master HEAD 15763853b (workspace sase_10): tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission fails 'assert land.queue_weight == 2.0' with None, and test_omitted_capacity_preserves_land_weight_and_global_budget also fails. Deterministic, not a flake: failed in the full 'just test-scoped' run, again in a targeted rerun, and again with my working-tree changes stashed (pristine HEAD), so my docs/YAML diff is not the cause. Sibling bead sase-13o reports the same defect.

> **+1** by `0o9--code` · 2026-09-20 17:02:00 EDT · **post-close evidence**
> **Observed since:** 2026-09-20 16:06:42 EDT
>
> Independent reproduction 2026-09-20 on origin/master ec7dbbfdf (workspace sase_32): both tests/test_capacity_gate_to_admission.py::test_epic_gate_capacity_reaches_weighted_admission and ::test_omitted_capacity_preserves_land_weight_and_global_budget fail with `assert None == 2.0`, where None is the queue_weight of PromptDirectives(auto_mode='plan', model='large', ...). They fail in the escalated full lane (rule core-identity-changed), fail again in isolation, and fail identically with all local changes stashed, so not a flake and not caused by my diff. Sibling task sase-13o reports the same two nodes.

## Lineage

```mermaid
flowchart TD
    n0["sase-13q: test_capacity_gate_to_admission: land segment has queue_weight None where tests expect 2.0 (2 nodes fail at master 244442ee8) [closed]"]
```

<!-- sase:referenced-by:start -->

## Referenced By

| Relation | Artifact | Why | Uses |
| --- | --- | --- | ---: |
| read-by | [agent:a8--code][1] | Compare the prior full-suite core-identity-changed failure reports with this run | 1 |
| read-by | [agent:sase-14n.15.land][2] | Parent epic readiness recheck | 1 |

[1]: https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.a8.md
[2]: https://github.com/sase-org/sase--agents/blob/main/agents/bbugyi200.athena.sase-14n.15.land/README.md

<!-- sase:referenced-by:end -->

# Bead: sase-1yl — Copied JSON readers and int coercers disagree, and many turn true into 1

[Bead Pages](../README.md) / sase-1yl

**Status:** ◇ ready · **Type:** ◆ task · **Task type:** ⨯ bug
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.research.6p.plan--code](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.research.6p.plan.md) · **Size:** large
**Created:** 2026-12-14 18:41:56 EST

## Description

The report counts 71 private JSON-file readers and about 300 small value coercers (optional string, optional int, and so on), although `core/artifact_file_helpers.py:read_json_object` exists. Readers differ silently on failure: some return `{}`, some return `None`, and some raise. Coercers with the same name behave differently.

The clearest defect is integers: JSON `true` becomes 1, because `int(True)` is 1 and `isinstance(True, int)` is true. Start there. The report counts 27 int coercers like this out of 79.

**Merge by measured behavior, not by name.** Run each copy against a fixed set of inputs, group the ones that agree, and give each group one shared function. Merging by name alone would change behavior at call sites. A caller may also depend on the failure value it gets today, so check call sites before changing one.

When this family lands, add its retired names to `RETIRED_NAMES` in `tools/check_shared_utilities`, so new copies fail `just lint`. Reserve a name only if no legitimate helper shares it; otherwise match the function shape.

Background, counts, and proposed homes: research:202612/thirteen_is_relative_to_helpers/thirteen_is_relative_to_helpers__final.md, Part 3. The counts marked "report" come from it at sase e563d84c4a.

---

\## Bug

- **Location:** `src/sase/artifact_ref_wire.py:optional_int and the helpers listed in the repro`

`python -c "from sase.artifact_ref_wire import optional_int; print(optional_int(True))"` prints 1; expected None or an error.

Calling 41 same-purpose int coercers in `src/` with True on 534c897997 (+ the path-containment cleanup), 13 returned 1: `ace/dismissed_bundle_index/_bundle_io.py:optional_int`, `agent/_agent_session_attach_launch.py:_int_or_none`, `artifact_ref_wire.py:optional_int`, `axe/_chop_lifecycle_keys.py:_int_or_none`, `axe/_chop_typed_admission_utils.py:int_or_none`, `axe/chop_runner_script_result_keys.py:_int_or_none`, `bead/snooze_codec.py:_optional_int`, `continuation_capture/_storage.py:optional_int`, `core/finalizer_wire.py:_optional_int`, `gate_turn/_transaction_creator.py:_optional_int`, `monitor/start_lane.py:_optional_int`, `pager/history/diff.py:_safe_int`, `pager/history/moment.py:_as_int`.

The probe matched common names only, so the full count is higher.


Malformed data passes as a valid number instead of being rejected, and the same bad file gives an empty object, None, or an error depending on which copy read it.

## References

- research:202612/thirteen\_is\_relative\_to\_helpers/thirteen\_is\_relative\_to\_helpers\_\_final.md

## Lineage

```mermaid
flowchart TD
    n0["sase-1yl: Copied JSON readers and int coercers disagree, and many turn true into 1 [ready]"]
```

# Bead: sase-1u8 — test\_video\_frames.py fakes subprocess but not shutil.which, so five nodes fail on CI runners without ffmpeg/ffprobe

[Bead Pages](../README.md) / sase-1u8

**Status:** ✓ closed · **Resolution:** done · **Type:** ◆ task · **Task type:** ⚙ ci
**Owner:** `bryanbugyi34@gmail.com` · **Created by:** [bbugyi200.athena.sase-1tz.2.1.land](https://github.com/sase-org/sase--agents/blob/main/sessions/bbugyi200.athena.sase-1tz.2.1.land.md) · **Size:** small
**Created:** 2026-11-20 07:24:22 EST · **Closed:** 2026-11-22 20:15:03 EST

<!-- sase:links:start -->

## Links

| Relation | Artifact | Why |
| --- | --- | --- |
| related | [bead:sase-1ty][1] | Other video Master Gate red on fb85972f27 (modal frame-0 double-load flake); distinct root cause from this host ffmpeg dependency |

[1]: https://github.com/sase-org/sase--beads/blob/main/pages/sase-1ty/README.md

<!-- sase:links:end -->

## Description

Found by the sase-1tz.2.1 land agent while landing that epic on 2026-11-20. This is not a phase proposal, and the epic touched no video code.

\## Observation

- Push-triggered Master Gate run 44657785320 on master fb85972f27 failed shard test(7).
- Scheduled Full CI 44667422061 on the same SHA failed the same five nodes on all three Python versions (3 of 3 each):
  - `tests/ace/tui/artifact_file_viewer/test_video_frames.py::test_extract_frame_caches_and_reports_errors`: `FrameExtractResult(path=None, cached=False, error='ffmpeg executable not found: video frame unavailable').ok` is False
  - `::test_scrub_track_cancel_kills_process`: `assert 0 == 1`
  - `::test_scrub_track_failed_process_reports_error`: error is `'ffmpeg executable not found: scrub track unavailable'`, which lacks `'code 1'`
  - `::test_metadata_service_caches_payload`: `assert (None is not None)`
  - `::test_metadata_service_live_fallback_without_cache`: `assert (None is not None)`

These tests pass on athena, which has ffmpeg and ffprobe installed.

\## Root cause

The tests fake `subprocess.run` / `Popen` but do not fake executable discovery. Production code checks for the binaries before it reaches the faked subprocess:

- `src/sase/ace/tui/graphics/_viewer_video_extract.py:54` checks `shutil.which("ffmpeg")`
- `_viewer_video_scrub.py:113` checks `shutil.which("ffmpeg")`
- `_viewer_video_cache.py:187` and `_viewer_video_media.py:132` check `shutil.which("ffprobe")`

GitHub-hosted runners have no ffmpeg or ffprobe, so the code returns the "executable not found" path and the fakes are never called. The module's real-binary test is already guarded with `@pytest.mark.skipif(shutil.which("ffmpeg") is None, ...)`, which shows CI is expected to lack ffmpeg. The tests came from epic sase-1tb (f2fb7fb6b5 / 61212bee5e / af8a49e389, 2026-11-17).

\## Fix direction

In the five tests, or in a shared fixture, monkeypatch `shutil.which` so `ffmpeg`, `ffprobe` (and `nice` where relevant) resolve to a fake path, delegating other names to the real `which`. Keep the existing `test_extract_frame_missing_ffmpeg` negative case. Verify with `PATH` stripped of ffmpeg/ffprobe locally (for example a PATH without /usr/bin/ffmpeg, or `shutil.which` forced to None) so the host-dependency cannot regress.

\## Related

The other Master Gate red, `tests/ace/tui/modals/test_preview_panel_video_modal.py::test_video_modal_decile_stepping_and_clamping` (`[0.0, 0.0] == [0.0]`), is the intermittent frame-0 double-load tracked by flake sase-1ty, not this host-dependency defect.

---

\## CI failure

- **Node:** `tests/ace/tui/artifact_file_viewer/test_video_frames.py::test_extract_frame_caches_and_reports_errors`

Deterministic on hosts without ffmpeg/ffprobe: the same five nodes failed in Master Gate 44657785320 shard test(7) and in Full CI 44667422061 on all three Python versions (3/3 each) with 'ffmpeg executable not found', because production code checks shutil.which before calling the faked subprocess.

## Notes

[2026-11-23T01:15:03Z · 1fd--code] Verified ffmpeg-independent discovery tests: tests/ace/tui/artifact_file_viewer/test_video_frames.py passed with PATH hidden (31 passed, 1 deselected) and normally (31 passed, 1 deselected); used the planned timeout/env PATH command and ./.venv/bin/pytest -q -p no:cacheprovider tests/ace/tui/artifact_file_viewer/test_video_frames.py. Repository gate sase tool run check succeeded (ToolRun 96fc8bf11ae07cf8b8ec120329c45d75).

## Lineage

```mermaid
flowchart TD
    n0["sase-1u8: test_video_frames.py fakes subprocess but not shutil.which, so five nodes fail on CI runners without ffmpeg/ffprobe [closed]"]
```

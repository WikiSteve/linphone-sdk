# WAV recorder suffix fix

Unofficial SDK fork, modified by WikiSteve on 2026-12-07. The upstream license and source notices apply.

A recording path such as `fixture.wav-test/recording.wav` should produce a WAV file. The recorder previously found the first `.wav` in the full path. It then missed the final suffix and could write PCM without a WAV header. The fix checks the final suffix and determines the format on every open.

The Mediastreamer2 Basic Audio case “Recorder file format follows filename suffix” checks a normal WAV path, a path with an earlier `.wav`, and reopening the recorder for raw PCM. The test failed with the original recorder and passed 21 assertions with the fix in both output directory layouts on Linux. The existing DTMF file recording and playback control passed 17 assertions. Android, append-to-existing-file behavior, and the full upstream CI matrix were outside this test.

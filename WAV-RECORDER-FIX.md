# WAV recorder suffix fix

Unofficial SDK fork, modified by WikiSteve on 2026-12-07. The upstream license and source notices apply.

A recording path such as `fixture.wav-test/recording.wav` should produce a WAV file. The recorder previously found the first `.wav` in the full path. It then missed the final suffix and could write PCM without a WAV header. The fix checks the final suffix and determines the format on every open.

The Mediastreamer2 Basic Audio case “Recorder file format follows filename suffix” checks a normal WAV path, a path with an earlier `.wav`, and reopening the recorder for raw PCM. The test failed with the original recorder and passed 21 assertions with the fix in both output directory layouts on Linux. The existing DTMF file recording and playback control passed 17 assertions. Android, append-to-existing-file behavior, and the full upstream CI matrix were outside this test.

## Safe append follow-up

A canonical PCM16 WAV must match the session rate and channel count. The recorder verifies RIFF and data lengths, bytes per second and frame alignment before writing. It refuses a WAV renamed to .pcm, a nonempty raw file named .wav and unsupported chunk layouts. Tests compare the complete original file on rejection.

All eight focused cases passed on Linux. Basic Audio passed 21/21 with the embedded recorder and tester objects in a compatible host harness. This check does not cover an entire SDK build or Android packaging. See [the upstream PR](https://github.com/BelledonneCommunications/mediastreamer2/pull/62).

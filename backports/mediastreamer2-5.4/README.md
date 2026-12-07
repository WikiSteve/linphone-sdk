# Mediastreamer2 5.4 WAV recorder backport

This patch applies to the standalone Mediastreamer2 release/5.4 checkout at commit `3164cdec9ebf8b4ab09482561fc88fd7930f1c87`. Run `git am /path/to/wav-final-suffix.patch` from that checkout.

The Linux build used release/5.4 checkouts of BCUnit `6ca58a7c`, bctoolbox `4f5e9f53` and oRTP `d2707d3b`. The current SDK's newer oRTP was incompatible. The build used system OpenSSL and SRTP and relaxed unrelated GCC warning failures. No source changes were needed in the dependencies.

| Native test | Original recorder with new regression | Backport |
|---|---|---|
| WAV suffix and raw reuse, ordinary directory | Fails, 2 assertions | Passes, 21 assertions |
| WAV suffix and raw reuse, directory containing `.wav` | Fails, 2 assertions | Passes, 21 assertions |
| Existing DTMF file recorder and player control | Unrun | Passes, 17 assertions |

Android packaging and handset verification remain pending.

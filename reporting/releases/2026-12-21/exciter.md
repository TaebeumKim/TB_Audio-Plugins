# TB Exciter 1.5.0 — Windows x64 VST3

Higher-order harmonics now follow analytic-signal strength and frequency estimates; additional harmonics taper toward 14.4–18 kHz and are reduced for complex signals. Existing settings can sound different from 1.4.1.

Oversampling is 4x at 44.1/48 kHz, 2x at 88.2/96 kHz and 1x at 176.4/192 kHz; reported latency is 61, 49 and 0 samples respectively. Existing IDs, parameters, state format and 60 presets are preserved. Low-FOCUS sustained tones can use more CPU.

The staged Release build passed 83 DSP regression checks and 3 diagnostics, real VST3 host checks at 44.1/48/96 kHz, 17 parameter set/get cases and 6 state-parameter comparisons. Its host contract matches 1.4.1 apart from the version. The final catalog is signed using the established Hub key, and Hub staging/signature tests are run before publication.

Source synchronized in SVN r141 (7 files). Hub signed-catalog tests accepted all 37 current plug-in ZIPs and rejected modified ZIPs, invalid catalog signatures and a modified Hub installer. No real installation was performed.

Manual DAW listening, actual installer execution, Windows Authenticode signing and macOS builds are not verified by this release. Existing price ($5) and macOS assets are unchanged.

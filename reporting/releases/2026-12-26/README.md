# Windows VST3 updates — 2026-12-26

19 updated plug-ins out of 37 catalog products. [Release downloads](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugin-windows-updates-2026-12-26). Prices, public IDs, logos, other products and independent macOS downloads are unchanged. Source updates are committed as SVN r142; that is not a new macOS binary release.

| Plug-in | Previous | New |
| --- | --- | --- |
| TB Distortion | 2.1.2 | 3.0.0 |
| TB EQ | 2.1.1 | 3.0.0 |
| TB Colorizer | 3.0.2 | 4.0.0 |
| TB Inverted Flanger | 3.1.2 | 4.0.0 |
| TB Inverted Phaser | 4.1.2 | 4.2.0 |
| TB Noise Remover | 3.1.3 | 3.1.4 |
| TB Scrambler | 3.1.2 | 4.0.0 |
| TB Spectral Transient Shaper | 1.5.3 | 2.0.0 |
| TB Tune | 2.2.3 | 2.3.0 |
| TB Delay | 1.2.4 | 1.2.5 |
| TB Pitch Shifter | 3.1.2 | 4.0.0 |
| TB Resonator | 1.2.2 | 1.2.3 |
| TB Ring Modulation | 1.2.2 | 1.2.3 |
| TB Shimmer | 2.2.1 | 2.2.2 |
| TB Exciter | 1.5.0 | 1.6.0 |
| TB Geometry Reverb | 1.0.3 | 1.1.0 |
| TB Ambient | 1.1.1 | 1.2.0 |
| TB Convolution | 1.0.1 | 1.1.0 |
| TB Blender | 1.1.0 | 1.2.0 |

## Changes and compatibility

Back up sessions before installing the major updates.

### TB Distortion 3.0.0

Adds an explicit BYPASS control, latency-aligned dry bypass and clean re-entry; preset changes preserve bypass. Legacy wrapper-bypass sessions can reopen with bypass off.

### TB EQ 3.0.0

Major UI redesign with a fixed lower controller, MASK, MATCH, A/B and RMS TRIM; per-band dynamic sidechain/detector controls; Spectral Soft, Hard, Unmask and High Res. All 438 published parameters are retained within 727 parameters. Old sessions retain Classic behavior. At 48 kHz, active spectral processing reports 2048 samples, or 4096 with High Res.

### TB Colorizer 4.0.0

Adds explicit BYPASS, 2560-sample dry alignment and clean re-entry. Legacy wrapper-bypass sessions can reopen with bypass off.

### TB Inverted Flanger 4.0.0

Expands factory presets from 6 to 24 and adds tempo sync/division and stereo phase controls, with clean bypass. Existing normalized Program automation can select a different preset; saved individual settings are retained.

### TB Inverted Phaser 4.2.0

Adds tempo sync/division and input-envelope modulation in a wider UI, and clears stale sound when leaving bypass.

### TB Noise Remover 3.1.4

Uses an embedded evaluator for the same model and weights, with AVX2/SSE paths and lighter spectral processing. No onnxruntime.dll is required. Latency remains 5120 samples. This is not a model replacement; CPU measurements are machine-specific.

### TB Scrambler 4.0.0

Aligns host bypass to the reported 2048-sample latency and clears stale sound on re-entry. No new screen button. Legacy wrapper-bypass sessions can reopen with bypass off.

### TB Spectral Transient Shaper 2.0.0

Removes duplicate host bypass, aligns dry bypass to 1024 samples and clears stale sound on re-entry. Sessions saved through the removed wrapper bypass can reopen with bypass off.

### TB Tune 2.3.0

Adds MIDI-note targeting and readable active MIDI/LIVE TONE buttons. MIDI targets ignore octave; no held note means no correction. Real DAW MIDI routing remains unverified.

### TB Delay 1.2.5

Uses integer diffusion delays after settling while preserving smooth movement. High-SMEAR settings can sound brighter than before.

### TB Pitch Shifter 4.0.0

Adds a Pitch/Formant XY pad, Formant Lock and fixed-interval Harmony/Level in a 640x400 UI. Improves shifted transients and adds linked-stereo output peak protection using existing lookahead; 6480-sample latency at 48 kHz is retained. Modified Signalsmith code is disclosed in bundled notices. Processing can sound different; the measured protection is not an unconditional true-peak guarantee.

### TB Resonator 1.2.3

Reports a setting-dependent tail rather than a fixed 30 seconds.

### TB Ring Modulation 1.2.3

Adds conditional 2x wet oversampling for fast/complex carriers to reduce aliasing, while avoiding needless work for low sine carriers. Reported latency remains zero, but filter phase can change and square-like modes can use more CPU.

### TB Shimmer 2.2.2

Reports the actual setting-dependent tail, with zero reported tail while bypassed.

### TB Exciter 1.6.0

Adds a default-off DELTA mode to audition only the added processing; existing parameters and presets are retained.

### TB Geometry Reverb 1.1.0

Adds stereo WAV IR export of the current wet space, excluding Mix/Output/Stress. Reports a geometry-dependent tail and fixes host-bypass dry output and stale re-entry sound.

### TB Ambient 1.2.0

Adds Temperature (-20 to 50 C, default 20 C) alongside Humidity for air absorption. Schema 3 sessions migrate to schema 4 at 20 C.

### TB Convolution 1.1.0

Adds per-IR pre-delay, decay and non-automatable reverse controls in an 880x592 UI. Corrects the display name to TB Convolution as prepared in the source; public ID tb_convolusion, VST3 class IDs, bundle filename and Hub path are unchanged.

### TB Blender 1.2.0

Adds audio-file collection and nearby relinking, plus a 55 ms RMS-driven release tail. A separate portable Voice Foundry pack contains 40 presets and their referenced WAVs, including ten new farm/wildlife presets. Generated animal effects are not species-identification references.

## Verification scope

All 19 staged Windows Release builds passed module-version checks, VST3 metadata/text/set-get/state round trips (3695 set/get cases; 1079 state-parameter comparisons), and finite processing at 44.1, 48 and 96 kHz. The actual ZIPs were extracted and loaded for another three-rate render and two states from each previous public version (default and edited); old-version self-restoration is the reference so parameter quantization is not mistaken for a migration error. Published parameter IDs and metadata were compared; Inverted Flanger intentionally expands its host Program choices. Existing wrapper-bypass compatibility caveats are listed above. The source files are hash-matched to the staged build inputs. ZIP CRCs and module hashes match; license texts are included where present.

Pitch Shifter, Delay and Ring Modulation were also compared with their last local DSP QA candidates over 21 new renders, all within an absolute sample error of 0.000002. The released Pitch Shifter +12-semitone foley check measured -0.100 dBFS sample peak and approximately -0.099 dBTP with 8x interpolation. This specific measurement is not an unconditional true-peak guarantee.

Earlier project DSP/UI measurements are documented in the source UPDATES files. They are not all re-run by this release pass, and intended DSP changes are not claimed to be bit-identical to old public versions. The signed catalog and all 37 current packages are checked through the existing TB Hub signature/downloader/staging test before publication. Negative tests reject tampered or missing signatures and altered ZIPs.

Manual DAW listening, DAW-specific MIDI routing, real installer execution, Windows Authenticode signing, macOS builds and macOS runtime are not verified by this Windows release. Unsigned installers can show an unknown-publisher warning. Download hashes authenticate the packaged bytes relative to the signed catalog; they do not replace OS code signing.

## Blender preset packs

The optional Voice Foundry ZIP contains 40 unchanged user presets and 50 referenced WAVs. Keep its Samples folder beside the presets and use Load preset... in 1.2.0; missing original paths can be relinked beside each preset. No dialogue/music preview recordings or MP3 web players are included. Four generator-only presets are provided in a second small ZIP. No audio is generated in this release pass.

## File integrity

The release attaches [SHA256SUMS.txt](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/download/plugin-windows-updates-2026-12-26/SHA256SUMS.txt) and [release-manifest.json](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/download/plugin-windows-updates-2026-12-26/release-manifest.json) for the ZIPs, installers and preset packs.

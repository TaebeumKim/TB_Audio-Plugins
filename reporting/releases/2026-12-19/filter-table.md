# TB Filter Table 3.0.1 · Windows x64 VST3

[Download 3.0.1](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-filter-table-windows-v3.0.1) · [Initial suite release](README.md)

The earlier suite retained 3.0.0. The before column below comes from a fresh build of the **withheld development source**, which reproduced 25 failures out of 96. These failures do not describe the published 3.0.0 binary.

## What changed

- The earlier 81-bell fit lost detail in steep curves when gains reached their bounds. The new 201-bell fit samples 401 frequencies and applies bounded residual corrections. Bell boosts and cuts remain limited to +6 and −60 dB.
- A fourth-order low shelf extends low-frequency attenuation towards DC. Internal coefficients and filter states use double precision. Deepening cuts rescale the previous frame's integrator states. Positive Resonance can reserve up to 1 dB of headroom, depending on curve depth.
- The impulse test interpolated across FFT bins near steep low-frequency bells. Eightfold zero padding preserved the impulse duration, comparison points and all acceptance limits. On the original engine alone it reduced maximum differences at 44.1, 48 and 96 kHz to 0.0056, 0.0025 and 0.0082 dB.
- The 120 original table indices remain in place. The additional 5,508 curves expand the Table selector from 121 to 5,629 choices including Custom. Check normalized Table automation in existing projects. The Resonance default changed from +15% to 0%. Rendered sound and CPU load can change.

## All 25 regressions now pass

All 96 core checks, 3 CPU checks and 10 editor checks passed on Windows. The default harness included 16,884 fresh-engine runs across 5,628 tables at three positions. The 1/6-octave error across the factory bank fell from 0.41 to 0.09 dB at the median and from 1.46 to 0.44 dB at the 90th percentile. The largest individual error was 14.51 dB on Gear Teeth frame 16, down from 108.69 dB. Extreme shapes can still deviate from the drawing.

| Case | Before | After |
| --- | --- | --- |
| impulse-response magnitude equals the designer's exact response at 44.1 kHz | max difference 0.1119 dB (above -60 dB) | max difference 0.0045 dB (above -60 dB) |
| impulse-response magnitude equals the designer's exact response at 48.0 kHz | max difference 0.0732 dB (above -60 dB) | max difference 0.0031 dB (above -60 dB) |
| impulse-response magnitude equals the designer's exact response at 96.0 kHz | max difference 0.0743 dB (above -60 dB) | max difference 0.0031 dB (above -60 dB) |
| 44.1 kHz  Basic / Sine 1-8 frame 4 | rms 2.35 dB, max 5.70 dB (gate rms 1.5) | rms 0.63 dB, max 1.21 dB (gate rms 1.5) |
| 44.1 kHz  Basic / Sine 1-8 frame 8 | rms 26.75 dB, max 43.46 dB (gate rms 3.0) | rms 1.69 dB, max 3.14 dB (gate rms 3.0) |
| 44.1 kHz  Basic / Saw 1-8 frame 1 | rms 2.11 dB, max 8.54 dB (gate rms 1.5) | rms 0.18 dB, max 0.44 dB (gate rms 1.5) |
| 44.1 kHz  Basic / Square 1-8 frame 2 | rms 14.26 dB, max 43.19 dB (gate rms 3.0) | rms 2.42 dB, max 10.42 dB (gate rms 3.0) |
| 44.1 kHz  Vocal and Body / Vowels A-E-I-O-U frame 1 | rms 2.40 dB, max 9.21 dB (gate rms 1.5) | rms 0.53 dB, max 1.35 dB (gate rms 1.5) |
| 44.1 kHz  Basic / Sine 1-8 frame 4 res +100 | rms 16.16 dB, max 35.61 dB (gate rms 3.0) | rms 0.74 dB, max 1.58 dB (gate rms 3.0) |
| 48.0 kHz  Basic / Sine 1-8 frame 4 | rms 2.18 dB, max 4.45 dB (gate rms 1.5) | rms 0.63 dB, max 1.20 dB (gate rms 1.5) |
| 48.0 kHz  Basic / Sine 1-8 frame 8 | rms 26.74 dB, max 43.74 dB (gate rms 3.0) | rms 1.69 dB, max 3.07 dB (gate rms 3.0) |
| 48.0 kHz  Basic / Saw 1-8 frame 1 | rms 1.98 dB, max 8.28 dB (gate rms 1.5) | rms 0.18 dB, max 0.51 dB (gate rms 1.5) |
| 48.0 kHz  Basic / Square 1-8 frame 2 | rms 14.08 dB, max 43.36 dB (gate rms 3.0) | rms 2.46 dB, max 10.83 dB (gate rms 3.0) |
| 48.0 kHz  Vocal and Body / Vowels A-E-I-O-U frame 1 | rms 2.37 dB, max 8.94 dB (gate rms 1.5) | rms 0.53 dB, max 1.34 dB (gate rms 1.5) |
| 48.0 kHz  Basic / Sine 1-8 frame 4 res +100 | rms 16.10 dB, max 35.22 dB (gate rms 3.0) | rms 0.75 dB, max 1.58 dB (gate rms 3.0) |
| 96.0 kHz  Basic / Sine 1-8 frame 4 | rms 2.12 dB, max 3.54 dB (gate rms 1.5) | rms 0.64 dB, max 1.21 dB (gate rms 1.5) |
| 96.0 kHz  Basic / Sine 1-8 frame 8 | rms 26.74 dB, max 43.42 dB (gate rms 3.0) | rms 1.69 dB, max 3.07 dB (gate rms 3.0) |
| 96.0 kHz  Basic / Saw 1-8 frame 1 | rms 1.65 dB, max 6.83 dB (gate rms 1.5) | rms 0.17 dB, max 0.47 dB (gate rms 1.5) |
| 96.0 kHz  Basic / Square 1-8 frame 2 | rms 13.68 dB, max 43.00 dB (gate rms 3.0) | rms 2.45 dB, max 10.83 dB (gate rms 3.0) |
| 96.0 kHz  Vocal and Body / Vowels A-E-I-O-U frame 1 | rms 2.39 dB, max 8.64 dB (gate rms 1.5) | rms 0.54 dB, max 1.33 dB (gate rms 1.5) |
| 96.0 kHz  Basic / Sine 1-8 frame 4 res +100 | rms 15.93 dB, max 33.07 dB (gate rms 3.0) | rms 0.75 dB, max 1.58 dB (gate rms 3.0) |
| 48.0 kHz: a level frame stays level to 19 kHz (no ripple) | max error below 10 kHz 0.71 dB, 10-19 kHz 1.82 dB | max error below 10 kHz 0.23 dB, 10-19 kHz 0.42 dB |
| noise analyser: Filter Shapes / Band Pass frame 161 | rms 6.47 dB, max 26.13 dB | rms 1.59 dB, max 9.98 dB |
| noise analyser: Vocal and Body / Vowels A-E-I-O-U frame 3 | rms 5.34 dB, max 17.58 dB | rms 1.34 dB, max 4.81 dB |
| a 0 in the frame cuts 96 dB at Resonance 0 % and stays at the -96 dB floor at +100 % | 110.2 dB / 107.3 dB at 641.08 Hz | 96.6 dB / 96.6 dB at 641.08 Hz |

## Motion and CPU

The first corrected scalar build exceeded the CPU threshold during LFO movement. Processing both channels together and accumulating adjacent frequencies in parallel brought the optimized build under the same threshold. Six comparisons of the scalar and optimized VST3s matched bit for bit across 2,449,200 samples, including mono, stereo, variable block sizes and automation at 44.1, 48 and 96 kHz. The comparison isolates the CPU optimization. The response corrections intentionally change the sound relative to 3.0.0.

- 44.1 kHz: no NaN/Inf, peaks within 12 dB of the input peak   largest peak gain 5.66 dB (Stepped Squares)
- 48.0 kHz: no NaN/Inf, peaks within 12 dB of the input peak   largest peak gain 5.34 dB (Stepped Squares)
- 96.0 kHz: no NaN/Inf, peaks within 12 dB of the input peak   largest peak gain 5.63 dB (Stepped Squares)
- all factory tables x 3 positions at +100 % stay finite and within 6 dB of the input peak   largest output peak 0.95 for input peak 0.5
- Resonance 0 %: 400 random frame jumps add at most 1.5 dB over the frames held still   largest 0.02 dB (Res LP 18 dB/oct +11.3 dB · 2 kHz · -72 dB #1 <-> Res LP 9 dB/oct +4.7 dB · 710 Hz · -72 dB #1)
- Resonance 100 %: 400 random frame jumps add at most 1.5 dB over the frames held still   largest 0.06 dB (Res BP Q1.4 3 dB/oct · 8 kHz · -48 dB #1 <-> Res BP Q1.4 12 dB/oct · 8 kHz · -96 dB #1)
- Square 1-8 at 0 %: every frame-to-frame jump adds at most 7 dB over the frames held still   largest 0.95 dB (frames 5 <-> 7)
- Square 1-8 at +100 %: every frame-to-frame jump adds at most 7 dB over the frames held still   largest 3.68 dB (frames 3 <-> 4)
- every factory preset moving at Resonance +100 % (Drive 0) stays within 12 dB of the input peak   largest 2.74 dB (Stepped Squares; was 636 dB before 2026-12-06)
- static frame   p50 963.7 us, p99 1111.9 us of 10666.7 us
- LFO through 256 frames at 10 Hz   p50 1498.1 us, p99 2504.3 us of 10666.7 us
- same with full stereo spread   p50 1035.9 us, p99 1525.1 us of 10666.7 us

## Packaged VST3 timing

The same machine and input were used for the original local development module and the module extracted from this release. The CPU test used one stereo instance, six unpaced windows per build in two runs with the build order reversed, 5 seconds each at 48 kHz and 2 seconds each at 96 kHz. Reference and fast96 used Old Radio with Mix 92%. Factory used the default state. Percentages divide the 99th-percentile block time by the audio time in a block. Over counts individual blocks longer than that time. This short comparison does not predict a full DAW session.

| Test | Hz / samples | Version | Blocks | Median µs | P99 µs | P99 of block | Over |
| --- | --- | --- | --- | --- | --- | --- | --- |
| reference | 48000 / 64 | 3.0.0 | 22500 | 43.5 | 91.3 | 6.85% | 0 |
| reference | 48000 / 64 | 3.0.1 | 22500 | 72.1 | 129.4 | 9.71% | 0 |
| factory | 48000 / 64 | 3.0.0 | 22500 | 45.6 | 106.7 | 8.00% | 0 |
| factory | 48000 / 64 | 3.0.1 | 22500 | 79.9 | 131.1 | 9.83% | 0 |
| fast96 | 96000 / 32 | 3.0.0 | 36000 | 36.2 | 55.8 | 16.74% | 6 |
| fast96 | 96000 / 32 | 3.0.1 | 36000 | 48.7 | 74.5 | 22.35% | 3 |

At 96 kHz with 32 samples, 3 of 36,000 blocks exceeded the block duration on 3.0.1 and 6 on the prior development build. P99 increased on the updated build. Rare misses in this short offline test cannot establish a dropout rate in a DAW.

## Package checks

The extracted module passed metadata, text conversion, 83 set/get cases and 17 state comparisons. A host rendered 376,200 finite samples at 44.1, 48 and 96 kHz. All 17 VST3 parameter IDs and the component and controller class IDs matched the previous release. TB Hub accepted the signed catalog and all 37 ZIPs and rejected modified copies. No system installation, real DAW listening or macOS build was performed.

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| TB-Filter-Table-3.0.1-Windows-x64-VST3-Setup.exe | 5162545 | 8d154a64d890a073a18f1612edbda9f01a8c0b3b972322834e683ecb8fbac3c9 |
| TB_FilterTable.zip | 4038532 | c63f6facf099d0ab797408f1f12cbe2300d4b02c9b9e9e473f3ced3b2c08ddd2 |

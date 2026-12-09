<div align="center">
<img width="1280" height="640" alt="TB Audio Plug-ins — 1e DISPLAY icon family" src="assets/social/tb_audio_plugins_social_preview.png" />
</div>

# Update Note

<!-- Keep only the latest three update dates. Add the newest date at the top whenever this repository is updated. -->

## 2026-12-10

Added TB Tube 1.0.0 to the catalog with its canonical DISPLAY logo, verified Windows VST3 ZIP, and Windows installer. TB Tube is a mastering tube saturator with seven models, an input-history density, a switchable Signature path, and a 135-preset bank.

Human repeated A/B listening, DAW coverage beyond Cubase 14, the macOS build, and code signing remain open for TB Tube and are tracked in its RELEASE_QA.md.

## 2026-12-06

TB Disperser 0.1.4 and TB Distortion 1.0.6 for macOS (Apple Silicon AU/VST3) from SVN r112: the editor header and logo slot grow to 48 px, with the window and its size limits adjusted to match (Disperser 840 × 448, Distortion 588 × 344). Both builds passed bundle version, arm64, moduleinfo and signature checks plus AU validation; new ZIPs and PKG installers are on the [SVN r112 release](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugins-macos-arm64-svn-r112-2026-12-06). Windows versions and prices are unchanged. PKGs are unsigned and not notarized.

Fixed the macOS PKG installers: the SVN r109 PKGs for 31 plug-ins (AU and VST3) contained no plug-in files and installed only empty folders. All 62 PKGs are rebuilt from the verified release ZIPs on the [SVN r112 installers release](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugin-macos-installers-svn-r112-2026-12-06); plug-in versions other than Disperser and Distortion are unchanged.

## 2026-12-02

Added TB Convolusion 1.0.0 to the catalog with its canonical DISPLAY logo, feature mockup, verified Windows VST3 ZIP, and Windows installer.

Replaced the TB Louder Hub and fallback logos with the current canonical logo and refreshed the catalog cache token.

## 2026-12-01

Windows x64 VST3 updates for 31 catalog plug-ins from SVN r109 are published with matching Hub ZIPs, installers, catalog versions, and internal module versions. Filter Table moves to 3.0.0 for its filter-model and state migration, and TB Loudness is now TB Louder 1.1.0. Manual DAW and listening checks remain recorded in each product's QA notes.

## 2026-11-28

TB Delay 1.2.2 and TB Loudness 1.0.0 for Windows x64 VST3. Delay fixes the high-FEEDBACK last-step hang; Loudness adds CLEAN/POWER/CRASH drive, band focus, LFE Leek and the UI v3 house style. See [the Loudness release notes](reporting/releases/2026-11-28/TB_Loudness.md) and [the Delay release notes](reporting/releases/2026-11-28/TB_Delay.md).

## 2026-11-26

Two follow-up Windows x64 VST3 updates: TB Delay 1.2.1 and TB Parallel Reverb 3.3.1. Both fixes preserve existing CIDs, parameter IDs, state/preset contracts and catalogue prices. See [the release notes](reporting/releases/2026-11-26/README.md).

## 2026-11-25

TB Compressor 2.2.0 for Windows x64 VST3: corrected latency reporting and host bypass alignment, OUTPUT moved after the saturator, linear-phase oversampling and a redesigned editor. Sessions using the saturator with a non-zero OUTPUT, or oversampling, may sound different. See [the release notes](reporting/releases/2026-11-25/TB_Compressor.md).

## 2026-11-23

Fifteen follow-up Windows x64 VST3 updates: TB De-Esser 1.1.0, TB Shimmer 2.1.0, TB Filter Table 2.0.1, TB Limiter 1.3.1, TB Pitch Shifter 3.0.1, TB Tune 2.2.0, TB Volume 1.3.0, and TB Resonator 1.1.0, TB Ring Modulation 1.1.0, TB Vocoder (Beta) 3.0.0, TB Noise Remover 3.1.0, TB Center 1.4.0, TB Delay 1.2.0, TB Parallel Reverb 3.3.0, TB Grain Phaser 2.0.1. The later eight bring the TB common visual language plus the logic fixes listed in the release notes. Existing prices and macOS downloads are unchanged. See [the release notes](reporting/releases/2026-11-23/README.md).

### Latest macOS updates

| Release | Products and highlights |
| --- | --- |
| [SVN r87 — 2026-10-07](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugins-macos-arm64-svn-r87-2026-10-07) | 22 changed products with Apple Silicon AU/VST3 builds; macOS 11.0+; AAX omitted; packages are unsigned and not notarized. |
| [SVN r80 — 2026-08-22](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugins-macos-arm64-svn-r80-2026-08-22) | TB Delay, Grain Phaser, Parallel Reverb, and Recorder AU/VST3 updates; macOS 11.0+; automated product checks passed. |
| [SVN r66 — 2026-08-14](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugins-macos-arm64-svn-r66-2026-08-14) | TB Tune, Delay, EQ, Exciter, FilterTable, MultiBand Compressor, PitchShifter, Vocoder, and Volume AU/VST3 updates. |

## 2026-11-21

Windows x64 VST3 suite update. Each release below includes a Hub ZIP and Windows installer; catalogue prices and existing macOS downloads are unchanged.

The shared raster-part cache now stores software images, fixing a Windows plug-in unload/shutdown hang caused by retaining static Direct2D images. Source and packaged module hashes are checked so a file locked by another process cannot silently ship an older build.

| Plug-in | Version | Main change |
| --- | --- | --- |
| [TB Disperser](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-disperser-windows-v2.0.0) | 2.0.0 | Redesigned editor with actual group-delay response |
| [TB Distortion](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-distortion-windows-v2.0.0) | 2.0.0 | Transfer/Drive-led editor and type plates |
| [TB Exciter](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-exciter-windows-v1.3.0) | 1.3.0 | Signal-reactive Sparkle display and shared materials/fonts |
| [TB Filter Table](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-filter-table-windows-v2.0.0) | 2.0.0 | One-screen editor plus LFO tempo sync, envelope motion and stereo spread |
| [TB Colorizer](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-colorizer-windows-v3.0.0) | 3.0.0 | Response-led editor without synthetic harmonic decoration |
| [TB Inverted Flanger](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-inverted-flanger-windows-v3.0.0) | 3.0.0 | New INVERT control, actual-rate comb display and host program-number persistence |
| [TB Inverted Phaser](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-inverted-phaser-windows-v4.0.0) | 4.0.0 | New INVERT control, full-width response display and grouped controls |
| [TB Limiter](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-limiter-windows-v1.3.0) | 1.3.0 | Four-second gain-reduction history and refreshed materials/fonts |
| [TB Noise Remover](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-noise-remover-windows-v3.0.0) | 3.0.0 | Serial speech isolation, adaptive gate and smaller FFT model export |
| [TB Parallel Reverb](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-parallel-reverb-windows-v3.2.0) | 3.2.0 | 16-line FDN, input diffusion/decay compensation and 150 presets |
| [TB Pitch Shifter](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-pitch-shifter-windows-v3.0.0) | 3.0.0 | Redesigned editor, corrected startup pitch and 75 ms tail reporting |
| [TB Scrambler](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-scrambler-windows-v3.0.0) | 3.0.0 | Actual 31-band mapping display and draggable band edges |
| [TB Spectral Transient Shaper](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-transient-shaper-windows-v1.5.0) | 1.5.0 | Shared materials/fonts and corrected knob-travel rendering |
| [TB SubLow](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-sublow-windows-v1.4.0) | 1.4.0 | Real Body/Bloom/Punch/sub-energy rings |
| [TB XYZ Panner](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-xyz-panner-windows-v1.5.0) | 1.5.0 | Correct near-field boundaries/arc anchors and shared materials/fonts |

Compatibility: existing plug-in IDs and product parameter contracts are retained. Noise Remover's Basic mode is stronger at the same REDUCTION value and reports 5120 samples at 48 kHz (previously 2048); review old sessions and use at least 128 samples at 44.1/48 kHz or 256 at 88.2/96 kHz. Parallel Reverb preserves the original 100 preset positions, but its upgraded decay/diffusion model changes the sound. Pitch Shifter preserves its existing pitch/formant coupling, not automatic formant compensation. Manual DAW listening, interactive GUI checks, installer execution and code-signing entitlement checks are not part of automated release verification.

## 2026-11-13

- Released [TB EQ 2.0.3 for Windows x64 VST3](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-eq-windows-v2.0.3) with a unified applied-response curve, cleaner spectral range guides, and tighter analyzer/control layout. Spectral regression 723/723, latency handoff, all-pass, and Analyzer UX checks passed.
- Released [TB Multiband Compressor 2.0.0 for Windows x64 VST3](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-multiband-compressor-windows-v2.0.0) with six bands, schema 5, 126 parameters, Sidechain 1–6, band Lookahead, Linear Slope, Solo, A/B, and EXPERT controls. DSP 76/76 and Processor Integration 11/11 passed.
- Released [TB Delay 1.1.0 for Windows x64 VST3](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-delay-windows-v1.1.0) with cleaner low-frequency Shift, bounded Tape varispeed, safer time crossfades and feedback, high-frequency repeat preservation, wet compensation, and level-independent ducking. Delay validation passed 37/37.

## 2026-10-15

- Released [TB XYZ Panner 1.4.1 for Windows x64 VST3](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-xyz-panner-windows-v1.4.1) with corrected Side View coordinates, a restored Front/Back knob, clearer control layout, and reliable Undo/Redo grouping.
- Improved low-sample-rate filter stability, Height automation transitions, and headphone-mode re-entry. All 164 DSP and 48 editor checks passed; existing parameter/state contracts and macOS downloads are preserved. Live DAW listening remains unverified.

# Buy me a coffee?
https://ko-fi.com/teamimpulseimpact

# contect me
e-mail : ktb7056@gmail.com

homepage : https://ktb-portfolio.netlify.app/






# TB_Audio-Plugins 🎛️

Welcome to **TB_Audio-Plugins**, a collection of professional-grade, free audio plug-ins designed for music producers, mixing engineers, and sound designers. These plug-ins feature high-quality digital signal processing (DSP) and intuitive user interfaces to elevate your audio production workflow.

*Please note: This repository is used exclusively for distributing the pre-compiled plug-in binaries. Source code is not publicly available.*

## ✨ Key Features
* **Professional Audio Quality:** High-resolution DSP tailored for professional studio environments.
* **Optimized Performance:** Lightweight and highly optimized for low CPU consumption.
* **Cross-Platform Support:** Fully compatible with Windows, macOS, and Linux.
* **Industry-Standard Formats:** Available in VST3 and Audio Unit (AU) formats.
* **100% Free:** Completely free for both personal and commercial audio production.

## 🎙️ English Description Voiceovers

Professional English scripts and rendered 25–50 second MP3 voiceovers are available in [`Voiceovers/ENG`](Voiceovers/ENG/README.md). The package currently contains 28 narrations with a consistent professional, energetic delivery. Voiceover documentation does not publish or change a plug-in binary.

## 📦 Included Plug-ins

The catalog currently contains 38 plug-ins. One additional project has a portfolio mockup: the intentionally unreleased TB Board.

Detailed manuals for the established catalog set are available in English, Korean, Simplified Chinese, Japanese, Spanish, Russian, German, French, Brazilian Portuguese, Italian, Dutch, Swedish, Polish, Turkish, Arabic, Hindi, Indonesian, Thai, Vietnamese, and Czech. Browse the [multilingual manual index](Documents/README.md) to download PDFs by language.

### Catalog plug-ins

#### TB Center
<img width="1200" alt="TB Center updated UI example" src="Portfolio/Mockups/tb_center.png" />
#### TB Compressor
<img width="1200" alt="TB Compressor updated UI example" src="Portfolio/Mockups/tb_compressor.png" />
#### TB Distortion
<img width="1200" alt="TB Distortion updated UI example" src="Portfolio/Mockups/tb_distortion.png" />
#### TB Disperser
<img width="1200" alt="TB Disperser updated UI example" src="Portfolio/Mockups/tb_disperser.png" />
#### TB EQ
<img width="1200" alt="TB EQ updated UI example" src="Portfolio/Mockups/tb_eq.png" />
#### TB Colorizer
<img width="1200" alt="TB Colorizer updated UI example" src="Portfolio/Mockups/tb_colorizer.png" />
#### TB Inverted Flanger
<img width="1200" alt="TB Inverted Flanger updated UI example" src="Portfolio/Mockups/tb_inverted_flanger.png" />
#### TB Inverted Phaser
<img width="1200" alt="TB Inverted Phaser updated UI example" src="Portfolio/Mockups/tb_inverted_phaser.png" />
#### TB Jewel Digger & Finder
<img width="1200" alt="TB Jewel Digger & Finder updated UI example" src="Portfolio/Mockups/tb_jewel_digger.png" />
#### TB Noise Remover
<img width="1200" alt="TB Noise Remover updated UI example" src="Portfolio/Mockups/tb_noise_remover.png" />
#### TB Parallel Reverb
<img width="1200" alt="TB Parallel Reverb updated UI example" src="Portfolio/Mockups/tb_parallel_reverb.png" />
#### TB Scrambler
<img width="1200" alt="TB Scrambler updated UI example" src="Portfolio/Mockups/tb_scrambler.png" />
#### TB Spectral Transient Shaper
<img width="1200" alt="TB Spectral Transient Shaper updated UI example" src="Portfolio/Mockups/tb_transient_shaper.png" />
#### TB Step Shifter (Beta)
<img width="1200" alt="TB Step Shifter (Beta) updated UI example" src="Portfolio/Mockups/tb_step_shifter.png" />
#### TB Tune
<img width="1200" alt="TB Tune updated UI example" src="Portfolio/Mockups/tb_tune.png" />
#### TB Volume
<img width="1200" alt="TB Volume updated UI example" src="Portfolio/Mockups/tb_volume.png" />
#### TB Vocoder (Beta)
<img width="1200" alt="TB Vocoder (Beta) updated UI example" src="Portfolio/Mockups/tb_vocoder.png" />
#### TB XYZ Panner
<img width="1200" alt="TB XYZ Panner updated UI example" src="Portfolio/Mockups/tb_xyz_panner.png" />
#### TB Limiter
<img width="1200" alt="TB Limiter updated UI example" src="Portfolio/Mockups/tb_limiter.png" />
#### TB SubLow
<img width="1200" alt="TB SubLow updated UI example" src="Portfolio/Mockups/tb_sublow.png" />
#### TB Delay
<img width="1200" alt="TB Delay updated UI example" src="Portfolio/Mockups/tb_delay.png" />
#### TB Pitch Shifter
<img width="1200" alt="TB Pitch Shifter updated UI example" src="Portfolio/Mockups/tb_pitch_shifter.png" />
#### TB Resonator
<img width="1200" alt="TB Resonator updated UI example" src="Portfolio/Mockups/tb_resonator.png" />
#### TB Ring Modulation
<img width="1200" alt="TB Ring Modulation updated UI example" src="Portfolio/Mockups/tb_ring_modulation.png" />
#### TB Recorder
<img width="1200" alt="TB Recorder updated UI example" src="Portfolio/Mockups/tb_recorder.png" />
#### TB Shimmer
<img width="1200" alt="TB Shimmer updated UI example" src="Portfolio/Mockups/tb_shimmer.png" />
#### TB Exciter
<img width="1200" alt="TB Exciter updated UI example" src="Portfolio/Mockups/tb_exciter.png" />
#### TB Tape
<img width="1200" alt="TB Tape updated UI example" src="Portfolio/Mockups/tb_tape.png" />
#### TB De-Esser
<img width="1200" alt="TB De-Esser updated UI example" src="Portfolio/Mockups/tb_deesser.png" />
#### TB Filter Table
<img width="1200" alt="TB Filter Table updated UI example" src="Portfolio/Mockups/tb_filter_table.png" />
#### TB Grain Phaser
<img width="1200" alt="TB Grain Phaser updated UI example" src="Portfolio/Mockups/tb_grain_phaser.png" />
#### TB Multiband Compressor
<img width="1200" alt="TB Multiband Compressor updated UI example" src="Portfolio/Mockups/tb_multiband_compressor.png" />
#### TB Geometry Reverb
<img width="1200" alt="TB Geometry Reverb updated UI example" src="Portfolio/Mockups/tb_geometry_reverb.png" />
#### TB AudioPlayer
<img width="1200" alt="TB AudioPlayer updated UI example" src="Portfolio/Mockups/tb_audio_player.png" />
#### TB Ambient
<img width="1200" alt="TB Ambient updated UI example" src="Portfolio/Mockups/tb_ambient.png" />
### Additional portfolio plug-ins

This project has a completed mockup but is not a catalog release. TB Board remains intentionally excluded.

#### TB Board
<img width="1200" alt="TB Board updated UI example" src="Portfolio/Mockups/tb_board.png" />
## 🚀 Installation Guide

### 1. Download
Go to the page of this repository and download the latest version compatible with your Operating System.

### 2. Manual Installation
Extract the downloaded zip/archive file and move the plug-in files to your system's designated audio plug-in folders:

#### **Windows:**
* **VST3:** `C:\Program Files\Common Files\VST3`

#### **macOS:**
* **VST3:** `/Library/Audio/Plug-Ins/VST3`
* **AU (Audio Unit):** `/Library/Audio/Plug-Ins/Components`

## 📄 License
The pre-compiled binaries distributed in this repository are licensed under the terms of the **MIT License**. You are free to use these plug-ins in any commercial or non-commercial musical works. For more detailed information, please refer to the [LICENSE](LICENSE) file.

#P.S
---
I am an independent developer who doesn't currently earn any income from my work. In Korea, you can buy a coffee for $1 (really!). Would you be willing to buy me a cup of coffee?

https://ko-fi.com/teamimpulseimpact
---
Fab is offering free audio sources. Please search for "TII" on Fab!

https://www.fab.com/search?q=tii
---
*Built with passion for the audio community. Enjoy creating!* 🎧

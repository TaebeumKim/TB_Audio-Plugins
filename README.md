<div align="center">
<img width="1280" height="640" alt="TB Audio Plug-ins — 1e DISPLAY icon family" src="assets/social/tb_audio_plugins_social_preview.png" />
</div>

# Update Note

<!-- Keep only updates from the latest three calendar days (KST). Add the newest date at the top whenever this repository is updated. -->

## 2026-12-17

TB Vocoder is now displayed without the Beta label, with an actual UI screenshot. Its existing Windows 3.1.0 release, prices and Windows/macOS downloads are unchanged.

[TB Blender 1.1.0 for Windows](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-blender-windows-v1.1.0) brings cross-synthesis to voices, drums and instruments. Blend samples and generators in Wave 1–4, or route a live sidechain to Wave 4. Four generator presets are included as a separate download.

The Windows x64 VST3 passed host checks at 44.1, 48 and 96 kHz. The installer is unsigned. System-wide setup, listening in a DAW and macOS builds remain untested.

## 2026-12-14

[macOS compatibility update](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugins-macos-arm64-compat-2026-12-14) for Apple Silicon includes 30 updated plug-ins and the first AU and VST3 releases of Ambient, AudioPlayer and Geometry Reverb. Tune 1.0.7 fixes a startup crash and clears the bypass delay on reset. MultiBand Compressor 1.0.2 preserves the original AU automation order when moving to six bands. [Individual installers](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/plugin-macos-installers-compat-2026-12-14) are also available.

All 66 formats passed state restoration, rendering at three sample rates and TB Hub staging checks. Bundles are ad hoc signed. Installers are unsigned and unnotarized. System-wide installation and manual DAW listening remain untested. This build uses the r112 source snapshot with Mac fixes. Windows downloads and prices are unchanged.

## 2026-12-12

Published 29 additional Windows x64 VST3 updates with matching Hub ZIPs, installers and catalog hashes. New features use minor versions; fixes use patch versions. Tune and Multiband Compressor now use the current canonical logos. Filter Table is held because its regression harness still fails. Prices and macOS downloads are unchanged. See the [release manifest](reporting/releases/2026-12-12/README.md).

TB EQ 2.1.0 for Windows adds reference-spectrum loading, capture and level-normalized difference display, and corrects short and oversized processing-block handling. The VST3 host contract is unchanged apart from the version. The macOS downloads and price are unchanged; manual DAW listening and installer execution remain unverified. See the [release](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-eq-windows-v2.1.0).

TB Tube 1.0.1 for Windows fixes Grain texture timing when automation crosses zero. Host block sizes now produce consistent results. See the [release](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-tube-windows-v1.0.1).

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

The catalog currently contains 37 plug-ins. One additional project has a portfolio mockup: the intentionally unreleased TB Board.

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
#### TB Noise Remover
<img width="1200" alt="TB Noise Remover updated UI example" src="Portfolio/Mockups/tb_noise_remover.png" />
#### TB Parallel Reverb
<img width="1200" alt="TB Parallel Reverb updated UI example" src="Portfolio/Mockups/tb_parallel_reverb.png" />
#### TB Scrambler
<img width="1200" alt="TB Scrambler updated UI example" src="Portfolio/Mockups/tb_scrambler.png" />
#### TB Spectral Transient Shaper
<img width="1200" alt="TB Spectral Transient Shaper updated UI example" src="Portfolio/Mockups/tb_transient_shaper.png" />
#### TB Tune
<img width="1200" alt="TB Tune updated UI example" src="Portfolio/Mockups/tb_tune.png" />
#### TB Volume
<img width="1200" alt="TB Volume updated UI example" src="Portfolio/Mockups/tb_volume.png" />
#### TB Vocoder
<img width="1200" alt="TB Vocoder actual UI screenshot" src="Portfolio/Mockups/tb_vocoder.png" />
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
#### TB Blender

[Windows x64 VST3](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/tag/tb-blender-windows-v1.1.0) · [Four generator presets (ZIP)](https://github.com/TaebeumKim/TB_Audio-Plugins/releases/download/tb-blender-windows-v1.1.0/TB-Blender-1.1.0-Presets.zip)

To try the blend without external sample files, insert TB Blender on a track with audio, extract the ZIP and open **Hybrid Voice.tbblender** from **Load preset...**. It combines three generators and leaves Wave 4 available for a sidechain. The current plug-in download is Windows only.

<img width="1200" alt="TB Blender with the Wave 1 wavetable generator open" src="Portfolio/Mockups/tb_blender.png" />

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

# 🎛️ OmniSplit: Multi-Domain Modular Audio Processing & Spectral Splitting Suite
### Developed by **mtyas** | VST3 • CLAP • AU • Standalone (Windows / macOS / Linux)

[![Latest Release](https://img.shields.io/github/v/release/mtyas/OmniSplit?color=brightgreen&label=Download%20Release)](https://github.com/mtyas/OmniSplit/releases/latest)
[![Presets](https://img.shields.io/badge/Algorithms-35%20Studio%20FX-purple.svg)](MANUAL.md#42-effect-categories--algorithms)
[![Format](https://img.shields.io/badge/Formats-VST3_%7C_CLAP_%7C_AU_%7C_Standalone-green.svg)](https://github.com/free-audio/clap)
[![Tests](https://img.shields.io/badge/Tests-Passing-brightgreen.svg)]()
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20My%20Work-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/mtyas)

---

> ### ⚡ Quick Action & Links
> - [📥 **Download Latest Binaries (Windows / macOS / Linux)**](https://github.com/mtyas/OmniSplit/releases/latest)
> - [📖 **Read Full User Manual (`MANUAL.md`)**](MANUAL.md)
> - [🎛️ **Studio Ecosystem Routing (Pairs Well With)**](#️-pairs-well-with-studio-ecosystem-synergy)
> - [✂️ **6 Multi-Domain Pre-Processor Splitters**](#️-6-multi-domain-real-time-decomposition-splitters)

---

## 🔊 Sonic Transformation & Overview

**OmniSplit** is a modular sound design workstation and surgical mixing suite. Rather than applying effects across an entire audio signal, OmniSplit deconstructs incoming audio across **6 real-time physical and mathematical decomposition domains**:

1. **Transient / Sustain**: Separate the instantaneous impact click from the low-frequency resonant body.
2. **3-Band ZDF Filterbank**: Isolate Low, Mid, and High frequency bands with Zero-Delay Feedback state variable filters.
3. **Mid / Side Stereo**: Decouple centered in-phase mono power from wide out-of-phase stereo ambience.
4. **Dynamic Amplitude**: Split loud transient peaks from subtle background tails, room ambience, and ghost notes.
5. **Spectral Harmonicity**: Isolate steady tonal harmonic content from stochastic noise and breath textures. The **HQ** switch splits every frequency on its own, which is far cleaner but adds about 75 ms of latency (your DAW compensates for it on playback).
6. **Phase / Spatial Correlation**: Separate phase-coherent mono signals from diffuse, decorrelated stereo fields.

Route each decomposed stream through an **8-slot modular effects rack** featuring **35 studio-grade DSP algorithms**—including analog tape saturators, Chebyshev wavefolders, granular reverse glitchers, FET compressors, and Dattorro shimmer reverbs. Patch the connections by pulling cables from left to right, and modulate the knobs by dragging an LFO, envelope follower, Turing machine, macro or XY pad onto them.

---

## 📸 Interface & Visual Tour

<p align="center">
  <img src="docs/images/omnisplit_full.png" alt="OmniSplit Multi-Domain Interface" width="100%">
</p>

*Page 1, the Transient split: the last three seconds of sound taken apart into Attack and Body. The ring and the dot on Release show that an LFO is moving it.*

### 🖱️ How the window works

- **Five numbered pages**: `1 Split`, `2 Effects`, `3 Routing`, `4 Modulators` and `5 Mod matrix`, in the order the sound takes. Presets, Listen, the level meters and the output controls stay at the top of every page.
- **47 presets in ten categories**: click the preset name for the list, with search, favourites, the last ones used and a random pick.
- **Edit in the pictures**: drag the threshold line, the filter dots, the compressor curve, the reverb tail or the LFO wave. The knobs follow, and the picture shows what you will hear.
- **Modulate by dragging**: pull a source from the strip at the bottom onto any knob that can be modulated. A ring and a dot on the knob show the movement.
- **Every knob**: hold Shift for fine steps, double-click to reset, click the value to type one ("2k", "-6 dB", "1/8"), right-click for the rest.
- **Any size**: drag the corner. The window remembers its size.

### 🔍 The pages

| 1 Split: six ways to take a sound apart | 2 Effects: eight slots |
| :---: | :---: |
| ![Pre-Processor Splitters](docs/images/omnisplit_preprocess_splitters.png) | ![8-Slot Effects Rack](docs/images/omnisplit_fx_rack.png) |
| *The 3-band filter over the live spectrum. Drag the dots; the wheel over a dot sets its Q. The small meters on the tabs show what comes out of every splitter.* | *Each slot picks one of 35 effects, where its sound comes from and where it goes, and draws what the effect does.* |

| 3 Routing: pull the cables | 4 Modulators: LFOs, followers, Turing machines, macros and pads |
| :---: | :---: |
| ![Audio Routing Diagram](docs/images/omnisplit_routing_diagram.png) | ![Modulators Panel](docs/images/omnisplit_modulators.png) |
| *The same slots as a patch bay: splits on the left, buses on the right. Moving dots on a cable mean sound. Connections that would make a loop are refused.* | *3 LFOs, 3 envelope followers, 2 Turing machines, 4 macros and 2 pads that record and loop a movement.* |

| 5 Mod matrix: every connection in one list |
| :---: |
| ![Modulation matrix](docs/images/omnisplit_mod_matrix.png) |
| *What you dragged onto a knob appears here with its amount, up or down, and its movement right now.* |

---

## 🌟 Innovation Spotlight: Standout Breakthroughs

> [!IMPORTANT]
> ### ✂️ 6 Multi-Domain Real-Time Decomposition Splitters
> Conventional audio plugins only offer simple multiband crossovers. OmniSplit operates across 6 distinct physical and mathematical dimensions:
> - **Energy-Ratio Transient Splitter**: Isolates the attack click from sustain body; together they add up to the original again.
> - **3-Band Zero-Delay Feedback (ZDF) Filterbank**: 3 fully parametric SVF channels (LP, HP, BP, Peak, Notch, Shelf) with zero delay.
> - **Mid/Side Linear Matrix**: Decouples mono fundamentals from stereo spatial width.
> - **Dynamic Ballistics Splitter**: Splits audio into High (Loud/Forte) vs Low (Quiet/Floor) with smooth soft-knee curves.
> - **Spectral Harmonicity Filterbank**: Separates pitched tonal harmonics from stochastic noise texture.
> - **Phase Correlation Estimator**: Isolates centered in-phase mono audio from wide decorrelated stereo ambience.

> [!TIP]
> ### 🔌 Interactive Visual Cable Patching & 25-Source Input Matrix
> Every slot in the 8-effect rack can independently listen to any of the 16 pre-processor split streams or feed from other effect slots. The **Interactive Audio Routing Diagram** lets you drag visual patch cables to build series and parallel chains without added latency. Connections that would feed a slot back into itself are refused, so a patch can never run away.

---

## 🎛️ Pairs Well With: Studio Ecosystem Synergy

OmniSplit is the ultimate downstream surgical processor for the **MTYAS Audio Suite**:

```
         +-----------------+  +-----------------+  +-----------------+
         | FORGE64 (Drums) |  | NeoOrgan (Org)  |  | CrossMod (Syn)  |
         | Multi-out stems |  | Leslie rotor    |  | Screaming FM    |
         +--------+--------+  +--------+--------+  +--------+--------+
                  |                    |                    |
                  | Kick Stem          | Stereo Rotor       | Complex Lead
                  +--------------------+--------------------+
                                       |
                                       v
                     +--------------------------------------+
                     |          OmniSplit (Audio FX)        |
                     | - Surgical Transient / Sustain Split |
                     | - Mid / Side & Spatial Decoupling    |
                     | - 8-Slot Modular Effects Rack        |
                     +--------------------------------------+
```

### 1. 🥁 FORGE-64 $\to$ OmniSplit (Surgical Kick Stem Transient & Body Decoupling)
- **Why It Pairs**: Applying heavy overdrive, bitcrushing, or wavefolding to a full kick drum ruins the sub-bass low end and creates phase-cancellation mud.
- **Workflow**: Route FORGE-64's **Kick Drum Out** into **OmniSplit**. Engage the **Transient Splitter**:
  - **Attack (Transient Click)**: The instantaneous initial click of the beater hitting the drumhead dictates the rhythm. Route this stream into OmniSplit's *Chebyshev Wavefolder* or *Bitcrusher* to slice through dense mixes with razor-sharp definition.
  - **Body (Sustain Boom)**: The low-frequency 50 Hz sub boom dictates the groove. Keep this stream completely clean and uncompressed, locking the sub-bass foundation with flawless phase coherence.

### 2. 🎪 Neo-Organ $\to$ OmniSplit (Rotary Speaker Mid/Side & Spatial Separation)
- **Why It Pairs**: The Leslie rotary speaker creates a lush, swirling stereo Doppler effect. However, heavy stereo modulation on low organ tonewheels creates center-image weakness.
- **Workflow**: Route Neo-Organ into OmniSplit. Use the **Mid/Side Splitter** or **Phase / Spatial Splitter**:
  - Keep the **Mid (In-Phase Mono)** channel clean and focused, centering the organ's fundamental 16' and 8' tonewheel frequencies.
  - Route the **Side (Spatial Out-of-Phase)** stream through OmniSplit's *Stereo Tape Echo* or *Dattorro Shimmer Reverb* for an enormous swirling halo that never weakens the mix center.

### 3. 🎛️ CrossMod $\to$ OmniSplit (Extreme Timbre Deconstruction)
- **Why It Pairs**: Extreme Through-Zero FM (TZFM) and oscillator sync produce aggressive high-frequency sidebands.
- **Workflow**: Route CrossMod into OmniSplit. Use the **Spectral Harmonicity Splitter** to separate the pure tonal pitched core from the noisy FM sidebands, applying pitch shifting or granular reverse delays exclusively to the inharmonic frequencies.

---

## 🧩 35 Studio-Grade DSP Algorithms

- **Dynamics**: VCA Compressor, Opto Compressor, FET Compressor, Noise Gate.
- **Equalizers & Filters**: 4-Band Parametric EQ, 8-Band Graphic EQ, Tilt EQ, Dual HP/LP ZDF Filter, Bandpass & Notch Filter.
- **Distortion & Saturation**: Hard Clipper, Tube Saturation, Wavefolder, Germanium Fuzz, Octave Fuzz, Overdrive, Analog Tape Saturation, with a 4× oversampled HQ mode. The Transient and Dynamic splitters can follow a sidechain input.
- **Glitch & Granular**: Bitcrusher, Stutter Repeater, Tape Stop Glitch, Reverse Slice, Granular Jitter.
- **Pitch & Modulation**: Pitch Shifter ($\pm 24\text{ st}$), Frequency Shifter, Multi-Voice Stereo Chorus, Flanger, 8-Stage Phaser, Tremolo / Auto-Pan.
- **Delays & Echo**: Stereo Delay, Ping-Pong Delay, Analog Tape Echo.
- **Reverberation**: Room Reverb, Hall Reverb, Plate Reverb, Spring Reverb, Dattorro Shimmer Reverb.

---

## 📦 Downloads & Installation

Pre-compiled production releases for Windows, macOS, and Linux are available from the [**Releases Page**](https://github.com/mtyas/OmniSplit/releases/latest):

| OS / Platform | Download Package | Included Formats | Architecture |
| :--- | :--- | :--- | :--- |
| **Windows** | [📥 **OmniSplit-Windows-x64.zip**](https://github.com/mtyas/OmniSplit/releases/latest/download/OmniSplit-Windows-x64.zip) | VST3, CLAP, Standalone (`OmniSplit.exe`) | x86_64 |
| **macOS** | [📥 **OmniSplit-macOS-Universal.zip**](https://github.com/mtyas/OmniSplit/releases/latest/download/OmniSplit-macOS-Universal.zip) | VST3, CLAP, AudioUnit (`.component`), Standalone (`OmniSplit.app`) | Universal (Apple Silicon & Intel) |
| **Linux** | [📥 **OmniSplit-Linux-x64.zip**](https://github.com/mtyas/OmniSplit/releases/latest/download/OmniSplit-Linux-x64.zip) | VST3, CLAP, Standalone | x86_64 |

---

## ⚙️ Architecture & Engineering Specifications

- **C++20 & JUCE 8 Framework**: Fully vector-optimized DSP pipeline.
- **Zero-Allocation Audio Thread**: 100% lock-free processing with zero dynamic allocations during playback.
- **Nothing Gets Lost**: At their default levels, the two halves of the Transient, Dynamic, Harmonic and Phase & Spatial splits add up to the sound that came in, and so do Mid and Side. The three filters are free and may overlap.

### Building from Source

```bash
git clone --recursive https://github.com/mtyas/OmniSplit.git
cd OmniSplit
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --target OmniSplit_All
```

---

## ☕ Support & Community

If OmniSplit transforms your sound design, please consider supporting ongoing development:

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20My%20Work-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/mtyas)

---

## Support & Donations

To support my work and encourage me to do more, please consider leaving a tip at [https://ko-fi.com/mtyas](https://ko-fi.com/mtyas).

[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-Support%20My%20Work-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/mtyas)

---

## 📄 License

Copyright © 2026 **mtyas**. All rights reserved.  
Crafted with [JUCE](https://juce.com) and [CLAP Extensions](https://github.com/free-audio/clap).
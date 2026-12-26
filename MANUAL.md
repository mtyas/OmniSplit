# 📖 OmniSplit User Manual & Technical Reference
### Multi-Domain Modular Audio Processing & Spectral Splitting Suite
#### Developed by **mtyas** | Version 1.2.0

---

## 📑 Table of Contents
1. [Introduction & Philosophy](#1-introduction--philosophy)
   - [1.1 The Window](#11-the-window)
2. [Signal Flow & System Architecture](#2-signal-flow--system-architecture)
3. [The 6 Pre-Processor Splitters](#3-the-6-pre-processor-splitters)
   - [3.1 Transient / Sustain Splitter](#31-transient--sustain-splitter)
   - [3.2 3-Band Zero-Delay Feedback (ZDF) Filterbank](#32-3-band-zero-delay-feedback-zdf-filterbank)
   - [3.3 Mid / Side & L/R Matrix](#33-mid--side--lr-matrix)
   - [3.4 Dynamic Amplitude Splitter](#34-dynamic-amplitude-splitter)
   - [3.5 Spectral & Harmonic Decomposition](#35-spectral--harmonic-decomposition)
   - [3.6 Phase & Spatial Correlation Splitter](#36-phase--spatial-correlation-splitter)
4. [Modular Effects Rack (8 Slots & 35 Algorithms)](#4-modular-effects-rack-8-slots--35-algorithms)
   - [4.1 Universal 25-Source Input Routing](#41-universal-25-source-input-routing)
   - [4.2 Effect Categories & Algorithms](#42-effect-categories--algorithms)
   - [4.3 Tempo Synchronization & Musical Subdivisions](#43-tempo-synchronization--musical-subdivisions)
5. [Audio Routing Matrix & Interactive Patching](#5-audio-routing-matrix--interactive-patching)
6. [Modulation Engine & Matrix](#6-modulation-engine--matrix)
   - [6.1 3 PolyBLEP LFOs](#61-3-polyblep-lfos)
   - [6.2 3 Multi-Source Envelope Followers](#62-3-multi-source-envelope-followers)
   - [6.3 2 Turing Machine Shift Registers](#63-2-turing-machine-shift-registers)
   - [6.4 4 Global Macros & 2 Loopable XY Pads](#64-4-global-macros--2-loopable-xy-pads)
   - [6.5 Connecting & the Modulation Matrix](#65-connecting--the-modulation-matrix)
7. [Master Section & 4 Stereo Output Buses](#7-master-section--4-stereo-output-buses)
8. [Preset Management & Undo / Redo](#8-preset-management--undo--redo)
9. [Technical Specifications & Performance](#9-technical-specifications--performance)

---

## 1. Introduction & Philosophy

**OmniSplit** is an advanced modular audio processor designed to break free from traditional serial and parallel effect topologies. Instead of processing an entire mix or instrument as a single monolithic block, OmniSplit decomposes the incoming signal across **6 physical and mathematical decomposition domains**:

1. **Time / Envelope**: Transient attack onsets vs decaying sustain body.
2. **Frequency**: 3-band parametric Zero-Delay Feedback (ZDF) isolation.
3. **Stereo Field**: Mid (mono center), Side (stereo difference), and discrete Left/Right channels.
4. **Dynamics**: High-energy peaks/loud sections vs low-level quiet floor/ghost notes.
5. **Harmonics**: Steady-state pitched sinusoids vs stochastic noise/residual texture.
6. **Spatial Phase**: Correlated in-phase center energy vs diffuse decorrelated spatial cues.

Each of these **16 discrete audio streams** can be routed into an **8-slot modular effects rack** equipped with 35 studio-grade algorithms (delays, reverbs, distortions, modulations, glitch/granular, and dynamics), patching from slot to slot, and a modulation matrix with live visual feedback.

### 1.1 The Window

![The Split page](docs/images/omnisplit_full.png)

**Five numbered pages** follow the path of the sound: **1 Split** takes it apart, **2 Effects** holds the eight slots, **3 Routing** shows the same slots as a patch bay, **4 Modulators** holds everything that moves by itself, and **5 Mod matrix** lists the connections between modulators and knobs.

**The top bar** is the same on every page: presets, Undo, Redo and A B on the left, Listen, Match and Difference in the middle, then the input and output levels, Dry / Wet, Output, the output routing, the limiter and HQ.

**The MODULATION strip** at the bottom is also on every page. Drag a source onto a knob to connect them, click a source to open its settings, and right-click it to see what it moves.

**Knobs**
- Drag up or down to turn. Hold **Shift** for fine steps.
- **Double-click** to go back to the default.
- **Click the value** to type one, with or without its unit: `2k`, `1.5 kHz`, `-6`, `50 %`, `L 30`, `0.2 s`.
- **Right-click** for the reset, the typed value and the modulation.
- A ring and a moving dot around a knob show how a modulator moves it now.
- Controls that do nothing with the current settings are faint, such as the Gain of a low-pass filter.

**Pictures** can be edited directly. Drag the dots and lines; Shift makes the movement finer, the mouse wheel over a dot changes its second value (such as Q), and a double-click resets it.

**Size**: drag the bottom right corner. Everything grows with the window, and it opens again at the size you left it.

---

## 2. Signal Flow & System Architecture

```
                                      [ INCOMING AUDIO (L/R) ]
                                                 │
  ┌──────────────────────────────────────────────┴──────────────────────────────────────────────┐
  │                                   6 PRE-PROCESSOR SPLITTERS                                │
  │  ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────┐ ┌──────────┐ │
  │  │  Transient   │ │ 3-Band ZDF   │ │ Mid / Side   │ │ Dynamic      │ │ Spectral │ │ Phase /  │ │
  │  │  Splitter    │ │ Filterbank   │ │ & L/R Matrix │ │ Splitter     │ │ Harmonic │ │ Spatial  │ │
  │  └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └──────┬───────┘ └───┬──────┘ └───┬──────┘ │
  │         │ Attack         │ Band 1         │ Mid/Side       │ Dyn High    │ Harm       │ InPhase│
  │         │ Body           │ Band 2         │ Left/Right     │ Dyn Low     │ Noise      │ Spatial│
  │                          │ Band 3                                                              │
  └─────────┼────────────────┼────────────────┼────────────────┼─────────────┼────────────┼────────┘
            └────────────────┴────────┬───────┴────────────────┴─────────────┴────────────┘
                                      ▼
                        [ 16 REAL-TIME AUDIO STREAMS ]
                                      │
                                      ▼
             [ 8-SLOT MODULAR EFFECTS RACK (Topological DAG Engine) ]
              Each slot selects from 16 Sources + 8 Inter-Slot Out Feeds
                                      │
                                      ▼
          [ 4 STEREO OUTPUT BUSES: Bus 1 (Main), Bus 2, Bus 3, Bus 4 ]
```

All 6 pre-processors operate with **zero real-time memory allocations** and **unconditionally stable DSP**, and at their default levels the two halves of a split add up to the input again ($\text{Split A} + \text{Split B} = \text{Input}$). The exception is the 3-band filterbank, whose filters are free and may overlap.

---

## 3. The 6 Pre-Processor Splitters

These are the six tabs on page **1 Split**. All of them run at the same time; the small meters on the tabs show what each one puts out. Every output has a **LISTEN** button that plays it on its own, before the effects.

![The 3-band filter](docs/images/omnisplit_preprocess_splitters.png)

### 3.1 Transient / Sustain Splitter
Separates percussive attack onsets from sustain body energy using dual fast/slow ballistics and lookahead delay.
- **In the pictures**: The left one shows the last three seconds, taken apart; drag its line for the threshold. The right one sends one test hit through the splitter: drag the dot sideways for Attack and up or down for Sensitivity, and the upright line for Release.
- **Detection**: `Fast / Sharp` for drums, `Smooth / RMS` for softer material, or `Hybrid Dual-Band`.
- **Attack (ms)**: Detection integration window ($1.0 \dots 100.0\text{ ms}$).
- **Release (ms)**: Sustain tracking recovery time ($10.0 \dots 500.0\text{ ms}$).
- **Sensitivity**: How easily a rise in level counts as a hit ($0 \dots 100\%$).
- **Threshold (dB)**: Sounds quieter than this are always Body ($-60.0 \dots 0.0\text{ dB}$).
- **Attack / Body**: Turns the Attack or the Body down with one knob. In the middle both are at their full level. (In version 1.1 this knob was in the top bar.)
- **Lookahead**: Lets the splitter react before a hit arrives ($0 \dots 10\text{ ms}$). Your DAW compensates for the delay.
- **Attack Stream / Body Stream**: Level ($-60 \dots +6\text{ dB}$), pan, solo and mute for each stream.
- **Sidechain**: The splitter follows the plugin's sidechain input instead of the sound itself, so a kick on another track can decide what counts as attack in a pad. Send the track to OmniSplit's sidechain input in your DAW. The Dynamic Amplitude Splitter follows it too. Without a signal connected it has no effect.
- **Outputs**: `Attack`, `Body`.

### 3.2 3-Band Zero-Delay Feedback (ZDF) Filterbank
3 independent, fully parametric filter bands utilizing Andy Simper ZDF State Variable Filter topologies.
- **In the picture**: Drag a dot sideways for the frequency and up or down for the gain or the resonance. The wheel over a dot sets its Q. The live spectrum of the input is drawn behind the curves.
- **Filter Shapes**: LowPass 12/24dB, HighPass 12/24dB, BandPass, Peak/Bell, Notch, LowShelf, HighShelf.
- **Frequency**: $20.0\text{ Hz} \dots 20.0\text{ kHz}$.
- **Q**: $0.1 \dots 10.0$.
- **Gain**: $\pm 18.0\text{ dB}$.
- **Drive**: $1.0\text{x} \dots 4.0\text{x}$ analog warmth saturation.
- **Solo / Mute**: Per-band auditioning.
- **Outputs**: `Filter 1`, `Filter 2`, `Filter 3`.

### 3.3 Mid / Side & L/R Matrix
Encodes stereo audio into sum (Mid) and difference (Side) components, alongside isolated Left and Right feeds.
- **In the picture**: The sound as a stereo image, with the middle upwards and the sides across. Drag the right dot to make the sides wider and the top dot to turn the balance.
- **Stereo Width**: Mid/Side ratio scaling ($0.0 = \text{Mono}, 1.0 = \text{Original}, 2.0 = \text{Extra Wide}$).
- **L/R Balance**: Panning offset ($-1.0\dots +1.0$).
- **Outputs**: `Mid (M)`, `Side (S)`, `Left (L)`, `Right (R)`.

### 3.4 Dynamic Amplitude Splitter
Separates loud peaks and forte transients from quiet floor details, ghost notes, and ambient reverb tails.
- **In the picture**: The white dot is the level now. Drag the middle dot for the threshold and the top one for the knee.
- **Threshold**: Separation level ($-60.0 \dots 0.0\text{ dB}$).
- **Attack / Release**: Envelope detector tracking ballistics ($0.5 \dots 300\text{ ms}$ / $5 \dots 1500\text{ ms}$).
- **Knee (dB)**: Soft-knee transition curve ($0.1 \dots 24.0\text{ dB}$) with Hermite interpolation.
- **Outputs**: `Dynamic High`, `Dynamic Low`.

### 3.5 Spectral & Harmonic Decomposition
An 8-band Zero-Delay Feedback tracking filter bank separates pitched steady-state sinusoids from unpitched noise and residual texture.
- **In the picture**: Drag the lower dot for the sensitivity and the upper one for the focus.
- **HQ**: Splits each frequency on its own, which is much cleaner but delays the sound by about 75 ms. Your DAW makes up for that on playback; leave it off to play live.
- **Harmonic Sensitivity**: Tracking threshold ($0.0 \dots 1.0$).
- **Spectral Focus**: Selectivity exponent ($0.0 \dots 1.0$).
- **Smoothing Time**: Time constant ($1.0 \dots 100.0\text{ ms}$).
- **Outputs**: `Harmonic` (Pitched / Tonal), `Noise` (Stochastic / Residual).

### 3.6 Phase & Spatial Correlation Splitter
Instantaneous cross-channel correlation estimator ($\rho = \frac{2\langle L,R\rangle}{\langle L,L\rangle + \langle R,R\rangle}$) separating centered mono energy from diffuse out-of-phase stereo ambience.
- **In the picture**: How alike left and right were in the last three seconds. Drag the line to set the threshold.
- **Spatial Threshold**: Correlation boundary cutoff ($0.0 \dots 1.0$).
- **Window (ms)**: Correlation window length ($2.0 \dots 80.0\text{ ms}$).
- **Spatial Spread**: Stereo diffusion multiplier ($0.5 \dots 2.0$).
- **Outputs**: `In-Phase` (Mono Coherent), `Spatial` (Decorrelated Diffuse).

---

## 4. Modular Effects Rack (8 Slots & 35 Algorithms)

![The Effects page](docs/images/omnisplit_fx_rack.png)

Page **2 Effects** shows the eight slots side by side. **+ Add effect** opens the list of effects. Each slot draws what its effect does: drag the handles in that picture, turn the wheel over a handle for its third setting, and double-click it to reset. **IN FROM** and **OUT TO** are the same connections as the cables on page 3.

### 4.1 Universal 25-Source Input Routing
Each of the 8 effect slots can select its input feed independently from 25 available choices:
- `[0] Disconnected`
- `[1] Stereo In`
- `[2] Attack` | `[3] Body`
- `[4..6] Filter 1, Filter 2, Filter 3`
- `[7..8] Left (L), Right (R)`
- `[9..10] Mid (M), Side (S)`
- `[11..12] Dynamic High, Dynamic Low`
- `[13..14] Harmonic, Noise`
- `[15..16] In-Phase, Spatial`
- `[17..24] Slot 1..8 Output (Direct Inter-Slot Patching)`

### 4.2 Effect Categories & Algorithms

1. **Dynamics**:
   - `VCA Compressor`: Snappy, punchy modern feedforward compressor.
   - `Opto Compressor`: Smooth, program-dependent optical leveling amplifier.
   - `FET Compressor`: Ultra-fast peak limiter with aggressive saturation.
   - `Noise Gate`: Downward expander/gate with variable threshold and decay.

2. **Equalizers & Filters**:
   - `Parametric EQ`: 4-band surgical bell/shelf equalizer.
   - `Graphic EQ`: 8-band octave graphic equalizer.
   - `Tilt EQ`: One-knob tonal balance tilt filter.
   - `Dual HP/LP Filter`: Cascade 24dB Butterworth high-pass and low-pass filters.
   - `Bandpass & Notch`: Dual resonant peak/notch filter.

3. **Distortions & Saturation**:
   *With **HQ** on (top right), these run at four times the sample rate. That removes most of the harsh, out-of-tune overtones that heavy distortion adds to high notes, at the cost of more CPU. The oversampling shifts the sound by a few samples at most, so mixing the same signal in unprocessed can change its highest frequencies slightly. Older projects open with HQ off and sound as before.*
   - `Hard Clip`: Brickwall digital clipper for crisp, aggressive transients.
   - `Tube Saturation`: Asymmetric 12AX7 triode model with warm even-order harmonics.
   - `Wavefolder`: Multi-stage West Coast analog wavefolder.
   - `Germanium Fuzz`: Vintage soft-knee germanium diode fuzz.
   - `Octave Fuzz`: Full-wave rectified octave-up fuzz.
   - `Overdrive`: Symmetrical soft-clipping TS-style overdrive.
   - `Tape Saturation`: Magnetic hysteresis saturation with HF loss and tape compression.

4. **Glitch & Granular**:
   - `Bitcrusher`: Variable sample rate reduction and bit resolution down to 1-bit.
   - `Stutter Repeater`: Beat-synced buffer repeater with loop decay.
   - `Tape Stop Glitch`: Motor inertia tape stop effect.
   - `Reverse Slice`: Real-time audio buffer reversal with crossfade windowing.
   - `Granular Jitter`: Multi-grain pitch jitter and position scatter.

5. **Pitch & Modulation**:
   - `Pitch Shifter`: Phase-vocoder style pitch shifter ($\pm 24\text{ semitones}$).
   - `Frequency Shifter`: Bode frequency shifter with independent up/down sidebands.
   - `Stereo Chorus`: Multi-voice modulated bucket-brigade delay chorus.
   - `Flanger`: Through-zero flanger with negative and positive feedback.
   - `Phaser`: 8-stage allpass phaser with feedback resonance.
   - `Tremolo / Auto-Pan`: LFO amplitude modulation with stereo phase offset.

6. **Delays & Reverberation**:
   - `Stereo Delay`: Dual-channel delay with independent L/R time and crossfeed.
   - `Ping-Pong Delay`: Bouncing stereo delay with stereo width control.
   - `Tape Echo`: Analog tape delay with wow, flutter, and tape head saturation.
   - `Room Reverb`: Dense early reflections for acoustic drum and vocal spaces.
   - `Hall Reverb`: Large lush concert hall reverberation with HF damping.
   - `Plate Reverb`: Bright, dense metallic plate reverb.
   - `Spring Reverb`: Vintage dual-spring reverb with physical boing dispersion.
   - `Shimmer Reverb`: Dattorro reverb tank with integrated pitch-shifted feedback loop ($\pm 24\text{ semitones}$).

### 4.3 Tempo Synchronization & Musical Subdivisions
All time-based parameters feature 14 musical subdivisions synchronized to host DAW tempo:
- `Free` (Millisecond / Hz rate)
- Subdivisions: `1/32`, `1/16`, `1/8T`, `1/16D`, `1/8`, `1/4T`, `1/8D`, `1/4`, `1/2T`, `1/4D`, `1/2`, `1 Bar`, `2 Bars`, `4 Bars`.

---

## 5. Audio Routing Matrix & Interactive Patching

![The Routing page](docs/images/omnisplit_routing_diagram.png)

Page **3 Routing** shows how the sound flows, from left to right:
- **Left**: The whole input and the 16 splits, each with its level.
- **Middle**: The 8 effect slots with their picture, In and Out knobs and on/off switch. Drag a slot to place it where you like; a button puts them back in their rows.
- **Right**: The 4 stereo output buses.
- **Patching**: Pull a cable from an output to an input. Pick up the end of a cable to move it. Double-click a cable, or drop its end anywhere empty, to remove it. Dots moving along a cable mean that sound runs through it. Connections that would make a feedback loop are refused.

---

## 6. Modulation Engine & Matrix

![The Modulators page](docs/images/omnisplit_modulators.png)

### 6.1 3 PolyBLEP LFOs
- **In the picture**: Drag the dot sideways for the speed and up for the smoothing. The upright line shows where the wave is now.
- **Waveforms**: Sine, Triangle, Sawtooth, Square, Sample & Hold, Random Smooth.
- **Rate**: $0.01\text{ Hz} \dots 50.0\text{ Hz}$ (**FREE**) or $1/32 \dots 8\text{ Bars}$ (**SYNC**, follows the tempo of your DAW).
- **Smooth**: Rounds the corners of the wave ($0 \dots 100\%$).

### 6.2 3 Multi-Source Envelope Followers
- **Audio Inputs**: The input itself, or any of the splits.
- **In the picture**: Drag the dots on the left for attack and release; the right side shows what the follower does now.
- **Controls**: Attack ($1\dots 500\text{ ms}$), Release ($5\dots 2000\text{ ms}$), Gain ($0.1\dots 10\text{x}$).

### 6.3 2 Turing Machine Shift Registers
- Generative pseudo-random shift registers generating evolving melodies and modulation.
- **In the picture**: The loop of random bits. Drag the line to make it 4, 8, 16 or 32 steps long.
- **Controls**: Change ($0\dots 100\%$, how often a bit flips), Speed or a note length in SYNC, Glide.

### 6.4 4 Global Macros & 2 Loopable XY Pads
- **Macros 1..4**: One knob for many. Drag MAC 1 to MAC 4 from the strip onto everything the macro should move.
- **XY Pads 1 & 2**: Bipolar 2D vector pads that can loop a movement. Press **REC**, then draw on the pad (up to 15 seconds). **LOOP** plays the movement and **CLEAR** forgets it. When you let go, the movement loops. It is saved with projects and presets, and keeps running with the window closed. **Speed** can be modulated from the matrix.

### 6.5 Connecting & the Modulation Matrix

![The Mod matrix page](docs/images/omnisplit_mod_matrix.png)

- **Drag to connect**: Pull a source from the strip at the bottom onto a knob. It starts at +25 %. Right-click the knob to change or remove it.
- Page **5 Mod matrix** lists all 8 connections with their amount, up or down ($\pm 100\%$), and their movement right now. You can also fill in a row yourself. Double-click an amount for 0, and **Clear** removes the row.
- There are **21 modulation sources** (LFOs, followers, Turing machines, macros, both directions of the pads, and the levels of Attack, Body and the three filters) and **74 destinations**.

---

## 7. Master Section & 4 Stereo Output Buses

OmniSplit features **4 independent stereo output buses**:
- **Bus 1 (Main 1+2)**: Default master mix bus with split balance and master dry/wet crossfading.
- **Bus 2 (Aux 3+4)**: Secondary stem / external sidechain send.
- **Bus 3 (Aux 5+6)**: Multi-channel stem 2.
- **Bus 4 (Aux 7+8)**: Multi-channel stem 3 / FX return.

When several slots end on the same bus, OmniSplit lowers it to keep headroom: by 3 dB for two slots, by 6 dB for four. **Output** makes up for it, and the factory presets already do.

**Output controls** (top right):
- **Dry / Wet**: How much you hear of the result, against the sound that came in.
- **Output** and **LIMITER**: The level at the end. The limiter keeps it below 0 dB.
- **IN / OUT**: The level before and after OmniSplit. Red means too loud; click to reset the numbers.

**Output routing** (menu at the top right):
- **Stereo mix**: Every bus on the main output.
- **Attack and Body apart**: The Attack stream on Bus 1 and the Body stream on Bus 2, without effects.
- **Auto (as in the DAW)**: Each bus on its own output if your DAW has it switched on, otherwise all on the main output. This is the default, and older projects open with it.

**Compare controls** (top centre):
- **Listen**: Plays one split on its own, before the effects.
- **MATCH**: Keeps the processed sound as loud as the input, so you can compare fairly. The gain applied is shown beside it.
- **DIFFERENCE**: Plays only what OmniSplit adds or takes away. Silence means nothing changed.

---

## 8. Preset Management & Undo / Redo

![The preset list](docs/images/omnisplit_presets.png)

- **47 factory presets in ten categories**: Utility, Drums, Bass, Guitar, Keys, Synth, Vocals, Ambient, Glitch and Mix. They use all six splitters, and each is about as loud as the sound without OmniSplit, so you compare the sound and not the level.
- **The preset list**: Click the preset name to open it. On the left, choose all presets, your favourites, the last ones you used, your own, or one category. The arrows beside the name and **Random** stay within that choice.
- **Search and Favourites**: Click the preset name to open the list. Type to search in the names; click a star to mark a favourite, and **Favourites** to see only those. A click or the up and down keys load a preset while the list stays open, so you can try one after the other. Return, a double-click, Escape or a click outside close it.
- **User Presets**: Save and load custom `.xml` presets in your Documents folder, under `mtyas/OmniSplit/Presets`, on every system. **Import** loads a preset file from anywhere else, and **Delete** removes one of your own.
- **Full Undo / Redo**: Steps back and forward through your changes, also with Ctrl/Cmd + Z and Ctrl/Cmd + Shift + Z.
- **A B**: Keeps two versions of the sound to compare: click to switch, right-click to copy the one you hear to the other. B starts as a copy of A. Undo starts afresh after a switch, and only the version you hear is saved with the project.

---

## 9. Technical Specifications & Performance

- **Supported Formats**: VST3, CLAP, Standalone (Windows, macOS, Linux).
- **Audio Processing**: 64-bit internal floating-point DSP, 32-bit/64-bit host streaming.
- **Sample Rates**: $44.1\text{ kHz}, 48\text{ kHz}, 88.2\text{ kHz}, 96\text{ kHz}, 176.4\text{ kHz}, 192\text{ kHz}$.
- **Real-Time Safety**: Zero heap allocations on the audio thread, lock-free parameter reads, SIMD vectorized buffer operations.

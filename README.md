# TemporalFluxModulator
> Sample-accurate, poly-scale stochastic LFO volume and cycle-period modulator for REAPER (EEL2/JSFX).

---

### Metadata Ledger

| Field | Value |
| :--- | :--- |
| **Project Name** | `TemporalFluxModulator` |
| **Version** | `8.4.0-dev.1` |
| **UUID v7** | `01a24d16-c170-7a91-9e23-74b8f591c01e` |
| **Timestamp** | `2026-12-06T17:39:00Z` |
| **Status** | In Development (Alpha / Active Integration Hardening) |
| **Target Host** | Cockos REAPER v6.74+ / v7.x+ (x86_64, ARM64 Apple Silicon, Linux) |
| **Language Target** | Cockos EEL2 (Compiled DSP Execution Block) |

---

### Executive Summary

`TemporalFluxModulator` is a real-time, sample-accurate stereo amplitude modulator and stochastic duration sequencer implemented in REAPER's native EEL2/JSFX environment. It resolves the acoustic rigidity and dynamic disconnect of static-rate LFOs by coupling continuous anti-aliased waveform generation with an arbitrary 30-mode stochastic period engine spanning microsound grains (1 millisecond) to long-form ambient drones (10 minutes). Built specifically for electronic music producers, sound designers, and live generative modular performers, the system replaces unstable DAW automation hacks with an internal, sample-rate-invariant mathematical core. Key differentiators include dynamic slew tracking that prevents filter choking on audio-rate transients, 2-point PolyBLEP anti-aliased transitions, decoupled 30 Hz host automation decimation, and dual-topology (geometric vs. linear) random distribution modeling. Active development focuses on completing automated phase-reset triggers and headless multi-channel expansion.

---

## 1. Problem Space, Overview & System Architecture

### Problem Statement & Gap Analysis

Standard DAW low-frequency oscillators (LFOs) and third-party amplitude modulation plugins operate under rigid temporal constraints:
1. **Temporal Monotony & Automation Strain:** Achieving evolving, non-repeating LFO cycles currently requires drawing complex host automation envelopes or linking multi-tier modulation nodes. This consumes significant host CPU, introduces buffer-boundary quantization jitter, and floods DAW undo histories with thousands of discrete parameter points.
2. **Audio-Rate Filter Choking:** When conventional modulators cycle into sub-50 ms rates (audio-rate amplitude modulation / tremolo), static anti-click slew filters (typically fixed around $\tau \approx 2\text{ ms}$ to $10\text{ ms}$) act as steep low-pass filters against the modulation signal itself, attenuating high-frequency LFO depth by up to $-22\text{ dB}$ and flattening intentional microsound transients into faint DC shifts.
3. **Severe Multi-Decade RNG Skew:** When naive random generators choose values uniformly across wide temporal ranges (e.g., $1\text{ ms}$ to $2000\text{ ms}$), less than $0.5\%$ of the generated cycles fall into the micro-glitch territory ($<10\text{ ms}$), clustering $99.5\%$ of operations into perceptible meso-time and destroying the intended granular aesthetic.
4. **Discontinuity Aliasing:** Hard transitions in naive square and saw-down waveforms create infinite harmonic foldback at high frequencies, injecting digital distortion into 24-bit mix buses.
5. **IPC Automation Flooding:** High-speed display updates that report active cycle durations to host sliders can fire at the audio block rate (up to 1,500 times per second), overloading the operating system's GUI thread and freezing control surfaces.

`TemporalFluxModulator` eliminates these failure modes via a purpose-built real-time DSP pipeline that decouples UI rendering, host IPC, and audio processing.

### System Overview

The processor operates as an inline dual-channel VST/JSFX plugin inserted on any stereo track in REAPER. Incoming audio (`spl0`, `spl1`) is scaled by an internal smoothed gain scalar (`current_gain`), which continuously tracks an LFO modulation target derived from four selectable waveforms:
* Cosine-phased sine (Class $C^\infty$ continuous)
* Dual-spline PolyBLEP anti-aliased square
* Symmetric linear triangle
* Boundary-corrected PolyBLEP anti-aliased saw-down

The cycle duration is dynamically re-evaluated at the exact sample where the phase accumulator wraps ($0.0 \le \phi < 1.0$). At that boundary sample, the engine selects a new cycle period based on the selected duration mode:
* **Fixed Mode (0):** Static duration locked to user specification.
* **Acoustic Presets (1–28):** 28 distinct musical scales (from $1\text{ ms}$ grains to $600\text{ s}$ drones) with statistically calibrated linear or log-uniform (geometric) RNG density.
* **Custom Random Mode (29):** Arbitrary user-defined minimum and maximum boundaries with dual geometric/linear topology switching.
* **Stepped Progression Mode (30):** Deterministic bi-directional ramp sequencer with automatic ceiling clamping and selectable wrap/stick action.

```text
AUDIO IN (spl0, spl1)
      │
      ▼
┌─────────────────────────┐
│ Input Anti-Denormal     │
│ Threshold Scrubbing     │
└───────────┬─────────────┘
            │
            ▼
┌─────────────────────────┐      ┌─────────────────────────┐
│ Dynamic 1-Pole Low-Pass │◄─────┤ Target Gain Calculation │
│ Slew Tracking Filter    │      │ target = 1 - d*(1 - LFO)│
└───────────┬─────────────┘      └────────────▲────────────┘
            │                                 │
            ▼                     ┌───────────┴─────────────┐
┌─────────────────────────┐       │ PolyBLEP Waveform Core  │
│ Audio Multiplier Stage  │       │ (Sine, Sqr, Tri, Saw)   │
│ splX *= current_gain    │       └───────────▲─────────────┘
└───────────┬─────────────┘                   │
            │                     ┌───────────┴─────────────┐
            ▼                     │ Phase Accumulator       │
AUDIO OUT (spl0, spl1)            │ phi = phi + phase_inc   │
                                  └───────────▲─────────────┘
                                              │ (On Phase Wrap: phi >= 1.0)
                                  ┌───────────┴─────────────┐
                                  │ Mode Multiplexer &      │
                                  │ Multi-Topology RNG Core │
                                  └───────────▲─────────────┘
                                              │
                                  ┌───────────┴─────────────┐
                                  │ 30 Hz Decimated Host    │
                                  │ Automation Dispatch Bus │
                                  └─────────────────────────┘
```

### Architecture & Component Topology

The system is organized into eight isolated architectural domains within the single compilation unit:

```text
+-----------------------------------------------------------------------------------------+
|                               TemporalFluxModulator Core                                |
+-----------------------------------------------------------------------------------------+
|  1. Parameter Interface       |  2. PolyBLEP Synthesis Core |  3. Adaptive Slew Engine  |
|     - Slider Mutex Layer      |     - Analytical Waveforms  |     - Dynamic Tau Engine  |
|     - Write-Mask Isolation    |     - Phase Wrap Boundary   |     - Denormal Scrubbing  |
|     - Safe Display Envelopes  |     - Sub-Nyquist Clamping  |     - Gain Interpolator   |
+-------------------------------+-----------------------------+---------------------------+
|  4. Stochastic RNG Engine     |  5. Stepped Sequencer       |  6. State Persistence     |
|     - Geometric Log-Uniform   |     - Bi-directional Ramp   |     - Sample-Rate Latch   |
|     - Uniform Linear Mapping  |     - Ceiling Stick/Loop    |     - Phase Inc Resync    |
|     - Inverted Range Guard    |     - Zero-Lag Param Mutex  |     - Serialization Bus   |
+-------------------------------+-----------------------------+---------------------------+
|  7. Decimated Host IPC Bus    |  8. Vectorized GFX Canvas                               |
|     - 30 Hz Accumulator       |     - Dynamic Layout Re-flow (<440px Sidebar Mode)      |
|     - Bitmask Dispatch (768)  |     - Isolated Static Font Slots (1 to 4)               |
|     - Queue Flooding Shield   |     - Spectral Color Hierarchy (28 Tiers)               |
+-----------------------------------------------------------------------------------------+
```

1. **Parameter Interface & Configuration Layer:** Declares user sliders (depth, waveform, fixed time, duration mode, stepping parameters, custom range) and isolates read-only display sliders (`slider9`, `slider10`) using REAPER's `-` syntax to protect against external control-surface overwrites.
2. **Phase Accumulator & PolyBLEP Synthesis Core:** Drives continuous phase increments:
   $$\Delta\phi = \frac{1}{\text{duration} \times f_s}$$
   Mitigates step discontinuities in Square and Saw Down modes via localized polynomial corrections.
3. **Adaptive Slew Tracking Filter:** Dynamically adjusts the low-pass gain smoothing coefficient based on active cycle period:
   $$\tau = \max\left(\frac{2.0}{f_s}, \; \min\left(0.002, \; \text{duration} \times 0.25\right)\right)$$
   Guarantees that audio-rate modulations ($1000\text{ Hz}$) retain full depth while macro-scale ambient modulations ($600\text{ s}$) maintain smooth anti-click performance.
4. **Multi-Scale Stochastic Engine:** Evaluates duration queries on phase wraps. Presets with span ratios $\ge 20\times$ use geometric distribution; narrower phrases use linear distribution.
5. **Stepped Progression Engine:** Implements ascending and descending sequences with instant bounds verification to ensure immediate responsiveness when changing step parameters.
6. **State Persistence & Serialization Bus:** Persists internal phase, gain, duration, and step counters across project saves, enforcing complete filter and phase re-synchronization on session reload.
7. **Host Automation IPC Decimator:** Enforces a temporal accumulator in `@block` that limits automated parameter updates to $\le 30\text{ Hz}$, preventing automation message flooding.
8. **Vectorized GFX HUD Engine:** Operates in REAPER's GUI thread with dedicated font caches and responsive layout switching for narrow docked environments.

### Data, State & Control Flow

#### Real-Time Audio Loop (`@sample`)
1. Raw waveform value is computed from accumulator $\phi \in [0.0, 1.0)$.
2. PolyBLEP residual splines are applied to discontinuous shapes; output is clamped to $[0.0, 1.0]$.
3. Phase increments: $\phi \leftarrow \phi + \Delta\phi$.
4. If $\phi \ge 1.0$:
   * Phase wraps: $\phi \leftarrow \phi - \lfloor\phi\rfloor$.
   * Mode multiplexer computes new cycle duration (`current_duration`).
   * Slew filter coefficients are updated.
   * New phase increment $\Delta\phi$ is computed.
   * `need_slider_update` dirty flag is asserted.
5. Target gain is calculated:
   $$\text{target\_gain} = 1.0 - \text{depth} \times (1.0 - \text{lfo\_val})$$
6. Single-pole low-pass filter interpolates gain:
   $$\text{current\_gain} \leftarrow \text{current\_gain} + (\text{target\_gain} - \text{current\_gain}) \times (1.0 - c_{\text{smooth}})$$
7. Denormals are scrubbed below $-200\text{ dBFS}$ ($1.0 \times 10^{-10}$).
8. Audio samples are modulated:
   $$\text{spl0} \leftarrow \text{spl0} \times \text{current\_gain}, \quad \text{spl1} \leftarrow \text{spl1} \times \text{current\_gain}$$

#### Block Control Loop (`@block`)
1. Sample rate changes are latched; filter coefficients and $\Delta\phi$ are updated on change.
2. The IPC accumulator updates:
   $$\Sigma_s \leftarrow \min(\Sigma_s + \text{samplesblock}, \; L_{\text{limit}})$$
3. If `need_slider_update` is high and $\Sigma_s \ge L_{\text{limit}}$:
   * Write active duration and step index to `slider9` and `slider10`.
   * Dispatch `slider_automate(768)` targeting only bits 8 and 9 ($2^8 \mid 2^9 = 256 \mid 512 = 768$).
   * Clear dirty flag and reset $\Sigma_s \leftarrow 0$.

### In-Development Constraints & Assumptions

* **Execution Context:** The current build targets the Cockos REAPER EEL2 virtual machine. Standalone VST3/AU wrappers are not yet implemented.
* **Channel Topologies:** Processing is pinned to 2-in / 2-out stereo configurations. Multi-channel surround (e.g., 5.1/7.1.4 Atmos beds) requires multiple instances.
* **Transport Free-Run:** The phase accumulator runs continuously across host transport stops by design to maintain evolving ambient soundscapes. MIDI Note-On phase trigger sync is planned for Phase 2.
* **EEL2 Language Primitives:** Lack of complex struct memory or direct heap pointers requires flat array mappings for expanded data lookups.

---

## 2. Benefits, Drawbacks & Architectural Trade-Offs

### Core Benefits

* **Usability & Aesthetic Coherence:** 28 curated acoustic scales allow immediate access to distinct sound design regimes (granular clicks, micro-stutters, beat slices, musical phrases, ambient washes, and glacial drones) without tedious manual parameter configuration.
* **Wide Dynamic Range ($1\text{ ms}$ to $600\text{ s}$):** Supports audio-rate amplitude synthesis ($1000\text{ Hz}$ fundamental) and continuous 10-minute evolutionary cycles within a single processing engine.
* **Zero-Click Adaptive Dynamics:** Dynamic filter tracking scales the smoothing time constant $\tau$ proportionally to cycle duration, eliminating click artifacts without attenuating audio-rate modulation depth.
* **Host Automation Protection:** 30 Hz decimation prevents DAW message queue saturation, ensuring stable automation envelope recording without UI lag.
* **Zero-Aliasing Oscillator Core:** Continuous 2-point PolyBLEP algorithms suppress high-frequency aliasing foldback during high-speed square and saw-down modulation.
* **Deterministic Session Restore:** The serialization engine synchronizes internal phase increments and filter states on session load, preventing state drift.

### Drawbacks & Limitations

* **No Sidechain Modulation:** The modulation core does not currently accept an external audio or MIDI sidechain input to drive duration selection or LFO rate.
* **CPU Draw on Extreme GFX Resizing:** Rapid manual resizing of REAPER's docked floating window forces dynamic HUD coordinate recalculations on the UI thread, which may cause minor GPU/CPU blips on older integrated graphics hardware.
* **No Manual LFO Phase Offset:** Phase accumulation begins at unity gain ($\phi = 0.0$). Independent stereo phase offsets (panning tremolo / quadrature modulation) are not yet exposed.

### Explicit Trade-Off Matrix

| Design Choice | What Was Gained | What Was Sacrificed | Pain Trigger Conditions |
| :--- | :--- | :--- | :--- |
| **Adaptive Filter Tau** `min(2ms, dur * 0.25)` | Preserves full modulation depth at audio rates ($1000\text{ Hz}$) while preventing clicks on long cycles. | At high LFO rates, extremely steep audio transients in the input program may pass through with minimal smoothing. | High-gain square-wave modulation over pure sine-wave test tones below $60\text{ Hz}$ can produce mild harmonic clicks. |
| **Log-Uniform (Geometric) RNG** | Equal statistical density across temporal decades; micro-glitches occur at intended rates. | True mathematical uniform probability across the raw second timeline is eliminated. | Applications strictly requiring uniform second-based distributions across wide spans must use linear mode. |
| **30 Hz Host Automation Decimation** | Protects DAW UI event queues and automation envelopes from being flooded at block rate. | Display sliders and host automation envelopes update at $33.3\text{ ms}$ intervals rather than every single sample. | High-speed offline automation capture cannot resolve cycle boundaries shorter than $33.3\text{ ms}$. |
| **Flat EEL2 Static Memory Allocation** | Maximum real-time DSP performance with zero garbage collection pauses or heap fragmentation. | Dynamic run-time mode addition requires updating compiled constants and ternary multiplexers. | Adding custom modes requires editing source code rather than loading external JSON/YAML presets. |

---

## 3. UI Blueprints, Screen Layouts & Component Specifications

### Screen Inventory

1. **Standard HUD Workspace:** Main graphical display embedded directly in the REAPER FX window ($480 \times 180$ default resolution).
2. **Compact Docker Workspace:** Collapsed responsive layout activated automatically when the plugin canvas is docked into a narrow sidebar panel ($\text{gfx\_w} < 440\text{ px}$).
3. **Generic Host Slider Pane:** Fallback accessibility view containing native DAW parameter sliders, with read-only channels hidden via the `-` prefix.

### Visual & Spatial Blueprints

#### 1. Standard HUD Workspace ($\ge 440\text{ px}$ Width)

```text
0px      20px                   185px                      max(200px, w-240px)        w-10px
┌──────────────────────────────────────────────────────────────────────────────────────────┐  0px
│ 10px   ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │ LFO MODULATOR v8.4.0                         [ MODE: CUSTOM RANDOM         ] │  │  26px
│        └──────────────────────────────────────────────────────────────────────────────┘  │  36px
│                                                                                          │
│ 48px   Cycle Duration: 0.045 s                                                           │
│ 76px   User Range: 0.001s to 2.000s [Geometric]                                         │
│                                                                                          │
│ 110px  ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│  │  10px Bar
│        └──────────────────────────────────────────────────────────────────────────────┘  │
│ 128px  LFO Cycle Phase Progress                                                          │
└──────────────────────────────────────────────────────────────────────────────────────────┘  180px
```

#### 2. Compact Docker Workspace ($< 440\text{ px}$ Width)

```text
0px      20px                                                                         w-10px
┌──────────────────────────────────────────────────────────────────────────────────────────┐  0px
│ 10px   ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │ LFO MODULATOR v8.4.0                                                         │  │  26px
│        └──────────────────────────────────────────────────────────────────────────────┘  │  36px
│ 40px   [ MODE: GLITCH (0.1-1s)       ]                                                   │  Pill Shift
│                                                                                          │
│ 70px   Cycle Duration: 0.420 s                                                           │  Offset Y
│ 98px   Dynamic period (Re-rolled upon cycle wrap)                                        │  Offset Y
│                                                                                          │
│ 132px  ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │██████████████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│  │  10px Bar
│        └──────────────────────────────────────────────────────────────────────────────┘  │
│ 150px  LFO Cycle Phase Progress                                                          │
└──────────────────────────────────────────────────────────────────────────────────────────┘  180px
```

#### 3. Stepped Progression HUD Workspace (Mode 30)

```text
0px      20px                                              max(200px, w-240px)        w-10px
┌──────────────────────────────────────────────────────────────────────────────────────────┐
│ 10px   ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │ LFO MODULATOR v8.4.0                         [ MODE: STEPPED RAMP          ] │  │
│        └──────────────────────────────────────────────────────────────────────────────┘  │
│                                                                                          │
│ 46px   Step #14 of 28 in series                                                          │
│ 74px   Current Step Value: 32.00 s  (Delta: 2.00s)                                       │
│ 96px   STATUS: Progressing to 60.00 s  [Action: Continuous Loop]                         │
│                                                                                          │
│ 120px  ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │█████████████████████████████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│  │  Progression
│        └──────────────────────────────────────────────────────────────────────────────┘  │
│ 136px  ┌──────────────────────────────────────────────────────────────────────────────┐  │
│        │████████████░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░│  │  Phase (6px)
│        └──────────────────────────────────────────────────────────────────────────────┘  │
│ 148px  Progression (Top Bar)  |  Cycle Phase (Bottom Bar)                                │
└──────────────────────────────────────────────────────────────────────────────────────────┘
```

### Component & Interaction Specs

| Component Identifier | Type | Range / Options | Validation & Guard Rules | Interaction Affordances |
| :--- | :--- | :--- | :--- | :--- |
| `slider1` | Float Slider | $0.0 \to 100.0\%$ | Clamped to $[0, 100]$, step $1.0$ | Drag, mousewheel, double-click direct entry. |
| `slider2` | Enum Dropdown | Sine, Square, Triangle, Saw Down | Clamped integer $[0, 3]$ | Dropdown menu selection. |
| `slider3` | Float Slider | $0.001 \to 600.0\text{ s}$ | Minimum clamped at $0.0001\text{ s}$ | Native host log-slider representation. |
| `slider4` | Enum Dropdown | Modes $0 \to 30$ | Clamped integer $[0, 30]$ | Dropdown menu selection; updates GFX color tier. |
| `slider5` | Float Slider | $0.001 \to 600.0\text{ s}$ | Minimum clamped at $0.0001\text{ s}$ | Stepped progression start value. |
| `slider6` | Float Slider | $0.001 \to 600.0\text{ s}$ | Minimum clamped at $0.0001\text{ s}$ | Stepped progression ceiling value. |
| `slider7` | Float Slider | $0.001 \to 60.0\text{ s}$ | Minimum clamped at $0.0001\text{ s}$ | Stepped progression incremental delta. |
| `slider8` | Toggle Dropdown | Loop (0), Stick (1) | Binary $[0, 1]$ | Dropdown menu selection. |
| `slider9` | Display Monitor | $1 \to 1,000,000$ | Read-only; hidden with `-` prefix | Monitored by host automation; write-locked. |
| `slider10` | Display Monitor | $0.001 \to 600.0\text{ s}$ | Read-only; hidden with `-` prefix | Monitored by host automation; write-locked. |
| `slider11` | Float Slider | $0.001 \to 600.0\text{ s}$ | Range-sorted with `slider12` | Defines lower bound of custom mode. |
| `slider12` | Float Slider | $0.001 \to 600.0\text{ s}$ | Range-sorted with `slider11` | Defines upper bound of custom mode. |
| `slider13` | Toggle Dropdown | Geometric (0), Linear (1) | Binary $[0, 1]$ | Toggles perceptual log vs linear distribution. |

### State Matrix

| State | Canvas Graphics (`@gfx`) | Audio Path (`@sample`) | Host Dispatch (`@block`) | Recovery Trigger |
| :--- | :--- | :--- | :--- | :--- |
| **Empty / Bypassed** | Depth indicates $0\%$; phase accumulator advances. | Unity gain pass-through ($\text{current\_gain} = 1.0$). Input signals are unmodified. | Normal operation; reports active parameters. | Increase `slider1` above $0\%$. |
| **Loading / State Init** | Lazy initialization of static font handles (slots 1–4). Background clears to `#14171C`. | Phase resets to $0.0$, initial duration is rolled, and slew filter initializes at unity. | First-time parameter snapshot sent via bitmask `768`. | Automatic execution upon track insertion. |
| **Normal Operation** | Dynamic vector phase bars refresh at host frame rate ($60\text{ Hz}$). Status pills show spectral colors. | Sample-accurate PolyBLEP synthesis and dynamic low-pass slew tracking run per sample. | Block-rate sample accumulation limits host dispatch to $\le 30\text{ Hz}$. | Continuous real-time execution. |
| **Degraded / Subnormal** | GFX values clamp to $0.001\text{ s}$ for sub-millisecond durations. | Subnormal gain values below $1.0 \times 10^{-10}$ ($0.0000000001$) snap to $0.0\text{ V}$. | Normal operation; no denormal performance penalties. | Automatic recovery once gain increases above threshold. |
| **Extreme Out-of-Bounds** | GUI dimensions clamp to minimum safe bounds ($w \ge 200, h \ge 150$). | `safe_dt` clamps to $0.4999$, preventing division-by-zero or negative slope inversion. | Decimator limits prevent GUI event bus overflow. | Automatic bounds enforcement in DSP loop. |

---

## 4. End-to-End User Journey Flows

### Persona & Entry-Point Mapping

```text
+-------------------------------------------------------------------------------+
| Persona 1: Modular / Hardware Synth Performer                                 |
| Entry Point: Live performance template; MIDI controller mapped to Duration.   |
| Primary Need: Instant glitch-to-drone morphing with zero audio clicks.        |
+-------------------------------------------------------------------------------+
| Persona 2: Electronic Music Mixing Engineer                                   |
| Entry Point: Drum bus or vocal sub-mix insert; precision ducking/pumping.     |
| Primary Need: Rhythmic stuttering that conforms to specific temporal scales.  |
+-------------------------------------------------------------------------------+
| Persona 3: Generative / Ambient Sound Designer                                |
| Entry Point: Track FX chain on an evolving modular synth pad.                 |
| Primary Need: Long-form, unhurried modulations without repetitive LFO shapes. |
+-------------------------------------------------------------------------------+
```

### Step-by-Step Journey Sequences

#### Workflow A: Setting Up a Custom Stochastic Glitch-to-Phrase Modulation

```text
USER ACTION                         SYSTEM & UI STATE CHANGE             DSP & BACKEND PROCESSING
───────────────────────────────────────────────────────────────────────────────────────────────────────
1. Inserts plugin on track.      ──► UI initializes at default        ──► @init compiles; sets tau for
                                     (Fixed 1.0s, Sine, 100% Depth).      1.0s; sets phase = 0.0.
                                                                           
2. Selects Mode 29               ──► Mode pill turns Amber:           ──► @slider detects mode change;
   (Random Custom).                  "MODE: CUSTOM RANDOM".               re-rolls duration using Custom
                                                                          parameters; asserts dirty flag.
                                                                           
3. Adjusts Slider 11 to 0.005s   ──► Body text displays:              ──► Runtime mutex updates custom_min;
   and Slider 12 to 1.500s.          "User Range: 0.005s to 1.500s        evaluates current_duration against
                                     [Geometric]".                        new bounds; clamps if out of range.
                                                                           
4. Starts DAW playback.          ──► Phase bar animates;              ──► Audio blocks process; on wrap,
                                     readout updates duration             log-uniform RNG selects values
                                     at cycle boundaries.                 between 5ms and 1.5s; slew
                                                                          filter tracks frequency changes.
```

#### Workflow B: Establishing a Multi-Bar Stepped Rhythmic Build-Up

```text
USER ACTION                         SYSTEM & UI STATE CHANGE             DSP & BACKEND PROCESSING
───────────────────────────────────────────────────────────────────────────────────────────────────────
1. Selects Mode 30               ──► UI switches to Dual-Bar HUD:     ──► @slider executes Stepped init;
   (Stepped Progression).            Progress Bar + Phase Bar.            clamps step_current_dur = start;
                                     Pill turns Cyan: "STEPPED RAMP".     step_index = 1.
                                                                           
2. Configures Step parameters:   ──► HUD calculates:                  ──► calculate_total_steps() updates;
   Start=0.1s, End=2.0s,             "Step #1 of 20 in series".           total_steps = 20.
   Delta=0.1s, Action=Stick.         Status: "Progressing to 2.00 s".     phase_inc set for 0.1s.
                                                                           
3. Runs playback through         ──► Top bar advances step by step;   ──► Each cycle wrap increments step;
   progression cycle.                values update: 0.1s -> 0.2s...       on reaching 2.0s, action=Stick
                                     Pill flags "CEILING HELD AT 2.0s".   freezes duration at ceiling.
```

### Critical Recovery & Exception Flows

#### 1. Inverted Custom Range Entry
* **Trigger:** User enters $\text{Start} = 10.0\text{ s}$ on `slider11` and $\text{End} = 0.01\text{ s}$ on `slider12`.
* **Guard Response:** The normalization kernel immediately runs:
  $$\text{custom\_min} = \min(10.0, \; 0.01) = 0.01, \quad \text{custom\_max} = \max(10.0, \; 0.01) = 10.0$$
* **Result:** Random calculations proceed normally without negative range crashes or mathematical NaN faults.

#### 2. Project Session Reload During Active Modulation
* **Trigger:** User reloads a complex project while the modulator was mid-cycle on a $450\text{ s}$ ambient drone.
* **Guard Response:** REAPER restores serialized persistent state variables:
  `phase`, `current_gain`, `current_duration`, `last_mode`, `step_current_dur`, `step_index`, `is_ceiling_reached`.
* **Deserialization Hook:** `@serialize` enforces:
  $$\Delta\phi = \frac{1}{\text{current\_duration} \times f_s}$$
  Filter smoothing coefficients are updated immediately.
* **Result:** Audio playback resumes with exact phase-frequency alignment. The cycle does not restart, jump in volume, or generate clicks.

---

## 5. Exhaustive Real-Life Use Cases & Scenarios

### Categorized Scenario Catalog

```text
SCENARIOS
├── Category A: Core Production & Sound Design
│   ├── TC-01: Micro-Granular Vocal Shatter (Mode 1: Grain)
│   ├── TC-02: Drum Loop Polyrhythmic Syncopation (Mode 6: Transient)
│   └── TC-03: Generative Modular Drone Wash (Mode 27: Drone)
├── Category B: Experimental & Extreme Performance
│   ├── TC-04: Audio-Rate AM Ring-Modulation (Mode 10: Chaos at 1ms)
│   └── TC-05: Live Custom Glitch Morphing (Mode 29: Inverted Range)
└── Category C: Operational Edge Cases & Host Torture
    ├── TC-06: High Sample Rate Transition (44.1 kHz to 192 kHz Hot-Swap)
    ├── TC-07: Rapid Step-Ceiling Mutation During Active Playback
    └── TC-08: Narrow Sidebar Docking Layout Stress (<300px Width)
```

### High-Granularity Scenario Entries

#### TC-01: Micro-Granular Vocal Shatter
* **Persona & Context:** Electronic music producer chopping sustained vocal pads into granular textures.
* **Preconditions & Inputs:** Audio track contains a sustained $44.1\text{ kHz}$ vocal stem. Plugin inserted: `slider1 = 100%`, `slider2 = 1` (Square Anti-Aliased), `slider4 = 1` (Random Grain: $0.001\text{ s}$–$0.01\text{ s}$).
* **Execution Flow:** Audio enters. The LFO cycles between $100\text{ Hz}$ and $1000\text{ Hz}$. Slew tracking adjusts to $\tau = 0.25\text{ ms}$, preserving crisp square drops to zero gain. PolyBLEP suppresses square-wave edge aliasing.
* **Expected Output:** Aggressive granular buzzing and stuttered amplitude dust without audio-rate aliasing or anti-click filter choking.
* **Edge Cases:** If duration drops to lowest limit ($0.001\text{ s}$), $\tau$ clamps to $2\text{ samples}$ to ensure the filter remains mathematically stable.

#### TC-04: Audio-Rate AM Ring-Modulation Stress
* **Persona & Context:** Sound designer generating harsh mechanical sound effects via audio-rate amplitude modulation.
* **Preconditions & Inputs:** Sine wave input ($1\text{ kHz}$ at $-6\text{ dBFS}$). `slider1 = 100%`, `slider2 = 3` (Saw Down), `slider4 = 10` (Random Chaos: $0.001\text{ s}$ to $2.0\text{ s}$).
* **Execution Flow:** The generator switches between audio-rate cycles ($1\text{ ms} = 1000\text{ Hz}$) and long cycles ($2\text{ s} = 0.5\text{ Hz}$). On wrap, `phase_inc` shifts by up to $2000\times$.
* **Expected Output:** Sharp, metallic amplitude ring-modulation that shifts into wide tremolo swells without digital boundary clicks.
* **Edge Cases:** Rapid shifts from high $\Delta\phi$ to low $\Delta\phi$ across phase boundaries are smoothed by the adaptive filter without audio clicks.

#### TC-06: High Sample Rate Hot-Swap ($44.1\text{ kHz} \to 192\text{ kHz}$)
* **Persona & Context:** Mastering engineer switching project sample rates during playback with plugin active.
* **Preconditions & Inputs:** Plugin operating in Mode 26 (Generative: $60\text{ s}$–$300\text{ s}$). Audio playing continuously.
* **Execution Flow:** Host sample rate switches to $192\text{ kHz}$. In `@block`, `srate != last_srate` triggers immediately:
  $$\tau \text{ updated for } 192\text{ kHz}, \quad \Delta\phi = \frac{1}{\text{duration} \times 192000}, \quad L_{\text{limit}} = \lceil 192000 \times 0.03333 \rceil = 6400$$
* **Expected Output:** Continuous playback resumes without rate drift, frequency shifting, or amplitude spikes.

#### TC-07: Rapid Step-Ceiling Mutation During Active Playback
* **Persona & Context:** Live performer shortening a stepped progression cycle on the fly.
* **Preconditions & Inputs:** Mode 30 active. Progression is running at `step_current_dur = 45.0s` with `step_end = 60.0s`.
* **Execution Flow:** User drags `slider6` (End) down to $10.0\text{ s}$. `@slider` runs:
  `step_current_dur (45.0) > step_end (10.0)` triggers the immediate bounds clamp. `step_current_dur` clamps to $10.0\text{ s}$. Filter coefficients and $\Delta\phi$ update instantly.
* **Expected Output:** The sequencer updates its ceiling immediately, rather than waiting the remaining 45 seconds to reflect the change.

---

## 6. Roadmap, Milestones & Future Horizons

### Phased Release Plan

```text
RELEASE ROADMAP
├── Phase 1: Foundation Hardening & Core Compliance (Completed - v8.4.0-dev.1)
│   ├── All 28 acoustic duration modes verified
│   ├── Custom user-defined range mode (mode 29) integrated
│   ├── PolyBLEP anti-aliased square and saw-down cores verified
│   └── 30 Hz host automation decimation verified
├── Phase 2: Transport & Synchronization Hardening (Target: Q2 2027 - v8.5.0)
│   ├── Musical beat-sync duration modes (1/64T up to 32 bars)
│   ├── MIDI Note-On phase reset toggle (Gate / Re-trigger mode)
│   └── Quadrature stereo phase offset slider (panning tremolo)
├── Phase 3: Spatial Audio & Engine Portability (Target: Q4 2027 - v9.0.0)
│   ├── Multi-channel discrete routing (up to 7.1.4 Dolby Atmos beds)
│   ├── Native C++ CLAP / VST3 wrapper generation
│   └── Custom interactive breakpoint curve editor in HUD
└── Phase 4: Machine Learning & Adaptive Kinetics (Exploratory Research)
    ├── Spectral audio-follower modulation
    └── Chaos-attractor stochastic generators (Lorenz, Rössler)
```

### Feature & Capability Breakdown

| Milestone ID | Target Version | Capability / Feature | Verification Target | Status |
| :--- | :--- | :--- | :--- | :--- |
| **M1.1** | `v8.4.0` | Custom continuous range selection ($0.001\text{ s}$–$600\text{ s}$) | Range sorting and distribution selection | **COMPLETED** |
| **M1.2** | `v8.4.0` | 30 Hz host automation decimation | Host message bus stress testing at 64-sample buffer | **COMPLETED** |
| **M1.3** | `v8.4.0` | PolyBLEP sub-Nyquist clamp | Harmonic measurement up to Nyquist boundary | **COMPLETED** |
| **M2.1** | `v8.5.0` | Host tempo synchronization engine | Beat-quantized phase tracking matching host project BPM | PLANNED |
| **M2.2** | `v8.5.0` | MIDI Note-On phase synchronization | Zero-latency phase reset upon note trigger | PLANNED |
| **M2.3** | `v8.5.0` | Dual-channel quadrature phase offset | $0^\circ \to 360^\circ$ continuous inter-channel phase shift | PLANNED |
| **M3.1** | `v9.0.0` | 16-channel immersive bus support | Unlinked stochastic multi-channel modulation | SPECIFIED |
| **M3.2** | `v9.0.0` | Native C++ CLAP / VST3 export | Bit-accurate parity with Cockos EEL2 baseline | SPECIFIED |

### Committed vs. Exploratory Backlog

```text
COMMITTED WORK ITEMS (Phases 1 - 3)
├── [COM-01] MIDI Note-On re-trigger engine (Hard phase reset on note receipt).
├── [COM-02] Tempo sync division table (1/128, 1/64, 1/32, 1/16, 1/8, 1/4, 1/2, 1x, 2x, 4x, 8x, 16x, 32x).
├── [COM-03] Dual-channel stereo phase offset slider (L/R phase skew for auto-pan tremolo).
└── [COM-04] Direct vector HUD curve-drawing tool for user-defined LFO waveforms.

EXPLORATORY SPIKES & RESEARCH (Phase 4+)
├── [EXP-01] Non-linear strange attractor generators (Lorenz / Chua circuit emulation).
├── [EXP-02] Dynamic sidechain frequency tracking (Pitch-to-LFO rate follower).
├── [EXP-03] Direct memory-mapped GPU canvas rendering via OpenGL/Metal wrappers.
└── [EXP-04] SIMD-vectorized multi-channel audio processing for high-order ambisonics.
```

---

## 7. Verification & Installation Guide

### Installation Directory
Place the `.jsfx` file into REAPER's effects directory:

```bash
# macOS
~/Library/Application Support/REAPER/Effects/Modulation/TemporalFluxModulator.jsfx

# Windows
%APPDATA%\REAPER\Effects\Modulation\TemporalFluxModulator.jsfx

# Linux
~/.config/REAPER/Effects/Modulation/TemporalFluxModulator.jsfx
```

### Verification Checklist
1. Open REAPER, insert `TemporalFluxModulator` on any stereo audio track.
2. Verify that `slider9` (`Step Index`) and `slider10` (`Active Duration`) are hidden from the primary slider view, confirming display write-protection.
3. Select **Random Grain** (Mode 1); verify buzzing micro-glitch modulations without digital aliasing or click artifacts.
4. Select **Random Custom** (Mode 29); adjust `slider11` to `0.01` and `slider12` to `2.0`. Verify the HUD reflects the range and selected distribution.
5. Resize the REAPER FX window to a narrow sidebar ($<440\text{ px}$ width); confirm that the status pill shifts below the title banner with zero text clipping.

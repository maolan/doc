# Maolan Plugins

The complete Maolan in-house plugin collection. Built in Rust as CLAP plugins with Iced-based GUIs in the TokyoNight theme.

- 27 plugins
- Iced TokyoNight GUI
- BSD-2 license

On macOS, use Cmd instead of Ctrl for command shortcuts. Secondary click is available as a two-finger trackpad click/tap or Control-click. Option+click/drag replaces middle-click/drag; Control+left-drag is also accepted for secondary-drag editing. In EQ, Option-click toggles Listen and Option-drag adjusts a dynamic target.

## Presets

Every plugin except Volume has a preset bar at the top of its window. Type a
name and press **Save** to store the current settings, or pick a saved preset from
the list and press **Load** to recall it. **Delete** removes the selected preset.

Presets are stored as JSON files (`*.mpreset`) in `~/.config/maolan/presets/<plugin>/`.
Instrument presets capture the complete plugin state — for example a Sampler preset
includes its zones and instrument files, and a Modeler preset includes the loaded
NAM model and impulse response paths.

## Instruments

### Drums

![Drums GUI](images/instruments/drums.png)

Plugin ID: `rs.maolan.drums`

Drum sampler CLAP plugin inspired by DrumGizmo. Async kit loading, MIDI triggering, velocity mapping, round-robin, humanization, stereo-output balancing, and built-in limiter.

Drums exposes nine stereo outputs and two mono outputs (20 mono channels) in this order:

1. **Kick** — stereo, channels 1–2
2. **Snare** — stereo, channels 3–4
3. **HiHat** — stereo, channels 5–6
4. **Toms** — stereo, channels 7–8; all toms are combined
5. **Ride** — stereo, channels 9–10
6. **Crash** — stereo, channels 11–12
7. **China/Splash** — stereo, channels 13–14
8. **Ambience** — stereo, channels 15–16; ambience and room microphones
9. **Overhead** — stereo, channels 17–18
10. **Kick Trigger** — mono, channel 19; shared by the Aasimonster Alesis DM5 and Muldjord DDrum kick trigger signals
11. **Snare Trigger** — mono, channel 20; the Aasimonster snare trigger

### Kick

![Kick GUI](images/instruments/kick.png)

Plugin ID: `rs.maolan.kick`

Percussive synthesizer with layered oscillators and noise. MIDI note-triggered with 16 mono outputs, velocity sensitivity, and a multi-layer DSP engine. Suitable for designing kick and percussion sounds from scratch without sample content.

### Random

![Random GUI](images/effects/random.png)

Plugin ID: `rs.maolan.random`

A singing practice MIDI source that emits a random reference pitch, pauses for you to sing it back, and repeats while the session transport plays. It generates MIDI notes within the selected range (C3 to C5 by default), with no consecutive repeated pitches unless the range contains only one note. No MIDI input or audio output is needed.

The **Note length** and **Pause length** dropdowns control their durations independently: 1/16, 1/8, 1/4, 1/2, or whole notes, and 1, 2, or 4 bars. Both default to one bar. Note values follow the session tempo; bars also follow its time signature (one bar is three quarter notes in 3/4 or six eighth notes in 6/8). Stopping sends a MIDI note-off if a generated note is active; starting begins a new note and pause cycle. Generated MIDI notes use channel 1 and velocity 100. Route the MIDI output to an instrument to hear the reference pitch.

**Lowest note** and **Highest note** set the inclusive pitch range, using note names from C-1 to G9 (middle C is C4). The dropdowns keep the lowest note at or below the highest note. Choose the same note in both to practice one pitch repeatedly. Range changes apply to the next note, and all four settings are saved with the session.

### Sampler

![Sampler GUI](images/instruments/sampler.png)

Plugin ID: `rs.maolan.sampler`

Polyphonic sample player supporting **SFZ (v1/v2)** and **SoundFont 2 (SF2.01/SF2.04)** instruments in addition to standalone WAV files.

- **SFZ Format Engine:** Includes preprocessor for `#include` relative path imports, `#define` macros, `#if`/`#else`/`#endif` blocks, and header scope precedence (`control` → `global` → `master` → `group` → `region`). Supports core v1/v2 opcodes for key/velocity mapping, key crossfades, tuning, panning, loops, playback directions, keyswitches, round-robin / random variants, envelope generators, LFOs, and multimode filters.
- **SoundFont 2 (SF2) Engine:** Parses RIFF SoundFont files with 16-bit and 24-bit PCM sample data, `INFO` metadata, multi-preset bank structures, generator hierarchy merging (`GeneratorSet`), and default/custom `imod` modulators mapped to the modulation matrix.
- **Background Loading:** Instrument parsing and resample rendering occur asynchronously on a background worker thread. New patches swap into the audio engine atomically (`AtomicArc`) without interrupting active voices or causing audio dropouts.
- **Interactive GUI:** Supports drag-and-drop file loading, bank/preset dropdown selection, real-time loading progress indicator, instant reload button for SFZ editing, and scrollable diagnostic error logging.
- **Zone Sample Editor:** Editing a zone opens the embedded Maolan waveform editor. Select a range and use the editor's loop toggle to set the zone's loop region (the whole file when nothing is selected). Ctrl+drag a selection edge to draw the symmetric xfade region inside the selection, which sets the loop crossfade.

**Parameter groups**

| Group | Description |
|-------|-------------|
| Master | Gain, pan |
| Pitch | Bend up, bend down |
| Amp EG / Filter EG / EG2–EG5 | Attack, decay, sustain, release |
| Filter / Filter 2 | Type, subtype, cutoff, resonance, EG amount, key tracking, drive, enable |
| LFO1–LFO6 | Rate, amount, shape, enable, deform, phase, trigger, unipolar, sync mode |
| Mod1–Mod6 | Source, target, depth |

### Synth

![Synth GUI](images/instruments/synth.png)

Plugin ID: `rs.maolan.synth`

Polyphonic synthesizer inspired by Surge XT. Features three oscillators with multiple synthesis
modes (including wavetable, FM, and physical-modeling flavors), two multimode filters with
configurable routing, independent oscillator envelopes and a filter envelope, six LFOs,
a 12-slot modulation matrix, an MSEG, a step sequencer, noise and per-oscillator shaping,
and microtonal tuning support. Stereo I/O.

Each oscillator has its own shaded ADSR graph. Select Osc 1, Osc 2, or Osc 3 to
edit that oscillator's attack, decay, sustain, and release. Changing one oscillator's
envelope does not change the others, and longer release tails continue after the
other oscillators have finished. The Noise tab retains the amp envelope; the filter
envelope remains shared. Older sessions and presets initialize all three oscillator
envelopes from their saved amp envelope.

The envelope graphs support the same editing gestures. Drag the attack peak,
decay point, or release endpoint horizontally to change its time; drag the sustain
point vertically to change its level. Times use logarithmic spacing and the sustain
plateau represents the held note, not a fixed duration. Values appear below the graph.
Right-click a handle to reset that stage to its default.
With an LFO assignment armed, click a stage handle or its value to assign that stage.

**Parameter groups**

| Group | Description |
|-------|-------------|
| Osc1–Osc3 | Type, octave, semitone, fine, shape, skew, level, unison, sync, sub, routing, solo/mute; Osc 3 also has formant |
| Filter1–Filter2 | Type, subtype, cutoff, resonance, EG amount, key tracking, drive, feedback, enable |
| Filter | Filter routing and balance |
| Osc1EG–Osc3EG | Independent attack, decay, sustain, and release, with per-stage LFO assignment |
| AmpEG / FilterEG | Attack, decay, sustain, release, mode, shapes, retrigger, tempo sync, uber release |
| LFO1–LFO6 | Rate, shape, amount, deform, trigger, sync mode/division, envelope, phase, unipolar |
| ModRoute1–12 | Source, target, depth, curve |
| Noise | Type, level, unison voices and stereo spread, color, filter, stereo, enabled |
| Flavor | Additional filter-like flavor stage |
| Step Seq | 16 step values, loop start/end, shuffle, trigger targets |
| MSEG | 128 nodes, 127 segment curves, loop, retrigger targets |
| Global | Volume, pan, width, polyphony, portamento, pitch-bend range, play mode, voice priority |
| Tuning | Scale, root, SCL index |
| FM / Twist / String / Alias | Oscillator-specific parameters for FM, twist, string, and alias engines |

## Effects

### Bitcrusher

![Bitcrusher GUI](images/effects/bitcrusher.png)

Plugin ID: `rs.maolan.bitcrusher`

Mono or stereo bit-depth and sample-rate reduction. Independent sample-and-hold channels preserve the stereo image. Drive is applied before quantization and clipped to the full-scale range.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Bit Depth | 1 ... 24 bit | 8 bit | Quantization resolution |
| Downsample | 1 ... 128x | 4x | Number of samples held per quantized value |
| Drive | 0 ... 24 dB | 0 dB | Input gain before crushing |
| Dry/Wet | 0 ... 100% | 100% | Original/processed mix |
| Output Gain | −24 ... 24 dB | 0 dB | Output level |

### Chorus

![Chorus GUI](images/effects/chorus.png)

Plugin ID: `rs.maolan.chorus`

Multi-voice stereo chorus with modulated delay lines. Even voices read from the left channel and odd voices from the right, producing a wide stereo image.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Mod Depth | 0.0 ... 10.0 ms | 5.0 | LFO delay modulation depth |
| Mod Rate | 0.1 ... 5.0 Hz | 0.5 | LFO rate |
| Dry/Wet | 0.0 ... 1.0 | 0.5 | Mix balance |
| Voices | 2 ... 16 | 8 | Number of chorus voices |

### Compressor

![Compressor GUI](images/effects/compressor.png)

Plugin ID: `rs.maolan.compressor`

Multiband compressor with up to 32 bands and LR4 crossovers. Peak/RMS sidechain, FabFilter Pro-MB-style Compress/Expand modes with signed Range, lookahead, sidechain boost, and classic/modern topology. Double-click the spectrum display to add bands. Drag crossover lines to move splits. Drag the white gain contour to adjust Gain/Makeup for the band under the cursor; middle-drag it to adjust Range; right-drag it to adjust Threshold. Drag the yellow contour to adjust Range directly, or the blue contour to adjust Threshold directly. Negative Range draws below gain and positive Range draws above it.

Enable **External** in the Sidechain section to add auxiliary detector inputs (`sc` in mono or `sc_l`/`sc_r` in stereo). The auxiliary signal drives compression while the main input remains the audible signal. If the auxiliary buffers are unavailable, the compressor falls back to its main input.

### DeEsser

![DeEsser GUI](images/effects/deesser.png)

Plugin ID: `rs.maolan.deesser`

Sibilance reduction processor. Detects ess sounds via slew-rate patterns across a configurable window. IIR smoothing, dynamic ratio reduction, and monitor mode. Stereo I/O.

### Delay

![Delay GUI](images/effects/delay.png)

Plugin ID: `rs.maolan.delay`

Delay with millisecond or tempo-synced note divisions. Circular buffers with linear interpolation and smooth delay-time chasing. Reads host BPM from CLAP transport. The Mode switch selects Normal (independent left/right feedback) or Ping Pong (feedback alternates between channels); Normal is the default.

### Formant

![Formant GUI](images/effects/formant.png)

Plugin ID: `rs.maolan.formant`

Vowel formant filter using three constant-Q bandpass biquads per channel. The Vowel control crossfades between the A, E, I, O, and U vowel tables for continuous timbre shaping.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Vowel (A-E-I-O-U) | 0.0 ... 4.0 | 0.0 | Vowel selector with interpolation |
| Sharpness (Q) | 2.0 ... 40.0 | 2.0 | Bandpass filter Q |
| Output Gain | −60.0 ... 20.0 dB | 0.0 | Output gain |

### Flanger

![Flanger GUI](images/effects/flanger.png)

Plugin ID: `rs.maolan.flanger`

Stereo flanger with LFO-modulated delay lines and a separate feedback path, ported from LSP Plugins' Flanger Stereo algorithm. Offers 13 LFO shapes (plus off) with independent right-channel LFO, tempo-synced rate, wrap crossfading, mid/side processing, and feedback with drive and delay. The Stereo switch selects stereo (2 audio ports, default) or mono (1 audio port) I/O and asks the host to rescan audio ports when changed; the stereo-only parameters (LFO 2, Phase difference L/R, Mid/Side) apply when Stereo is on.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Stereo | Off / On | On | Switch between stereo (2 audio ports) and mono (1 audio port) I/O |
| Rate | 0.01 ... 20.0 Hz | 0.25 | LFO rate |
| Tempo | 20 ... 360 BPM | 120 | Tempo for tempo time mode |
| Tempo Sync | Off / On | Off | Read BPM from host transport |
| Time Mode | Rate / Tempo | Rate | How the LFO rate is determined |
| Time Fraction | 1/64 ... 8 | 1 | Note fraction for tempo mode |
| Crossfade | 0 ... 50 % | 0 | Wrap crossfade length (fraction of half cycle) |
| Crossfade Type | Const power / Linear | Const power | Audible crossfade law (feedback always linear) |
| LFO Type | 13 shapes + Off | Triangular | Left channel LFO shape |
| LFO Period | Full / First / Last | Full | Portion of the LFO cycle used |
| LFO2 Type | Same + 13 shapes + Off | Same | Right channel LFO shape |
| LFO2 Period | Full / First / Last | Full | Right channel LFO period |
| Initial Phase | 0 ... 360° | 0 | LFO phase after reset |
| Phase Diff L/R | 0 ... 360° | 0 | Phase shift between channels |
| Reset Phase | trigger | — | Restart the LFO at the initial phase |
| Mid/Side | Off / On | Off | Process mid and side independently |
| Min Depth | 0.01 ... 10.0 ms | 0.25 | Minimum delay |
| Depth | 0.1 ... 20.0 ms | 2.0 | LFO delay sweep depth |
| Signal Phase | Off / On | Off | Invert the wet signal polarity |
| Feedback On | Off / On | Off | Enable the feedback path |
| Feedback Gain | 0.0 ... 0.89125 | 0.5 | Feedback amount (−6 dB default) |
| Feedback Drive | 0.0 ... 1.0 | 0.0 | Input drive into the feedback path |
| Feedback Delay | 0.0 ... 5.0 ms | 0.0 | Extra feedback path delay |
| Feedback Phase | Off / On | Off | Invert feedback gain and drive |
| Input Gain | −24.0 ... 24.0 dB | 0.0 | Input gain |
| Dry/Wet | 0.0 ... 1.0 | 0.5 | Dry/wet mix balance |
| Output Gain | −24.0 ... 24.0 dB | 0.0 | Output gain |

### Gate

![Limiter GUI](images/effects/gate.png)

Plugin ID: `rs.maolan.gate`

Stereo-linked downward expander and noise gate. The expansion ratio and range allow anything from gentle downward expansion to full gating. Separate open and close thresholds are controlled by Threshold and Hysteresis; Attack, Hold, and Release shape the gain envelope. The detector has high-pass and low-pass filters, and its level, gain reduction, and open/holding/closed state are shown in the GUI.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Threshold | −80.0 ... 0.0 dB | −50.0 dB | Level at which the gate opens |
| Ratio | 1:1 ... 100:1 | 4:1 | Downward expansion ratio |
| Range | 0.0 ... 100.0 dB | 80.0 dB | Maximum gain reduction |
| Attack | 0.01 ... 100 ms | 1 ms | Gate opening time |
| Hold | 0 ... 500 ms | 50 ms | Minimum time held open after the detector falls below the close threshold |
| Release | 1 ... 2000 ms | 150 ms | Gain-reduction recovery time |
| Hysteresis | 0 ... 24 dB | 3 dB | Difference between open and close thresholds |
| Sidechain HPF | 20 ... 2000 Hz | 20 Hz | Detector high-pass filter |
| Sidechain LPF | 1 ... 20 kHz | 20 kHz | Detector low-pass filter |
| External Sidechain | Off / On | Off | Use auxiliary key inputs instead of the main input |
| Monitor | Off / On | Off | Audition the filtered detector signal |

External Sidechain adds two auxiliary mono inputs (`sc_l` and `sc_r`) and asks the host to rescan audio ports. If valid external buffers are unavailable, the gate safely uses its main input as the detector. Monitor replaces the main output with the filtered detector signal. The plugin introduces no lookahead or latency.

### Invert

Plugin ID: `rs.maolan.invert`

Mono or stereo polarity inversion. In stereo mode, Left and Right can be inverted independently or together. In mono mode, the single channel uses the Left setting.

### Lag

Plugin ID: `rs.maolan.lag`

Mono or stereo latency adjustment from 0 to 65,536 samples per channel, with Samples and Milliseconds display units. Milliseconds are converted using the current sample rate. Stereo channels have independent delays by default. Enable **Link** to apply the Left setting to both channels; moving either linked control updates both settings. The plugin reports the longer active channel delay to the host for latency compensation.

### Limiter

![Limiter GUI](images/effects/limiter.png)

Plugin ID: `rs.maolan.limiter`

Adaptive clipper/limiter with Vintage and Modern variants. Multiple limiting modes from subtle attenuation to aggressive clipping. Stereo I/O.

### Modeler

![Modeler GUI](images/effects/modeler.png)

Plugin ID: `rs.maolan.modeler`

Neural Amp Modeler (NAM) plugin. Loads neural network amp models and impulse responses. Includes a noise gate, tone stack (Bass/Mid/Treble), input/output calibration, and DC blocking. Mono I/O. Its Tone3000 browser can search the public catalog or, after logging in with a Tone3000 account, list your own published NAMs and IRs under "My Tones".

### Parametric EQ

![Parametric EQ GUI](images/effects/eq.png)

Plugin ID: `rs.maolan.equalizer`

32-band parametric equalizer using peaking biquad filters. Each band has independent Frequency, Gain, Q, Type, Slope, and Dynamics controls. Middle-drag a selected bell band dot to create or adjust its dynamic range target. Input and output gain with global bypass. Mono or stereo I/O depending on host channel count.

**Using the EQ graph**

- Double-click an empty spot in the graph to create a bell band there. The horizontal position sets its frequency and the vertical position sets its gain. The new band is selected; drag its node to adjust frequency and gain. Hold Shift while dragging the node vertically to adjust Q.
- To add dynamics to a selected bell band, middle-drag its node vertically. The node's starting level sets the threshold; the drag position sets the dynamic target. The band then responds when its detected level crosses the threshold. Middle-drag again to adjust the target. Dynamic targets are available for bell bands.
- To remove the selected band, click **Delete**.

### Phaser

![Phaser GUI](images/effects/phaser.png)

Plugin ID: `rs.maolan.phaser`

Modulated all-pass cascade phaser. The LFO sweeps the center frequency of up to 12 first-order all-pass stages. Feedback can be taken from the previous output or from a configurable delay line.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| LFO Rate | 0.01 ... 2.0 Hz | 0.1 | LFO rate |
| LFO Depth | 0.0 ... 1.0 | 0.5 | LFO modulation depth |
| Manual (Center) | 0.0 ... 1.0 | 0.5 | Manual center position |
| Feedback | −0.98 ... 0.98 | 0.0 | Feedback amount |
| Feedback Delay On | 0 / 1 | 0 | Use delay-line feedback instead of previous output |
| Delay Time | 0.0 ... 20.0 ms | 1.0 | Feedback delay time |
| Stages (All-pass) | 1 ... 12 | 12 | Number of all-pass stages |

### Reverb

![Reverb GUI](images/effects/reverb.png)

Plugin ID: `rs.maolan.reverb`

Algorithmic reverb with mono or stereo I/O, 22 acoustic modes, and the full-bandwidth NOW color.

| Group | Controls |
| --- | --- |
| Reverb | Mix (0–100%), Predelay (0–500 ms), Decay (0.2–70 s) |
| Shape | Size and Attack (0–100%) |
| Damping | BassMult (0.25–4×), BassFreq (100–10,000 Hz), HighShelf (−24–0 dB), HighFreq (100–20,000 Hz) |
| Diffusion | Early and Late (0–100%) |
| Modulation | Rate (0.1–10 Hz), Depth (0–100%) |
| EQ | LowCut (10–1,500 Hz), HighCut (100–20,000 Hz) |

Decay controls the midrange decay time; BassMult scales the bass decay below
BassFreq. HighShelf and HighFreq damp the feedback's high frequencies. Early
controls diffusion and early-reflection level; Late controls late-reverb level
and feedback rotation. Attack spreads the onset in time. EQ affects only the wet
output. Mix at zero preserves dry audio.

Modes: Concert Hall, Plate, Room, Chamber, Random Space, Chorus Space, Ambience,
Bright Hall, Sanctuary, Dirty Hall, Dirty Plate, Smooth Plate, Smooth Room,
Smooth Random, Nonlin, Chaotic Chamber, Chaotic Hall, Chaotic Neutral, Cathedral,
Palace, Chamber1979, and Hall1984. The DSP implements the recovered mode-specific delay networks, diffusion, modulation,
damping, and output taps in Rust. NOW is the only color; older saved color values
are normalized to NOW.

**Lock mix** preserves the current mix when loading a preset. Session recall
always restores the saved mix and lock setting.

Older sessions and presets select Concert Hall when they contain no valid mode.
Original-plugin render equivalence has not been established. VintageVerb presets
are not loaded.

### Saturator

![Saturator GUI](images/effects/saturator.png)

Plugin ID: `rs.maolan.saturator`

Waveshape saturation with sine-based distortion and intensity-dependent blend. Stereo I/O.

### Stereo

![Stereo GUI](images/effects/stereo.png)

Plugin ID: `rs.maolan.stereo`

Multiband stereo width processor with four sections: Gain, Delay, Character, and Output. Uses
LR4 crossovers and mid/side processing per band. Monitor mode for checking stereo, mono, and
side signals. Stereo I/O. Best suited for single instruments.

The vectorscope updates continuously. **Polar Sample** plots individual samples on a
semicircle; **Polar Level** draws rays showing the RMS amplitude of samples in each
angular bin. Both use a bottom-center origin: mono points upward, left-only and
right-only signals follow the respective 45-degree guides, and opposite-polarity
channels fall outside those guides. Angle represents stereo direction independently
of signal level. **Lissajous** shows the mid/side waveform around the display center.

- **Gain** — per-band width gains (Low/Mid/High), crossover frequencies (X1, X2), and the global
  side Boost.
- **Delay** — per-band Haas-style delays (Low/Mid/High Delay) with a shared Strength control.
- **Character** — sin/cos mid/side density with offset delay, inherited from the former Stereo
  plugin design. Density shapes the side, Focus the mid, and Amount sets the effect mix.
- **Output** — output Volume, Monitor Mode (Stereo/Mono/Side), and per-band solos.

Each of the Gain, Delay, and Character sections can be switched on or off from the GUI with the
section switches (Gain, Delay, Character Off/On toggles at the head of each section). The
switches are GUI-only controls; they are not automatable parameters. When both Gain and Delay
are switched off, the crossover band split is bypassed entirely and the signal goes straight to
the Character section (or to the output when Character is off as well).

### Transient

Plugin ID: `rs.maolan.transient`

Dynamic multiband transient processor with one to 32 bands. Double-click the spectrum display to add a band, and drag the vertical crossover markers to adjust the bandwidths. Click either the Range or Sensitivity contour to select a band, or drag the contour vertically to adjust its value; the selected band's On/Off, Range (−90 to +20 dB, default −6 dB), and Sensitivity (−90 to +20 dB) controls appear below the display. Turning a band off bypasses only its transient processing without muting its audio.

The Master section provides global Range and Sensitivity offsets, Duration and Release, and output Volume (−18 to +18 dB). Detection is linked between left and right channels, while the LR4 crossovers preserve mono/stereo audio summing when processing is neutral.

### Tuner

![Tuner GUI](images/effects/tuner.png)

Plugin ID: `rs.maolan.tuner`

Monophonic pitch tuner using the YIN algorithm. Adjustable reference pitch and clarity threshold for reliable pitch detection.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Reference Hz | 420.0 ... 460.0 | 440.0 | Tuning reference frequency |
| Clarity Threshold | 0.0 ... 1.0 | 0.7 | Minimum clarity for pitch detection |

### Volume

![Volume GUI](images/effects/volume.png)

Plugin ID: `rs.maolan.volume`

Stereo volume control with input and output meters for monitoring signal levels.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Volume | −60.0 ... 12.0 dB | 0.0 dB | Output level |
| Pan | −1.0 ... 1.0 | 0.0 | Stereo pan |
| Channels | Mono, Stereo | Stereo | Channel configuration |

### Vocoder

![Vocoder GUI](images/effects/vocoder.png)

Plugin ID: `rs.maolan.vocoder`

24-band filter-bank vocoder. Each band has its own envelope follower that shapes the band-limited signal before summing. Spectral Shift transposes the entire filter bank.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Spectral Shift | 0.5 ... 4.0 | 0.5 | Filter-bank frequency shift multiplier |
| Dry/Wet | 0.0 ... 1.0 | 1.0 | Mix balance |

### Wah

![Wah GUI](images/effects/wah.png)

Plugin ID: `rs.maolan.wah`

Resonant wah-wah filter with pedal, LFO, and envelope follower modes. The filter sweeps a resonant lowpass/bandpass-style response between Min and Max Cutoff, driven manually by the Position control, automatically by an LFO, or by the input signal envelope.

**Parameters**

| Parameter | Range | Default | Description |
|-----------|-------|---------|-------------|
| Mode | 0.0 ... 2.0 | 0.0 | Sweep mode (Pedal / LFO / Envelope) |
| Min Cutoff | 50.0 ... 2000.0 | 300.0 | Minimum filter cutoff |
| Max Cutoff | 500.0 ... 10000.0 | 3000.0 | Maximum filter cutoff |
| Resonance | 0.1 ... 10.0 | 4.0 | Filter resonance |
| Position | 0.0 ... 1.0 | 0.5 | Manual pedal position |
| LFO Rate | 0.1 ... 20.0 | 2.0 | LFO rate |
| LFO Depth | 0.0 ... 1.0 | 0.5 | LFO modulation depth |
| LFO Shape | 0.0 ... 3.0 | 0.0 | LFO waveform |
| Env Attack | 1.0 ... 500.0 | 20.0 | Envelope follower attack time |

## Plugin Format

All Maolan plugins are distributed as CLAP (CLever Audio Plugin) binaries with embedded Iced GUIs. They support Linux, FreeBSD, macOS, and Windows.

The plugin collection is developed in the [plugins](https://github.com/maolan/plugins) repository. UI windowing is handled by [baseview](https://github.com/maolan/baseview), a low-level window system interface for audio plugin UIs. Extra widgets are implemented as part of
[maolan-widgets](https://github.com/maolan/widgets) repository.

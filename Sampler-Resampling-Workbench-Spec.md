# Functional Requirements Specification: Sampler & Resampling Workbench

**Document Version:** 1.0

**Module Name:** `CreationStation.Sampler`

**Parent System:** Creation Suite Audio DAW / Tracker Framework

---

## 1. System Overview & Scope

The **Sampler & Resampling Workbench** provides technical artists and sound designers with a high-speed, non-destructive to destructive audio resampling pipeline. It links raw sample editing, offline DSP processing, transient slicing, and multi-sample keymapping directly back to the project's tracker channels and instrument indices without requiring file system dialogs.

---

## 2. Core Functional Requirements

### FR-01: Source Media Ingestion & Library Management

* **FR-01.1:** The module shall accept audio files in `.wav`, `.flac`, `.ogg`, and `.aiff` formats at bit depths up to 32-bit float and sample rates up to 192 kHz.
* **FR-01.2:** The `Sample Library` panel shall display all active project samples with instant audition playback upon item selection.
* **FR-01.3:** Drag-and-drop ingestion shall be supported from external OS file explorers or internal Creation Suite asset drawers directly onto the waveform display or keymapper.

### FR-02: Waveform Visualizer & Loop Alignment

* **FR-02.1:** The waveform view shall render high-density amplitude data alongside spectral heatmaps.
* **FR-02.2:** The editor shall provide non-destructive selection bounds (`Start`, `Loop In`, `Loop Out`, `End`).
* **FR-02.3:** A toggleable **Snap to Zero-Crossing** engine shall force loop point handles to the nearest zero-amplitude sample to prevent phase clicks.
* **FR-02.4:** Loop Modes supported:
  * `Forward`: Linear loop from `Loop In` to `Loop Out`.
  * `Ping-Pong`: Alternating forward/reverse playback between loop bounds.
  * `Sustain Loop`: Loop holds during key-press state and releases through the remaining waveform tail upon key release.
* **FR-02.5:** An **Equal-Power Crossfader** slider (0 ms to 2000 ms) shall apply a linear/logarithmic blend at loop boundaries to smooth out sustain transitions.

### FR-03: The Hot-Bake (Resampling) Engine

* **FR-03.1:** The `[BAKE TO NEW SLOT]` command shall capture the currently selected waveform region, pass it through the active DSP chain, and write the rendered output directly into a new memory-backed instrument slot.
* **FR-03.2:** **Batch Render Variations:** The system shall expose a matrix generator to execute automated parameter sweeps (e.g., step-shifting pitch across -12, -7, 0, +5, +7 semitones) and render the output directly across consecutive keyzone slots.
* **FR-03.3:** **Destination Targeting:** The user shall be able to target specific instrument slots (`Slot 1` through `Slot 256`) or overwrite active samples on the fly.

### FR-04: Non-Destructive DSP Chain (Hot-Resample Stack)

* **FR-04.1:** The module shall maintain an inline, reorderable FX chain dedicated to the sampler view:
  * **Bitcrusher / Downsampler:** Variable bit depth (1 to 16 bits) and sample rate reduction (1 kHz to 44.1 kHz).
  * **Filter Bank:** Multi-mode (High-pass, Low-pass, Band-pass) with resonance control to damp harsh frequencies created during pitch shifting.
  * **Transient Shaper:** Attack boost/cut and Sustain tail expansion.
  * **Saturator:** Soft-clip, tape drive, and tube saturation algorithms.
* **FR-04.2:** All DSP processing shall run in real time for preview before hitting the `[BAKE]` execution trigger.

### FR-05: Transient Slicing & Tracker Mapping

* **FR-05.1:** **Auto-Transient Slicer:** An adjustable threshold slider shall detect energy peaks and automatically insert slice markers at transient attacks.
* **FR-05.2:** **Equal Slicer:** A grid-based utility to divide waveforms into equal time slices (4, 8, 16, or 32 divisions) locked to the active project BPM.
* **FR-05.3:** **Map Slices to Tracker Index:** Executing this command shall map each slice marker sequentially across adjacent tracker instrument indices or MIDI key notes.

### FR-06: Multi-Sample Grid & Keymapper

* **FR-06.1:** The keymapper shall provide a visual keyboard display (C-1 to G-8) with color-coded keyzones representing loaded sample ranges.
* **FR-06.2:** Each keyzone shall expose parameter controls for:
  * **Root Key:** The base pitch of the original sample.
  * **Pitch Span:** The upper and lower keyboard bounds where the sample transposes.
  * **Velocity Layers:** Stacking multiple samples across low, mid, and high velocity thresholds (0-42, 43-85, 86-127).

---

## 3. UI/UX & Workflow Mechanics

| Action Trigger | Input Source | System Outcome |
| --- | --- | --- |
| **Hot-Bake Execution** | Click `[BAKE TO NEW SLOT]` | Renders current FX chain + selection into VRAM, updates tracker index, updates UI keymap. |
| **Loop Point Adjust** | Drag handle on Waveform | Updates `Loop In`/`Loop Out` bounds; snaps to 0 dB crossing if snap-toggle is active. |
| **Slice Mapping** | Click `MAP SLICES TO TRACKER` | Converts slice regions to discrete instrument IDs and updates tracker instrument table. |
| **Window Pop-Out** | Click `Pop Out` button | Detaches Sampler tab into a floating OS window maintaining live bi-directional sync with main DAW transport. |

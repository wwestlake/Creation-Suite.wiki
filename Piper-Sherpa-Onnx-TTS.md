# Piper / Sherpa-onnx Offline Neural TTS

A shared-resource proposal: offline, zero-dependency neural text-to-speech
as a suite-level capability, not a per-app integration.

## What it is

Piper and Sherpa-onnx are closely linked:

- **Piper** is an open-source neural TTS architecture (VITS-based) that
  exports trained voices to ONNX models.
- **Sherpa-onnx** is a lightweight, cross-platform C++ runtime that
  executes those ONNX speech models offline, with zero external
  dependencies — it wraps `onnxruntime` and `espeak-ng` directly into a
  single C++ static library / CMake target.

Because Sherpa-onnx directly runs converted Piper models, the two form one
ecosystem: pick a voice, drop two files in, synthesize offline.

## Available voices

- **100+ official voices** across **30+ languages** (English, Spanish,
  French, German, Japanese, Chinese, etc.).
- **English alone**: dozens of options — US/UK/regional accents (Lessac,
  Ryan, Amy, LJSpeech, GLaDOS, and more).
- **Multi-speaker models**: a single model file can contain hundreds of
  distinct speakers (e.g. LibriTTS-R ships 900+ speaker IDs in one file).

### Quality tiers (per voice)

| Tier | Sample rate | File size | Fit |
|---|---|---|---|
| `x_low` / `low` | 16 kHz | ~15–25 MB | Runs effortlessly on low-end CPU / Raspberry Pi |
| `medium` | 22.05 kHz | ~35–60 MB | Sweet spot — high clarity, minimal CPU footprint |
| `high` | 22.05 kHz | ~100 MB+ | Full neural precision, highest fidelity |

## How voices get added — entirely file-based

No recompiling, no rebuilding the app. Every voice is exactly two files:

1. `model_name.onnx` — the neural graph (weight tensors).
2. `model_name.onnx.json` — config (sample rate, phoneme map, speaker IDs).

**Steps**: download the pair from Piper/Sherpa-onnx's Hugging Face or
GitHub releases → drop both into the app's voice asset directory (e.g.
`assets/tts/voices/en_US-ryan-medium/`) → point the C++ runtime's init
struct at the path:

```cpp
sherpa_onnx::OfflineTtsVitsModelConfig vits;
vits.model = "assets/tts/voices/en_US-ryan-medium.onnx";
vits.lexicon = "assets/tts/voices/tokens.txt";
// ready to synthesize
```

## Custom / cloned voices

For a custom character voice, a brand voice, or a cloned voice:

1. **Record a dataset**: 1–3 hours of clean, studio-quality audio with
   exact text transcripts (WAV, 22.05 kHz or 44.1 kHz).
2. **Train with `piper-train`** (PyTorch-based). Supports fine-tuning from
   a base English model — a crisp custom voice is achievable with as
   little as 30–60 minutes of audio via transfer learning.
3. **Export to ONNX**:
   ```bash
   python3 -m piper_train.export_onnx \
       --checkpoint /path/to/model.pt \
       --output-file my_custom_voice.onnx
   ```
4. **Deploy**: drop the resulting `.onnx` + generated `.json` straight
   into the voice directory — same file-based mechanism as any stock
   voice.

## Architectural fit for the suite's C++/DSP pipelines

- **Zero external dependencies** at the app level — one static lib / CMake
  target pulls in `onnxruntime` + `espeak-ng` already bundled.
- **Direct PCM output**: synthesis returns a plain struct — a
  `std::vector<float>` of PCM samples plus the target sample rate (e.g.
  22,050 Hz). No app-specific decoding step.
- **Streaming / non-blocking**: synthesis runs cleanly on a background
  worker thread; sample-rate-convert to whatever the host engine runs at
  (44.1/48 kHz), then stream the float buffers straight into an audio
  track, sampler node, or Foley generator.

## Why this belongs at the suite level, not one app

This is exactly the kind of capability the suite's "would this be useful
elsewhere, and what's the right shared shape for it?" principle is for.
A shared TTS engine is a real sound *source*, in the same sense Creation
Station's Signal Lab node-graph sound generators are (see
[Signal-Lab-Node-Graph-Spec.md](https://github.com/wwestlake/CreationStation/blob/master/docs/Signal-Lab-Node-Graph-Spec.md)
in the Creation Station repo) — and the same "any suite member that
consumes sound can use it" principle applies:

- **Creation Station** — Foley/Signal Lab source, scratch dialogue/guide
  vocals on the Tracker timeline.
- **Creation Movie** — narration, dialogue placeholders, accessibility
  voiceover tracks.
- **Creation Live** — live-generated announcer/TTS overlay audio.
- **Creation Engine** — in-world NPC dialogue, debug/dev voice callouts.

A single shared C++ wrapper (voice asset convention + synthesize API +
PCM/streaming contract) means every app gets this for free instead of
reinventing it per app.

## Status

Proposal stage — see the tracking epic and its sub-issues on the
**Creation Suite Road Map** project board for the concrete build plan.

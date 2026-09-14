# Creation Suite

<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/9fd04cb6-0bfa-401b-9c63-59f435510936" />


Creation Suite is a connected creative platform made up of creative
applications, development tools, and companion clients designed to work as one
system rather than as isolated tools.

The suite vision is:

- one shared identity across the apps
- one shared asset and project strategy
- one shared scripting language
- one shared AI and BYOK helper system
- one shared interop model so work can move cleanly between domains

## The Applications

### Creation Station

Creation Station is the audio and music production environment.

It covers composition, recording, editing, sound design, plugin hosting, asset creation, and audio-focused FRust workflows.

### Creation Engine

Creation Engine is the interactive world and runtime authoring environment.

It is currently the reference implementation for FRust, LLVM-backed runtime work, and node-to-code generation.

### Creation Movie

Creation Movie is the video recording, editing, preview, and render environment.

It is intended to share transport ideas, asset flow, helper systems, and scripting foundations with the rest of the suite while building its own video-domain pipeline.

### Creation Live

Creation Live is the live production and streaming environment.

It is planned as the suite's performance, broadcasting, and live-control surface with shared assets, shared automation concepts, and suite-level helper access.

### Creation Developer

Creation Developer is the Suite environment for creating FRust-based plugins.
It works in the current shared project and stores plugin pods in that project's
VFS workspace. Its PowerShell terminal, FRust REPL, and Frate VFS terminal are
separate on purpose: host-machine commands, language evaluation, and Suite
plugin work do not get mixed together.

## Core Suite Ideas

The suite is being built around several central ideas:

- shared VFS-backed storage and asset identity
- non-destructive handling of original artist source material
- FRust as the shared procedural language across apps
- domain-specific capabilities layered on top of shared foundations
- shared transport and shell UI patterns where appropriate
- shared AI/BYOK provider management at the suite level
- controlled interoperability instead of fragile one-off import/export paths

## Documentation Focus

This wiki is here to explain:

- suite architecture
- cross-app contracts
- shared systems and ownership boundaries
- design rules for new features
- how the four applications fit together

## Architecture Notes

- [[Shared-First-Feature-Design]]
- [[Suite-Asset-Manager]]
- [[Piper-Sherpa-Onnx-TTS]]
- [[Sampler-Resampling-Workbench-Spec]]
- [[Suite-Hotkey-Registry]]
- [[Creation-Developer]]
- [[Djehuti-Spatial-Directory-Spec]]
- [[Character-Manufacturing-System]]

## Working Principle

Creation Suite should be designed like a system of systems.

Whenever a new feature is proposed, the standing question is:

**Would this be useful elsewhere in the suite, and if so, what is the right shared shape for it?**

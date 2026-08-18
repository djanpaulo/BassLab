# AudioPrisma Pro

## What This Is

AudioPrisma Pro is a high-performance C# / WPF (.NET 8) desktop application that uses AI models (Meta's Demucs htDemucs) to deconstruct, separate, and mix audio stems in real-time. It integrates a Python engine for AI inference via IPC JSON over stdout/stdin, and provides a neon-themed multi-track mixer with waveform visualization, zoom/seek, stereo pan controls, and export capabilities.

## Core Value

Audio stem separation must be fast, accurate, and reliable — users depend on it to isolate vocals, drums, bass, and other instruments from mixed audio for music production, remixing, and analysis.

## Business Context

- **Customer**: Music producers, audio engineers, and content creators
- **Revenue model**: Desktop software (freemium model with premium model packs)
- **Success metric**: Separation accuracy, processing speed, and user retention
- **Strategy notes**: See README.md for full feature documentation

## Requirements

### Validated

- ✓ Audio separation with htDemucs (4 stems: Vocals, Drums, Bass, Other) — v1.0
- ✓ 6-stem separation support (htdemucs_6s) — v1.0
- ✓ Drum separation via 2-pass pipeline (Kick, Snare, Cymbals, Toms) — v1.0
- ✓ Multi-track mixer with mute, solo, volume, pan controls — v1.0
- ✓ Waveform visualization with zoom and click-to-seek — v1.0
- ✓ URL audio capture via yt-dlp — v1.0
- ✓ Project save/load (.ddaproj) — v1.0
- ✓ Master mix export — v1.0
- ✓ 186 unit tests passing — v1.0

### Active

- [ ] **TEST-01**: Achieve 80%+ line coverage across all assemblies
- [ ] **TEST-02**: Add Python engine tests for engine.py (currently 0% coverage)
- [ ] **TEST-03**: Add UI component tests for WPF-dependent services
- [ ] **TEST-04**: Improve YtDlpAudioCaptureService test coverage (currently 9.1%)
- [ ] **TEST-05**: Improve AudioMixExportUseCase test coverage (currently 25.0%)
- [ ] **FEAT-01**: Add real-time playback synchronization during separation
- [ ] **FEAT-02**: Add batch processing mode for multiple files
- [ ] **FEAT-03**: Add preset management for mixer settings

### Out of Scope

- **Mobile app** — Desktop-first; mobile is a future consideration
- **Real-time collaboration** — Single-user desktop application
- **Cloud processing** — All processing is local; no server-side rendering
- **VST/AU plugin support** — Out of scope for v1.x; may be considered for v2.0

## Context

The project is a brownfield application with an existing codebase at `DivisorDeAudios.CS/`. The test suite uses xUnit with 186 tests covering AudioEngine, ViewModels, Playback, Zoom/Seek, and Keyboard interactions. The Python engine (`python_engine/engine.py`) handles AI inference via IPC and is not currently covered by automated tests. The project uses NAudio for audio processing, SoundFile/NumPy for Python audio I/O, and PyTorch for AI model inference.

## Constraints

- **Tech stack**: C# .NET 8, WPF (MVVM), Python 3.10+, PyTorch, NAudio
- **Performance**: Separation must complete within reasonable time; VRAM must be cleaned after inference
- **Compatibility**: Windows 10+ (WPF dependency)
- **Dependencies**: FFmpeg must be in PATH; yt-dlp for URL capture; PyTorch for AI inference
- **Testing**: xUnit for C#; pytest for Python (to be added)

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Use htDemucs as primary model | Best balance of speed and accuracy for 4-stem separation | ✓ Good |
| Python engine via IPC JSON | Isolates Python runtime, allows model reuse across calls | ✓ Good |
| WPF/MVVM architecture | Native Windows UI with clean separation of concerns | ✓ Good |
| xUnit for testing | Standard .NET testing framework with good IDE integration | ✓ Good |
| Separate Python engine process | Avoids .NET-Python interop complexity | ✓ Good |

---
*Last updated: 2026-08-18 after GSD initialization*

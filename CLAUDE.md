# CLAUDE.md — AudioPrisma Pro

## Project Overview

AudioPrisma Pro is a C# / WPF (.NET 8) desktop application for AI-powered audio stem separation. It uses Meta's Demucs (htDemucs) models via a Python engine (IPC JSON over stdout/stdin) to separate audio into stems (Vocals, Drums, Bass, Other, Guitar, Piano).

## Project Structure

```
DivisorDeAudios.CS/
├── python_engine/          # Python AI engine (IPC server + Demucs + DrumSep)
│   ├── engine.py           # Main IPC server
│   └── requirements.txt
├── tools/
│   └── audio_capture/      # yt-dlp audio capture module
├── src/
│   ├── DivisorDeAudios.Core/         # AudioEngine (DSP/Pan/Mixer), PythonEngineProcess, Models
│   ├── DivisorDeAudios.UI/           # WPF MVVM (MainViewModel, Mixer, Waveform, Modal)
│   ├── DivisorDeAudios.Application/  # Use cases (Separation, Export, Track Load)
│   ├── DivisorDeAudios.Infrastructure/ # AudioEngine, PythonProcessHost, Logging, Persistence
│   └── DivisorDeAudios.Domain/       # Models and Project State
├── tests/
│   └── DivisorDeAudios.Tests/        # 186 unit tests (xUnit)
└── README.md
```

## GSD Planning

This project uses the GSD (Get-Shit-Done) framework for spec-driven development. Planning artifacts live in `.planning/`:

- `.planning/PROJECT.md` — Project context and requirements
- `.planning/ROADMAP.md` — Phase structure and success criteria
- `.planning/REQUIREMENTS.md` — Checkable requirements
- `.planning/STATE.md` — Project memory and current position
- `.planning/config.json` — GSD workflow configuration
- `.planning/phases/` — Phase-level planning artifacts

## Development Commands

```bash
# Run the application
dotnet run --project src/DivisorDeAudios.UI

# Run tests
dotnet test

# Run tests with coverage
dotnet test DivisorDeAudios.sln --collect:"XPlat Code Coverage" --results-directory TestResults

# Generate coverage report
reportgenerator -reports:"TestResults/**/coverage.cobertura.xml" -targetdir:"TestResults/CoverageReport" -reporttypes:"Html;TextSummary"
```

## Testing Standards

- **Framework**: xUnit (C#), pytest (Python — to be added)
- **Current baseline**: 186 tests, all passing
- **Line coverage**: 66.2% (target: 80%+)
- **Branch coverage**: 46.7%
- **Method coverage**: 78.4%

### Known Coverage Gaps

| Component | Current Coverage | Target |
|-----------|-----------------|--------|
| engine.py (Python) | 0% | 70%+ |
| WpfFileDialogService / App / MainWindow | 0% | Basic coverage |
| YtDlpAudioCaptureService | 9.1% | 70%+ |
| AudioMixExportUseCase | 25.0% | 80%+ |
| SeparationViewModel | 39.5% | 70%+ |
| ProjectViewModel | 46.1% | 70%+ |

## Coding Conventions

- **C#**: MVVM pattern, .NET 8, WPF
- **Python**: Python 3.10+, PyTorch, IPC JSON protocol
- **Architecture**: Clean Architecture (Domain → Application → Infrastructure → UI)
- **Testing**: Unit tests for all business logic, integration tests for IPC

## Key Decisions

1. **htDemucs** as primary separation model (4 stems)
2. **Python engine via IPC** for AI inference isolation
3. **WPF/MVVM** for native Windows UI
4. **xUnit** for C# testing
5. **pytest** for Python testing (to be added in Phase 2)

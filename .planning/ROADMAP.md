# Roadmap: AudioPrisma Pro

## Overview

AudioPrisma Pro is a mature v1.0 application with 186 passing tests and 66.2% line coverage. This roadmap focuses on closing the known test coverage gaps, adding Python engine tests, and incrementally improving the application with new features. The journey moves from test coverage improvement → Python engine testing → UI component testing → new feature development.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: Test Coverage Improvement** - Close known coverage gaps in C# assemblies
- [ ] **Phase 2: Python Engine Testing** - Add test suite for engine.py IPC server
- [ ] **Phase 3: UI Component Testing** - Add tests for WPF-dependent services
- [ ] **Phase 4: Feature Development** - Batch processing and preset management
- [ ] **Phase 5: Performance & Polish** - Playback sync, performance metrics, UX refinements

## Phase Details

### Phase 1: Test Coverage Improvement
**Goal**: Achieve 80%+ line coverage across all C# assemblies by addressing known coverage gaps
**Depends on**: Nothing (first phase)
**Requirements**: TEST-01, TEST-03, TEST-04, TEST-05
**Success Criteria** (what must be TRUE):
  1. AudioMixExportUseCase coverage increases from 25% to 80%+
  2. YtDlpAudioCaptureService coverage increases from 9.1% to 70%+
  3. WpfFileDialogService, App, MainWindow have basic test coverage
  4. All 186 existing tests still pass
  5. Overall line coverage reaches 80%+
**Plans**: 3 plans

Plans:
- [ ] 01-01: Add tests for AudioMixExportUseCase exception paths
- [ ] 01-02: Add tests for YtDlpAudioCaptureService with mocked yt-dlp
- [ ] 01-03: Add tests for WPF-dependent services (FileDialog, App lifecycle)

### Phase 2: Python Engine Testing
**Goal**: Add comprehensive test suite for the Python engine (engine.py) which currently has 0% coverage
**Depends on**: Phase 1
**Requirements**: TEST-02
**Success Criteria** (what must be TRUE):
  1. engine.py has pytest test suite with 70%+ coverage
  2. IPC JSON protocol tests cover all message types (separation, capture, status)
  3. Model loading and caching logic is tested
  4. Error handling paths are tested
  5. VRAM cleanup logic is verified
**Plans**: 2 plans

Plans:
- [ ] 02-01: Set up pytest infrastructure and test engine.py IPC protocol
- [ ] 02-02: Add tests for model loading, caching, and VRAM cleanup

### Phase 3: UI Component Testing
**Goal**: Add test coverage for WPF-dependent UI components and ViewModels
**Depends on**: Phase 2
**Requirements**: TEST-03
**Success Criteria** (what must be TRUE):
  1. SeparationViewModel coverage increases from 39.5% to 70%+
  2. ProjectViewModel coverage increases from 46.1% to 70%+
  3. UI converters and services have test coverage
  4. All existing tests continue to pass
**Plans**: 2 plans

Plans:
- [ ] 03-01: Add tests for SeparationViewModel and ProjectViewModel
- [ ] 03-02: Add tests for UI converters and WPF services

### Phase 4: Feature Development
**Goal**: Implement batch processing mode and preset management for mixer settings
**Depends on**: Phase 3
**Requirements**: FEAT-01, FEAT-02, FEAT-03
**Success Criteria** (what must be TRUE):
  1. User can queue multiple audio files for batch separation
  2. User can save and load mixer presets (volume, pan, mute, solo)
  3. Batch processing shows progress for each file
  4. Presets can be applied to any loaded track
  5. All new features have unit tests
**Plans**: 3 plans

Plans:
- [ ] 04-01: Implement batch processing queue and UI
- [ ] 04-02: Implement mixer preset save/load
- [ ] 04-03: Add tests for batch processing and presets

### Phase 5: Performance & Polish
**Goal**: Improve real-time playback synchronization and overall performance
**Depends on**: Phase 4
**Requirements**: FEAT-01
**Success Criteria** (what must be TRUE):
  1. Playhead stays synchronized during separation processing
  2. Waveform rendering performance improved for large files
  3. Memory usage during separation is optimized
  4. Performance metrics are displayed in real-time
**Plans**: 2 plans

Plans:
- [ ] 05-01: Implement real-time playback synchronization
- [ ] 05-02: Optimize waveform rendering and memory usage

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 2 → 3 → 4 → 5

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. Test Coverage Improvement | 0/3 | Not started | - |
| 2. Python Engine Testing | 0/2 | Not started | - |
| 3. UI Component Testing | 0/2 | Not started | - |
| 4. Feature Development | 0/3 | Not started | - |
| 5. Performance & Polish | 0/2 | Not started | - |

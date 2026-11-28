# Changelog

All notable changes to this package will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

Fixes from the November 2026 code review:

- `Stop` cancels a sound whose clip is still loading; music requests that finish loading late are ignored.
- Looping sounds attached to a destroyed object stop. Scene ambience uses its group's mixer and follows volume changes (`RegisterAmbient`).

## [Unreleased]

### Added

- Initial Unity package structure (`Runtime`, `Editor`, `Tests` assemblies).
- `SoundEvent`, `SoundBank`, `EngineAudio` (voice pool, variations, volume groups saved to `EngineStorage`, optional mixer groups, music crossfades), `FootstepPlayer`, `AudioSurface`, `AudioSceneResolver`.
- Depends on `3d-unity-character` (footsteps).

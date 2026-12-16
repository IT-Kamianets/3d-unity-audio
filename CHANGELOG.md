# Changelog

All notable changes to this package are documented in this file. Since 0.2.0 the entries are written by
[Changesets](https://github.com/changesets/changesets) when the release pull request is merged; do not edit
the new sections by hand. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) and
the package adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 0.2.0

Fixes from the November 2026 code review:

- `Stop` cancels a sound whose clip is still loading; music requests that finish loading late are ignored.
- Looping sounds attached to a destroyed object stop. Scene ambience uses its group's mixer and follows volume changes (`RegisterAmbient`).
- `FootstepPlayer` moved to the optional `ITKamianets.Engine.Audio.Footsteps` assembly, compiled only with `3d-unity-character`; the audio package no longer depends on the character.
- Engine dependencies are declared in `package.json`, so a registry resolves the whole tree.

## 0.1.0

### Added

- Initial Unity package structure (`Runtime`, `Editor`, `Tests` assemblies).
- `SoundEvent`, `SoundBank`, `EngineAudio` (voice pool, variations, volume groups saved to `EngineStorage`, optional mixer groups, music crossfades), `FootstepPlayer`, `AudioSurface`, `AudioSceneResolver`.
- Depends on `3d-unity-character` (footsteps).

# AI.md: 3d-unity-audio (for coding agents)

`com.itkamianets.3d-unity-audio` is the sound package of the IT-Kamianets 3D Engine: sound events by name with
variations, positional 3D sound from a voice pool, volume groups saved per player, music with crossfades, and
footsteps by surface. It knows nothing about game rules or networking: it plays what it is told. Namespace
`ITKamianets.Engine.Audio`; assemblies `ITKamianets.Engine.Audio` (Runtime, references Core, Scene, Assets) and
`ITKamianets.Engine.Audio.Footsteps` (optional, see traps). Depends on `3d-unity-core`, `3d-unity-scene`,
`3d-unity-assets` (declared in `package.json`). Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/EngineAudio.cs` | `sealed class EngineAudio`, use `EngineAudio.Default`: `Assets` (where clip ids load from, default `EngineAssets.Default`), `Played` event, `AddBank(SoundBank)`, `Define(SoundEvent)`, `HasEvent`, `Preload(name)`, `Play(name, position, volumeScale)`, `PlayAttached(name, transform, volumeScale)`, `Play2D(name, volumeScale)` (all return a `SoundHandle`), `Stop(handle)`, `IsPlaying(handle)`, `PlayMusic(name, fadeSeconds)`, `StopMusic(fadeSeconds)`, `GetVolume/SetVolume(SoundGroup, ...)`, `MasterVolume`/`SetMasterVolume`, `SetMixerGroup(group, AudioMixerGroup)`, `RegisterAmbient(source, baseVolume, group)`. |
| `Runtime/SoundEvent.cs` | `enum SoundGroup`; `[Serializable] class SoundEvent`: `Name`, `Clips` (`AudioClip`), `ClipIds` (audio asset ids), `Group`, `Volume` and `Pitch` ranges, `Spatial`, `MinDistance`, `MaxDistance`, `Loop`, `MaxVoices`, `MinInterval`, `Priority`, `ClipCount`. |
| `Runtime/SoundBank.cs` | `SoundBank : ScriptableObject` (Assets > Create > IT-Kamianets > Sound Bank): `Events`. A game usually has one bank per area (player, spells, UI). |
| `Runtime/AudioSurface.cs` | `AudioSurface : MonoBehaviour`: `Surface` string ("stone", "wood", ...) on a ground collider. |
| `Runtime/AudioSceneResolver.cs` | `AudioSceneResolver : ISceneAssetResolver`: audio assets in a scene become looping 3D sources (metadata `minDistance`, `maxDistance`, `volume`); other assets go on to `EngineAssets`. |
| `Runtime/Footsteps/FootstepPlayer.cs` | `FootstepPlayer : MonoBehaviour` (requires `CharacterMotor`): `footstep.<surface>` every stride, `land.<surface>` after a fall, falls back to `footstep` / `land`. |
| `Runtime/*.asmdef`, `Editor/*.asmdef`, `Tests/*` | The assemblies. `Editor` and `Tests` hold only asmdefs so far. |

## Usage rules

- Play by event name, never by clip: `EngineAudio.Default.Play("spell.fireball.cast", position)`. Changing how an
  event sounds is a data change in a `SoundBank`, not a code change. A name with no event is treated as an audio
  asset id and played with default settings.
- Positions and attachment are the caller's decision: a game decides that a remote player's footstep is heard and
  where. Do not put game rules or networking into this package.
- Volume goes through `SoundGroup` (master, effects, music, voice, interface) with `SetVolume`; it is saved through
  `EngineStorage` under `audio.volume.<group>` and playing sounds follow at once. Do not set `AudioSource.volume`
  of pooled sources yourself.
- Looping sources a game makes itself (scene ambience) go through `RegisterAmbient`, so they follow the group.
- Music is `PlayMusic` / `StopMusic`; one-off stingers are `Play2D`.
- Keep the dependencies as they are: Core, Scene, Assets. Never reference the character package from the main
  assembly.

## Traps

- `FootstepPlayer` lives in the optional assembly `ITKamianets.Engine.Audio.Footsteps`, compiled only when
  `3d-unity-character` is installed (define `ITKP_HAS_CHARACTER` from a version define). Code that uses it needs a
  reference to that assembly; code in the main assembly must not.
- `EngineAudio.Default` is reset at `SubsystemRegistration` (Play mode start): banks and events added to it in a
  static initializer are lost. Call `AddBank` / `Define` after that (`Awake`, or `RuntimeInitializeOnLoadMethod`
  with `BeforeSceneLoad` or later).
- The voice pool has 32 voices. When all are busy the oldest or lowest-priority voice is replaced, and each event
  has `MaxVoices` and `MinInterval`: a sound that does not play may be limited, not broken.
- `Stop` cancels a sound whose clip is still loading, and a music request that finishes loading after a newer
  request or a stop is ignored.
- Clips named by `ClipIds` load through `3d-unity-assets`; use `Preload(name)` to avoid a delay on the first play.
- Surface for footsteps comes from an `AudioSurface` on the ground collider or a `surface:stone` scene tag.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode and PlayMode)
in Unity 6000.6 before opening a pull request and say so in it.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.

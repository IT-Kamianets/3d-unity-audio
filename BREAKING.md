# Breaking changes

What games must change when they move to a new version of this package. Newest first. While the package is
`0.x`, a breaking change is a `minor` bump; list it here in the same pull request.

## 0.3.0

Needs Unity 6000.7 or newer. Upgrade the project first, or stay on the previous tag. No API was removed.

## 0.2.0

- `FootstepPlayer` moved to the optional assembly `ITKamianets.Engine.Audio.Footsteps`, compiled only when
  `3d-unity-character` is installed. An assembly that uses `FootstepPlayer` adds a reference to
  `ITKamianets.Engine.Audio.Footsteps`. The audio package no longer depends on the character.
- Engine dependencies are now declared in `package.json`: add the packages it lists to the game's
  `Packages/manifest.json` with their tags.

## 0.1.0

First release; nothing to migrate.

# Unlock All Backgrounds

Unlocks every main-menu background in SPT 5.0. Install it and they are all
selectable; no profile edit, no new game, no config. Server only.

## What it unlocks

The `EnvironmentUI` customisation category - the backdrop behind your character
on the main menu. The mod reads the category from the live database rather than
hardcoding IDs, so it grants whatever is present, including backgrounds added by
other mods.

SPT 5.0 (EFT 1.3.5) ships thirteen, all with their scenes in the game itself:

| Background | Granted to a fresh profile? |
|---|---|
| Random | yes |
| Factory | yes |
| Woods | yes |
| The Lab | yes |
| Halloween 2026 | yes |
| The Unheard | **no** |
| CyberTark | **no** |
| Hotline Tarkov | **no** |
| Server Room | **no** |
| Peaceful Sky (ending) | **no**, `HiddenByDefault` |
| Dusk of Humanity (ending) | **no**, `HiddenByDefault` |
| Bleak Horizon (ending) | **no**, `HiddenByDefault` |
| Storm Front (ending) | **no**, `HiddenByDefault` |

The grant list is `templates/customisationStorage.json`, not
`AvailableAsDefault` in `customization.json`.

On SPT 4.1 Hotline Tarkov and the four endings came from WTT-ContentBackport,
and Server Room needed a client plugin, a prepatcher and repacked scene bundles.
On 5.0 all of them are native, so 2.0.0 is server-only: the Server Room client
half and its server item are gone.

Nothing outside `EnvironmentUI` is touched - hideout walls, floors, ceilings,
shooting-range targets, mannequin poses, gestures and dog tags stay locked.

## How it works

`CustomizationController.GetCustomisationStorage` returns:

    clone(templateTable.CustomisationStorage) + profile.CustomisationUnlocks

The first list is a shared template served to every profile on every request.
The mod appends the missing backgrounds to it at `OnLoadOrder.PostLoad`.

That means:

- **No save file is ever written.** Existing profiles are covered too.
- **Uninstalling re-locks them.** Nothing is left behind in your profile.

## Building

Requires the **.NET 10 SDK**.

    dotnet build -c Release -p:SPTPath="C:\SPT5"

Build and copy straight into the install:

    dotnet build -c Release -p:SPTPath="C:\SPT5" -p:DeployToSPT=true

Produce a drop-in zip in `dist\`:

    dotnet build -c Release -p:SPTPath="C:\SPT5" -t:PackageRelease

## Installing

Extract the zip over the SPT folder. It contains only:

    SPT_Runtime\user\mods\UnlockAllBackgrounds\

## Credits

- **amos**: [Server Room Background](https://github.com/14amos/ServerRoomBackground),
  which brought the Server Room to 4.1 (bundled in 1.0.1-1.0.2).

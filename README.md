# GhostPatcher - Patch for GhostNet and Breach Minigames

**Two breach systems. Two keybinds. One chair.**

GhostPatcher separates GhostNET and JackedIn breach activation in Cyberpunk 2077, so you can use both from the same netrunner chair.

**Author and maintainer:** Miss Metaverse
**Version:** 1.0.0
**Download:** [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/40003)

## Keybinds

| Key | Action |
| --- | --- |
| **E** | Launches your configured JackedIn breach minigame |
| **G** | Activates GhostNET payload uploads (street and corporate breaches) |

Both keys work only while seated in a compatible netrunner chair, with no other hacking session active.

## Requirements

- GhostNET
- Jacked In
- Netrunning Overhaul - Slightly Worse Netrunning
- All dependencies required by the above mods

## Features

- Restores JackedIn's original breach activation on E.
- Moves GhostNET activation to its own key, G.
- G is bound automatically through Input Loader.
- No Custom CET Hotkeys, CET configuration or console commands.
- No dependencies beyond those GhostNET and JackedIn already require.
- Preserves GhostNET's street and corporate breaches, including its original street-first priority.
- No intentional changes to GhostNET gameplay, rewards or progression.

## Why

GhostNET routes JackedIn's chair input through its own breach functions. Its corporate breach function returns `true` even when no target is queued, so JackedIn's original `StartHack()` never runs and any JackedIn-based breach minigame becomes unreachable. GhostPatcher restores the original E path and gives GhostNET a dedicated input action.

GhostPatcher is a general compatibility patch for JackedIn-based breach minigames. It is not specific to any one minigame.

## Tested With

- Cyberpunk 2077 v2.5
- GhostNET v7
- JackedIn v1.7.2a
- Netrunning Overhaul - Slightly Worse Netrunning
- Hacking Replacement (Hack The Corps)
- Vortex

Other JackedIn-based breach minigames are expected to work but have not been individually tested.

## Documentation

- [Installation](INSTALLATION.md)
- [Known issues](KNOWN_ISSUES.md)
- [Changelog](CHANGELOG.md)
- [Development notes](DEVELOPMENT.md)

## Credits

- **Miss Metaverse:** GhostPatcher creator, developer and maintainer
- **Zane:** GhostPatcher logo
- **rpierrecollado:** GhostNET creator, who granted permission to release GhostPatcher
- **JJuiccy:** Jacked In creator
- **Netrunning Overhaul - Slightly Worse Netrunning, Hacking Replacement (Hack The Corps) and other netrunning mods:** their respective developers
- **Input Loader:** Jack Humbert

All original mods, code and assets remain the property of their respective owners. GhostPatcher is distributed through Nexus Mods only; this repository contains documentation and does not redistribute third-party source files or archives.

This is an unofficial compatibility patch and is not affiliated with CD PROJEKT RED.

## Reporting Issues

Open an issue on [GitHub](https://github.com/missmetaverse/GhostPatcher/issues) with your game version, GhostNET and JackedIn versions, installed breach minigame and netrunning mods, mod manager, and steps to reproduce.

# Changelog

All notable changes to GhostPatcher are documented here.

## [1.0.0] - 2026-11-29

First public release, available on [Nexus Mods](https://www.nexusmods.com/cyberpunk2077/mods/40003).

### Added
- Native G keybind for GhostNET, registered automatically through Input Loader.
- Chair, workspot and hacking-session checks for G, matching E.

### Fixed
- GhostNET intercepting JackedIn's breach activation on E.
- JackedIn-based breach minigames being unreachable from netrunner chairs while GhostNET is installed.

### Changed
- Custom CET Hotkeys and manual CET configuration are no longer required.
- Project renamed to GhostPatcher.

### Preserved
- GhostNET street and corporate breaches, including the original street-first priority.
- GhostNET gameplay, rewards and progression.

### Tested With
Cyberpunk 2077 v2.5, GhostNET v7, JackedIn v1.7.2a, Netrunning Overhaul - Slightly Worse Netrunning, Hack The Corps and Vortex.

## [0.1.0] - 2026-11-28

Proof of concept and documentation milestone. Not a standalone installable mod.

- Restored JackedIn's original breach activation in local testing.
- Activated GhostNET corporate breaches independently through a Custom CET Hotkeys command.
- Documented the activation conflict and a proposed native implementation.

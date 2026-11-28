# GhostNET-JackedIn-Compatibility-Patch
Independent GhostNET keybinding and JackedIn-based breach minigame compatibility fix for Cyberpunk 2077. Tested with HackTheCorps.

**Compatibility research, development, troubleshooting, and testing by Miss Metaverse.**

> **Project Status:** Working proof of concept. Documentation available. Installable compatibility patch pending original author permission.

## Overview
This project addresses an input and execution conflict between GhostNET and JackedIn-based breach minigames in Cyberpunk 2077.

GhostNET currently overrides JackedIn's existing breach activation function, preventing players from accessing their configured breach minigame through netrunner chairs.

Unlike netrunning extensions that allow players to configure their activation contexts or supported devices, GhostNET intercepts the shared JackedIn activation path.

This compatibility workaround separates the two execution paths, preserving the player's existing breach minigame while providing independent access to GhostNET.

The objective is to improve mod interoperability and preserve player choice across the Cyberpunk 2077 netrunning ecosystem.

## Working Configuration

| Keybind | Function | Status |
| --- | --- | --- |
| E | Configured JackedIn breach minigame | Verified with HackTheCorps |
| G | GhostNET corporate breach | Working |
| N/A | GhostNET website | Working |
| N/A | Redscript compilation | Working |

GhostNET and the configured JackedIn breach minigame can be accessed independently from the same netrunner chair.

The G key is configurable through Cyber Engine Tweaks.

## Tested Configuration

Successfully tested on November 28, 2026.
- GhostNET v7b
- Jacked In v1.7.2a
- HackTheCorps
- Hacking Replacement
- Cyber Engine Tweaks (CET)
- Custom CET Hotkeys
- Vortex Mod Manager
- Respective mod dependencies

This configuration was verified in a local installation. Compatibility with all mod combinations and future updates is not guaranteed.

## Compatibility Scope

### Verified Compatibility
- GhostNET
- JackedIn
- HackTheCorps

### Intended Compatibility
- Alternative JackedIn-based breach minigames
- Configurable hacking replacement mods
- Additional netrunning extensions that rely on JackedIn's original execution path

HackTheCorps was used to validate the initial proof of concept.

The compatibility modification is designed to preserve JackedIn's original breach activation function rather than specifically target HackTheCorps.

Additional breach minigames and netrunning extensions require individual compatibility testing.

## Technical Findings
GhostNET modifies the following shared JackedIn script:

`r6/scripts/JackedIn/JackedInSystem.reds`

GhostNET routes JackedIn's existing chair input through its own street and corporate breach functions before falling back to the original hacking function.

The corporate breach method can return `true` even when no corporate target is queued. This prevents the original JackedIn hacking function from executing, effectively blocking other extensions that rely on the same activation path.

The successful workaround restores the original JackedIn execution path through `StartHack()` and creates a separate CET hotkey that directly calls GhostNET's corporate breach function.

An earlier experimental custom redscript wrapper compiled successfully and was accessible through CET but did not reliably initiate GhostNET.

Calling GhostNET's existing corporate breach function directly through CET proved successful.

## Installation
See [INSTALLATION.md](INSTALLATION.md) for configuration instructions, deployment precautions, troubleshooting, and uninstallation procedures.

### Important Prerequisite
A compatible redscript modification restoring JackedIn's original breach activation function is required.

The CET hotkey alone will not restore the original breach minigame functionality on E.

The modified redscript is not currently distributed through this repository pending original author permission.

## Verified CET Command
The following command successfully activates GhostNET's corporate breach function through Custom CET Hotkeys:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

The command should be registered independently of JackedIn's original activation key.

During testing, G was used for GhostNET while E remained assigned to JackedIn.

Only activate this command while seated in a compatible netrunner chair and when no other hacking session is active.

The direct CET command does not independently enforce all original chair, workspot, and session-state checks.

## Deployment Precautions
- Maintain GhostNET's intended Vortex conflict rule, loading after JackedIn.
- Back up original scripts outside the Cyberpunk 2077 installation directory.
- Do not leave duplicate `.reds` files inside the game's scripts directory.
- Duplicate files such as `JackedInSystem (1).reds` can cause redscript compilation failures.
- Verify the deployed script before launching the game.
- Future GhostNET updates or Vortex redeployment may overwrite local modifications.

## Known Limitations
- Independent GhostNET corporate breach activation has been verified.
- Independent street breach functionality requires further testing.
- HackTheCorps was used to verify the restored JackedIn execution path.
- Compatibility with additional breach minigames has not yet been individually verified.
- A temporary blurred-screen and input-state issue was observed when exiting HackTheCorps during testing. Complete resolution has not yet been verified.
- The direct CET command should eventually be replaced with a dedicated GhostNET entry point that enforces chair and session-state checks.
- Automatic hotkey registration is planned but not currently implemented.

## Proposed Native Implementation
The preferred long-term solution is for GhostNET to expose its own configurable input action rather than intercepting JackedIn's existing breach activation function.

A native implementation should:
- Preserve JackedIn's original breach activation function.
- Register an independent, configurable GhostNET keybind through CET or Input Loader.
- Maintain existing chair and workspot detection.
- Allow appropriate activation-context configuration.
- Prevent overlapping hacking sessions.
- Support both corporate and street breaches.
- Properly restore gameplay, camera effects, and input state when exiting hacking interfaces.
- Minimize unnecessary overrides of shared dependency scripts.

This would improve compatibility with alternative breach minigames, hacking replacement mods, and other extensions within the Cyberpunk 2077 netrunning ecosystem.

## Project Roadmap
- [x] Identify the conflicting input and execution paths.
- [x] Restore JackedIn's original breach activation function.
- [x] Verify compatibility with HackTheCorps.
- [x] Identify a functional GhostNET CET command.
- [x] Register an independent GhostNET keybinding.
- [x] Verify independent activation from the same netrunner chair.
- [x] Document compatibility findings.
- [ ] Obtain original author permission to distribute modified redscript.
- [ ] Verify compatibility with additional JackedIn-based breach minigames.
- [ ] Verify independent street breach functionality.
- [ ] Investigate remaining UI cleanup issues.
- [ ] Implement automatic hotkey registration.
- [ ] Implement appropriate activation-context validation.
- [ ] Package an installable compatibility patch.
- [ ] Test additional netrunning mod combinations.

## Credits

**Compatibility Research, Development, and Testing:** Miss Metaverse

**GhostNET:** rpierrecollado

**JackedIn, HackTheCorps, Hacking Replacement, and all other dependencies:** Their respective original developers.

This project is intended to improve interoperability between existing Cyberpunk 2077 mods, not replace or redistribute those mods.

## Permissions and Disclaimer
This is an unofficial, independently documented compatibility project. It is not affiliated with CD Projekt Red or the original mod developers.

Development and troubleshooting were AI-assisted, with local implementation and in-game testing performed by Miss Metaverse.

Distribution of modified original source files or an automated patch is deferred pending clarification and permission from the original mod creator.

No original mod files or assets are currently distributed through this repository.

All original code, assets, and intellectual property remain the property of their respective owners.

## Contributions
Compatibility reports, technical suggestions, additional testing, and development collaboration are welcome.

Players using alternative JackedIn-based breach minigames are encouraged to report their compatibility findings.

The original mod developers are welcome to review these findings and incorporate the proposed compatibility approach into their respective projects.

# GhostNET-JackedIn-Compatibility-Patch
Independent GhostNET keybinding and HackTheCorps compatibility fix for Cyberpunk 2077.

**Compatibility research, troubleshooting, and testing by Miss Metaverse.**

> **Project Status:** Working proof of concept. Documentation available. Installable compatibility patch pending original author permission.

## Overview
This project addresses the input conflict between GhostNET and other breach minigames like HackTheCorps when using netrunner chairs through JackedIn.

By default, GhostNET overrides JackedIn's existing hacking action, preventing HackTheCorps from launching through the same interface.

The compatibility workaround separates the two execution paths, allowing both hacking systems to coexist with independent keybindings.

| Keybind | Function | Status |
| --- | --- | --- |
| E | JackedIn / HackTheCorps | Working |
| G | GhostNET Corporate Breach | Working |
| N/A | GhostNET Website | Working |
| N/A | Redscript Compilation | Working |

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

## Technical Findings
GhostNET modifies the following shared JackedIn script:

`r6/scripts/JackedIn/JackedInSystem.reds`

GhostNET routes JackedIn's existing chair input through its own street and corporate breach functions before falling back to the original hacking function.

The corporate breach method can return `true` even when no corporate target is queued. This prevents the original JackedIn hacking function from executing, effectively blocking other extensions such as HackTheCorps.

The successful workaround restores the original JackedIn execution path through `StartHack()` and creates a separate CET hotkey that directly calls GhostNET's corporate breach function.

An earlier experimental custom redscript wrapper compiled successfully and was accessible through CET but did not reliably initiate GhostNET. Calling the existing corporate breach function directly proved successful.

## CET Hotkey Configuration
### Prerequisite
A compatible redscript modification restoring JackedIn's original hacking action is required.

The CET hotkey alone will not restore HackTheCorps functionality on E.

The modified redscript is not currently distributed through this repository pending original author permission.

### Creating the GhostNET Hotkey
1. Install Custom CET Hotkeys.
2. Launch Cyberpunk 2077.
3. Open the CET overlay.
4. Open Custom CET Hotkeys.
5. Navigate to Hotkey Creator.
6. Enter `GhostNet` as the hotkey label.
7. Add the following as a single command:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

8. Leave the optional Lua code block disabled.
9. Save the hotkey.
10. Restart Cyberpunk if required to register the new binding.
11. Open CET Bindings.
12. Locate GhostNet under Custom CET Hotkeys.
13. Assign G or another preferred unused key.
14. Save the binding.

### Testing
1. Access the GhostNET website and queue a corporate breach.
2. Sit in a compatible netrunner chair.
3. Press G to access GhostNET.
4. Exit GhostNET.
5. Press E to access HackTheCorps.

Both hacking systems were successfully accessed independently using this configuration.

Do not activate the GhostNET hotkey outside a compatible netrunner chair or during another active hacking session. The direct CET command does not independently enforce all original chair and session checks.

## Deployment Precautions
- Maintain GhostNET's intended Vortex conflict rule, loading after JackedIn.
- Back up original scripts outside the Cyberpunk installation directory.
- Do not leave duplicate `.reds` files inside `r6/scripts`.
- Duplicate files such as `JackedInSystem (1).reds` can cause redscript compilation failures.
- Verify the deployed script before launching the game.
- Future GhostNET updates or Vortex redeployment may overwrite local modifications.

## Known Limitations
- GhostNET corporate breach functionality has been tested.
- Independent street breach functionality requires further testing.
- A temporary blurred-screen and input-state issue was observed when exiting HackTheCorps during testing. Complete resolution has not yet been verified.
- The direct CET command should eventually be replaced with a dedicated GhostNET entry point that enforces chair and session-state checks.
- Compatibility with additional netrunning mods requires further testing.

## Proposed Native Implementation
The preferred long-term solution is for GhostNET to expose its own configurable input action rather than intercepting JackedIn's existing hacking input.

A native implementation should:
- Preserve JackedIn's original hacking action.
- Register an independent GhostNET keybind through CET or Input Loader.
- Maintain existing chair and workspot detection.
- Prevent overlapping hacking sessions.
- Support both corporate and street breaches.
- Properly restore gameplay, camera effects, and input state when exiting hacking interfaces.
- Minimize unnecessary overrides of shared dependency scripts.

This would improve compatibility with HackTheCorps and other extensions within the Cyberpunk 2077 netrunning mod ecosystem.

## Project Roadmap
- [x] Identify the conflicting input and execution paths.
- [x] Restore JackedIn / HackTheCorps functionality.
- [x] Identify a functional GhostNET CET command.
- [x] Register an independent GhostNET keybinding.
- [x] Verify both hacking systems can launch independently.
- [x] Document compatibility findings.
- [ ] Obtain original author permission to distribute modified redscript.
- [ ] Verify independent street breach functionality.
- [ ] Investigate remaining UI cleanup issues.
- [ ] Implement automatic hotkey registration.
- [ ] Package an installable compatibility patch.
- [ ] Test additional netrunning mod combinations.

## Credits
**Compatibility Research and Testing:** Miss Metaverse
**GhostNET:** rpierrecollado

**JackedIn, HackTheCorps, Hacking Replacement, and all other dependencies:** Their respective original developers.

This project is intended to improve interoperability between existing Cyberpunk 2077 mods, not replace or redistribute those mods.

## Permissions and Disclaimer
This is an unofficial, independently documented compatibility project. It is not affiliated with CD Projekt Red or the original mod developers.

GhostNET's published permissions require author approval for AI-assisted file modifications. Distribution of modified source files or an automated patch is deferred pending permission from the original creator.

No original mod files or assets are distributed through this repository.

All original code, assets, and intellectual property remain the property of their respective owners.

## Contributions
Compatibility reports, technical suggestions, and additional testing are welcome.

The original mod developers are welcome to review these findings and incorporate the proposed compatibility approach into their respective projects.

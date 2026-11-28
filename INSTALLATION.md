# Installation and Configuration Guide

## Project Status
This compatibility project is currently a working proof of concept.

The independent GhostNET keybinding has been successfully tested alongside a restored JackedIn breach activation function.

Distribution of the required modified redscript is pending original author permission.

This guide documents the verified configuration and does not currently constitute a complete standalone installation package.

## Requirements
- Cyberpunk 2077
- GhostNET
- JackedIn
- Cyber Engine Tweaks (CET)
- Custom CET Hotkeys
- All required dependencies for the above mods

### Optional Breach Minigames
- HackTheCorps
- Hacking Replacement
- Other compatible JackedIn-based breach minigames

HackTheCorps was used to verify the initial proof of concept.

Compatibility with additional breach minigames requires further testing.

### Tested Versions
- GhostNET v7b
- Jacked In v1.7.2a

The initial configuration was tested using Vortex Mod Manager on November 28, 2026.

## Expected Functionality

| Keybind | Function |
| --- | --- |
| E | Configured JackedIn breach minigame |
| G | GhostNET corporate breach |

The GhostNET keybind is independently configurable through CET.

The objective is to preserve JackedIn's original activation function while providing separate access to GhostNET.

Players should not be required to choose between GhostNET and their preferred JackedIn-based breach minigame.

## Before Installation
1. Completely close Cyberpunk 2077.
2. Back up your original mod files outside the Cyberpunk 2077 installation directory.
3. Verify that GhostNET and JackedIn are installed correctly.
4. Maintain GhostNET's intended Vortex conflict rule, allowing GhostNET to load after JackedIn.
5. Confirm that your preferred JackedIn-based breach minigame is installed and configured correctly.

Do not store backup copies of `.reds` scripts inside the game's scripts directory.

Redscript may attempt to compile duplicate files, resulting in duplicate class definitions and compilation errors.

## Step 1: Redscript Compatibility Modification
The affected script is:

`r6/scripts/JackedIn/JackedInSystem.reds`

GhostNET modifies this shared script to intercept JackedIn's existing breach activation function.

The compatibility modification restores the original JackedIn execution path through `StartHack()` instead of routing the original activation input through GhostNET's street and corporate breach functions.

GhostNET's existing corporate breach function remains available for independent activation through CET.

Distribution of the modified script is currently pending original author permission.

The CET configuration described below does not replace this prerequisite.

### Vortex Deployment Precautions
When applying an authorized compatibility modification through Vortex:

1. Open GhostNET's staging folder through Vortex.
2. Navigate to `r6/scripts/JackedIn/`.
3. Back up the original script outside the game directory.
4. Apply the compatibility modification to the correct script.
5. Deploy mods.
6. Verify that the intended script is present in the actual Cyberpunk 2077 installation directory.

Ensure that only one active copy of the shared script is present.

Do not accidentally create additional files such as:

- `JackedInSystem (1).reds`
- `JackedInSystem (2).reds`

These duplicate files can cause redscript compilation failures.

## Step 2: Configure the GhostNET Hotkey
Once the required redscript compatibility modification is installed:

1. Launch Cyberpunk 2077.
2. Open the Cyber Engine Tweaks overlay.
3. Open Custom CET Hotkeys.
4. Select Hotkey Creator.
5. Enter `GhostNet` as the Hotkey Label.
6. Add the following as a single command:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

7. Click Add beside the command field.
8. Leave the optional Lua code block disabled.
9. Save the hotkey.
10. Completely restart Cyberpunk 2077 if required to register the new binding.
11. Open the CET Bindings menu.
12. Locate GhostNet under Custom CET Hotkeys.
13. Assign G or another preferred unused key.
14. Save the binding.

The command directly invokes GhostNET's existing corporate breach function.

An additional Lua wrapper or custom redscript entry point is not required for this particular verified CET command.

## Step 3: Test Compatibility
1. Load your Cyberpunk 2077 save.
2. Access the GhostNET website through an in-game computer.
3. Queue a corporate breach.
4. Sit in a compatible netrunner chair.
5. Press G to launch GhostNET.
6. Exit GhostNET completely.
7. Press E to launch your configured JackedIn breach minigame.
8. Exit the breach minigame completely.
9. Verify that normal gameplay, camera effects, and input controls are restored.

HackTheCorps was used to verify the initial compatibility workaround.

Other JackedIn-based breach minigames may require additional testing.

Do not activate the GhostNET hotkey outside a compatible netrunner chair or during another active hacking session.

## Troubleshooting

### E Still Launches GhostNET

The required redscript compatibility modification may not have been applied correctly.

Verify that:

- The intended version of JackedInSystem.reds is deployed.
- GhostNET's original script has not overwritten the modification.
- Vortex has deployed the correct file.
- No additional mod is overriding the restored execution path.

The CET hotkey alone does not restore JackedIn's original activation function.

### G Does Nothing

Verify that:

- The GhostNet hotkey exists in Custom CET Hotkeys.
- The command is saved as a single command.
- The optional Lua code block is disabled.
- G is assigned correctly in CET Bindings.
- No conflicting hotkey is preventing activation.
- You are seated in a compatible netrunner chair.
- No other hacking session is active.

Use the Run Now function in Custom CET Hotkeys to test the command independently of the assigned key.

If the command works through Run Now but not through G, investigate the CET keybinding configuration.

### GhostNET Command Returns an Error

Open the CET console and test:

```lua
local sys = Game.GetScriptableSystemsContainer():Get("JackedInSystem"); print(sys)
```

If the system is available, the console should return a system reference.

Then test GhostNET's corporate breach function directly:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

Only perform the breach activation test while seated in a compatible netrunner chair.

A successful command execution does not necessarily confirm that a breach has launched.

Check whether the interface opens or a GhostNET notification appears.

### Redscript Compilation Fails
Check for duplicate scripts within:

`Cyberpunk 2077/r6/scripts/`

Look particularly for files such as:

- `JackedInSystem (1).reds`
- `JackedInSystem (2).reds`

Move duplicate or backup scripts outside the game directory.

If necessary:
1. Purge deployed mods through Vortex.
2. Inspect the game directory for leftover duplicate scripts.
3. Move confirmed duplicate files to a backup location.
4. Reinstall the affected original mods if their source files were modified incorrectly.
5. Redeploy mods.
6. Restart Cyberpunk 2077.

Do not delete unrelated scripts or required mod files.

### Blurred Screen or Unresponsive Controls After Exiting a Breach

A temporary blurred-screen and input-state issue was observed when exiting HackTheCorps during testing.

Re-entering and exiting the breach minigame a second time restored normal gameplay in the observed instance.

This is a temporary workaround, not a confirmed permanent solution.

If the issue persists, reload a clean save or restart Cyberpunk 2077.

Further investigation of hacking-session cleanup is required.

### GhostNET Stops Working After an Update
A GhostNET or JackedIn update may overwrite the compatibility modification or change the relevant methods.

Verify the installed version and deployed script before attempting to reapply any compatibility modification.

Do not assume that a modification developed for an earlier version will remain compatible with future releases.

## Known Limitations
- Independent corporate breach activation has been verified.
- Independent street breach functionality remains unverified.
- Additional JackedIn-based breach minigames require compatibility testing.
- The direct CET command does not independently enforce all chair, workspot, and session-state checks.
- Automatic GhostNET hotkey registration has not yet been implemented.
- The complete resolution of hacking interface cleanup issues has not yet been verified.

## Uninstallation
1. Close Cyberpunk 2077.
2. Restore the original GhostNET redscript by reinstalling GhostNET or restoring an appropriate original backup.
3. Deploy mods through Vortex.
4. Remove any additional compatibility script files.
5. Launch Cyberpunk 2077.
6. Open Custom CET Hotkeys.
7. Remove the custom GhostNet hotkey.
8. Restart Cyberpunk 2077 if necessary.

Restoring GhostNET's original script may also restore its original interception of JackedIn's activation function.

## Reporting Compatibility

When reporting compatibility with additional JackedIn-based breach minigames, please include:

- Cyberpunk 2077 version
- GhostNET version
- JackedIn version
- Installed breach minigame or hacking replacement
- Other installed netrunning mods
- Mod manager and relevant conflict rules
- Configured keybindings
- Steps to reproduce the issue
- Relevant CET or redscript error messages

Do not include private information or redistribute original mod archives.

## Credits
Compatibility research, development, troubleshooting, and testing by Miss Metaverse.

All original mods, code, and assets belong to their respective developers.

Compatibility research, development, troubleshooting, and testing by Miss Metaverse.

All original mods, code, and assets belong to their respective developers.

# Installation Guide

## Requirements
- Cyberpunk 2077
- GhostNET v7b
- Jacked In v1.7.2a
- HackTheCorps
- Cyber Engine Tweaks
- Custom CET Hotkeys
- All required dependencies for the above mods

## Before Installation
Back up your original mod files outside the Cyberpunk 2077 installation directory.

Maintain GhostNET's intended Vortex conflict rule, allowing GhostNET to load after JackedIn.

Do not keep duplicate .reds files inside the game's scripts directory.

## Step 1: Redscript Compatibility Modification
The affected file is:

`r6/scripts/JackedIn/JackedInSystem.reds`

The compatibility modification restores JackedIn's original hacking execution path through StartHack() instead of routing the original input through GhostNET's breach functions.

Distribution of the modified script is currently pending original author permission.

The CET configuration below does not replace this prerequisite.

## Step 2: Configure the GhostNET Hotkey
1. Launch Cyberpunk 2077.
2. Open Cyber Engine Tweaks.
3. Open Custom CET Hotkeys.
4. Select Hotkey Creator.
5. Enter GhostNet as the hotkey label.
6. Add the following single command:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

7. Disable the optional Lua code block.
8. Save the hotkey.
9. Restart Cyberpunk if required.
10. Open CET Bindings.
11. Locate GhostNet under Custom CET Hotkeys.
12. Assign G or another unused key.
13. Save the binding.

## Step 3: Test Compatibility

1. Queue a corporate breach through the GhostNET website.
2. Sit in a compatible netrunner chair.
3. Press G to launch GhostNET.
4. Exit GhostNET completely.
5. Press E to launch HackTheCorps.

Do not activate the GhostNET hotkey outside a compatible netrunner chair or during another active hacking session.

## Troubleshooting

### Redscript compilation fails

Check for duplicate scripts, particularly files named:
- JackedInSystem (1).reds
- JackedInSystem (2).reds

Move duplicate files outside the game directory and redeploy through Vortex.

### GhostNET hotkey does nothing
Confirm that the hotkey is registered in CET Bindings.

Use the Run Now function in Custom CET Hotkeys to test the command independently.

### E still launches GhostNET
Verify that the required redscript compatibility modification is actually deployed.

The CET hotkey alone does not restore the original JackedIn execution path.

## Uninstallation
Remove the custom CET hotkey.

Restore the original GhostNET redscript by reinstalling GhostNET and deploying its original files.

Restart Cyberpunk 2077.

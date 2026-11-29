# Development Notes

## Root Cause

GhostNET replaces JackedIn's `r6/scripts/JackedIn/JackedInSystem.reds`. In GhostNET v7, the `PlayerPuppet.OnAction` wrapper sends JackedIn's chair input (E) through:

```
TryGhostNETStreetBreach()  ->  TryGhostNETCorpBreach()  ->  StartHack()
```

`TryGhostNETCorpBreach()` returns `true` even when no corporate target is queued, so JackedIn's `StartHack()` is never reached.

## Implementation

GhostPatcher ships one replacement script and one Input Loader file.

### E: JackedIn

`JackedIn_Trigger` (and `Choice1` while scanning) calls JackedIn's original `StartHack()`, with JackedIn's existing workspot and chair checks.

### G: GhostNET

`r6/input/GhostPatcher/GhostPatcher.xml` defines a `GhostNET_Trigger` action on `IK_G` (button released), added to the `Exploration` context with `append="true"`. This mirrors JackedIn's own input file.

The `OnAction` wrapper routes `GhostNET_Trigger` to `TriggerGhostNETHotkey()`, which:

1. Checks that JackedIn is enabled and no hacking session is active.
2. Checks that the player is in a workspot at a valid netrunner chair.
3. Runs GhostNET's original dispatch:

```
if !TryGhostNETStreetBreach() {
    TryGhostNETCorpBreach();
}
```

GhostNET's breach functions, callbacks, session handling, rewards and BetterNetrunning integration are unchanged.

## Notes

- GhostNET's pending street target is persistent and is cleared only from the GhostNET website. GhostPatcher intentionally keeps this behavior.
- `JackedInSystem.reds` contains original JackedIn and GhostNET code and is distributed only through Nexus Mods. It is excluded from this repository by `.gitignore`.

## Potential Future Improvements

- Configurable GhostNET keybinding.
- Configurable activation contexts.
- Broader testing with other JackedIn-based breach minigames and netrunning mods.
- Investigation of the post-breach blur and stuck chair issue.

## Resources

- [Cyberpunk Modding Wiki](https://wiki.redmodding.org)
- [Input Loader](https://github.com/jackhumbert/cyberpunk2077-input-loader)
- [redscript](https://github.com/jac3km4/redscript)

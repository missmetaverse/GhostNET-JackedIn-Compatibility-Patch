# Technical Development Notes

## Objective
Decouple GhostNET from JackedIn's shared breach activation function, allowing independent activation without overriding the player's configured breach minigame.

The objective is broader mod interoperability rather than compatibility with a single breach minigame.

HackTheCorps was used to verify the initial proof of concept.

## Affected Script

`r6/scripts/JackedIn/JackedInSystem.reds`

## Root Cause
GhostNET intercepts JackedIn's existing activation input and routes it through its own street and corporate breach functions before falling back to JackedIn's original StartHack() function.

The corporate breach function can return true even when no corporate breach is queued.

This prevents the original execution path from being reached, blocking other netrunning extensions that depend on JackedIn.

Changing the shared keybinding alone does not resolve this conflict because the underlying execution path remains shared.

## Verified Workaround
The successful local compatibility modification separates the original JackedIn execution path from GhostNET's corporate breach activation.

### JackedIn Activation
- Preserve JackedIn's existing activation input.
- Restore the original StartHack() execution path.
- Allow the player's configured breach minigame to launch normally.
- Preserve existing device and activation-context configuration where supported.

### GhostNET Activation
- Register an independent CET hotkey.
- Invoke GhostNET's existing corporate breach function directly.
- Keep GhostNET independent of JackedIn's original activation input.

The tested configuration uses E for JackedIn and G for GhostNET.

## Verified CET Command
The following command successfully activated GhostNET through Custom CET Hotkeys:

```lua
Game.GetScriptableSystemsContainer():Get("JackedInSystem"):TryGhostNETCorpBreach()
```

This command was configured as a single command with the optional Lua code block disabled.

Both E and G successfully activated their respective hacking systems during local testing.

## Experimental Implementation
An earlier experimental implementation exposed a public redscript method named TriggerGhostNETHotkey().

The modified script compiled successfully, and CET was able to locate and invoke the method without a Lua execution error.

However, the experimental method did not reliably initiate GhostNET.

Calling the existing TryGhostNETCorpBreach() function directly resolved the observed activation problem.

The experimental wrapper is not required for the currently verified CET command.

## Proposed Native CET Integration
GhostNET could eliminate its dependency on Custom CET Hotkeys by registering its own configurable hotkey through Cyber Engine Tweaks.

An illustrative implementation would be:

```lua
registerHotkey(
    "ghostnet_breach",
    "Launch GhostNET Breach",
    function()
        local sys = Game.GetScriptableSystemsContainer():Get("JackedInSystem")
        if sys then
            sys:TriggerGhostNETHotkey()
        end
    end
)
```

TriggerGhostNETHotkey() represents a proposed public redscript entry point.

It is not an existing upstream GhostNET API or a verified production implementation.

The method should perform appropriate activation-context validation before dispatching the requested GhostNET breach.

## Proposed Input Loader Integration
Alternatively, GhostNET could define its own input action through Input Loader.

Suggested action identifier:

`GhostNET_Trigger`

This action should remain independent of JackedIn's existing activation actions.

A dedicated input action would allow configurable GhostNET activation while preserving the original breach minigame functionality.

## Activation Context Configuration
A future implementation should allow players to configure where GhostNET can be activated without overriding the activation contexts of other netrunning extensions.

Potential configuration options include:

- Enable or disable GhostNET chair activation.
- Select an independent activation key.
- Restrict activation to compatible netrunner chairs.
- Support configurable device-specific activation.
- Require a queued corporate or street target.
- Prevent activation during another hacking session.

These are proposed features, not currently verified capabilities.

## Session Management
Independent keybindings alone do not guarantee complete runtime compatibility.

Both execution paths should maintain appropriate validation and cleanup.

A production implementation should:

- Verify the player is in a valid activation context.
- Prevent simultaneous hacking sessions.
- Validate pending GhostNET targets.
- Preserve original JackedIn state management.
- Restore gameplay controls after exiting a breach.
- Clear temporary camera and UI effects.
- Handle cancellation and unsuccessful breach attempts correctly.

A temporary blurred-screen and input-state issue was observed when exiting HackTheCorps during testing.

The underlying cause has not yet been established.

## Acceptance Criteria
- [x] E launches the configured JackedIn breach minigame, verified with HackTheCorps.
- [x] G independently activates GhostNET corporate breach functionality.
- [x] Both execution paths are accessible from the same netrunner chair.
- [x] GhostNET's website remains accessible.
- [x] Modified redscript compiles successfully.
- [ ] Independent street breach activation is verified.
- [ ] Additional JackedIn-based breach minigames are tested.
- [ ] Native configurable GhostNET keybinding is implemented.
- [ ] Custom CET Hotkeys is no longer required.
- [ ] Activation-context validation is implemented.
- [ ] Overlapping hacking sessions are prevented.
- [ ] UI, camera, and gameplay cleanup are verified.
- [ ] Standalone compatibility patch is packaged.

## Developer Resources
- Cyber Engine Tweaks: https://wiki.redmodding.org/cyber-engine-tweaks
- Cyberpunk Modding Wiki: https://wiki.redmodding.org
- Input Loader: https://github.com/Cyberpunk2077-Mods/InputLoader

## Development Status
Working local proof of concept.

The findings demonstrate that GhostNET and JackedIn-based breach minigames can have independent activation paths.

Broader compatibility testing, native keybinding registration, session validation, and cleanup improvements remain pending.

Distribution of modified original source files remains pending original author permission.

## Credits
Compatibility research, AI-assisted development, troubleshooting, and in-game testing by Miss Metaverse.

All original mods, code, and assets belong to their respective developers.

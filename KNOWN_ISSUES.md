# Known Issues

## Resolved in Local Testing

### Shared JackedIn Input Conflict
GhostNET intercepts JackedIn's existing breach activation function, preventing access to the player's configured breach minigame.

Status: Resolved in local proof-of-concept testing.

### Independent GhostNET Activation
GhostNET originally shared JackedIn's existing activation key.

Status: Resolved using an independent CET hotkey.

### Duplicate Redscript Compilation Errors
Additional copies of JackedInSystem.reds encountered during local development caused duplicate class definitions and compilation failures.

Status: Resolved by removing duplicate scripts and redeploying the mods.

## Open Issues

### Hacking Interface Cleanup
A temporary blurred-screen and input-state issue was observed when exiting HackTheCorps during compatibility testing.

Entering and exiting the breach minigame a second time restored normal gameplay in the observed instance.

The underlying cause requires further investigation.

### Street Breach Support
The verified CET command directly invokes GhostNET's corporate breach function.

Independent street breach functionality has not yet been verified.

### Activation Context Validation
The direct CET command does not independently enforce all original chair, workspot, and hacking-session checks.

GhostNET should eventually expose a dedicated entry point that validates the player's activation context before initiating a breach.

### Additional Breach Minigames
The compatibility modification preserves JackedIn's original execution path.

HackTheCorps was used to validate the initial proof of concept. Additional JackedIn-based breach minigames require individual compatibility testing.

### Native Keybinding Support
The current workaround relies on Custom CET Hotkeys.

Native keybinding registration is planned to eliminate this additional dependency.

### Future Mod Updates
GhostNET or JackedIn updates may overwrite the compatibility modification or change relevant methods.

Version-specific compatibility testing is required after updates.

## Reporting Issues

Please include:
- Cyberpunk 2077 version
- GhostNET version
- JackedIn version
- Installed breach minigame or hacking replacement
- Other installed netrunning mods
- Mod manager
- Relevant file conflict rules
- Configured activation keys
- Steps to reproduce
- Expected behavior
- Actual behavior
- Relevant CET or redscript errors
- Screenshots, where applicable

Do not include private information or redistribute original mod archives.

## Project Status
Working local proof of concept.

Broader compatibility testing, native implementation, and distribution of modified redscript remain pending.

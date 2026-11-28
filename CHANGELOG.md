# Changelog
All notable changes to the GhostNET-JackedIn Compatibility Patch project will be documented here.

## [0.1.0] - 2026-11-28

### Added
- Initial compatibility research and technical documentation.
- Independent GhostNET activation through CET.
- Configuration and troubleshooting documentation.
- Proposed native keybinding implementation.
- Broader compatibility scope covering JackedIn-based breach minigames.

### Fixed in Local Testing
- GhostNET intercepting JackedIn's original breach activation function.
- Inability to access the configured JackedIn breach minigame from netrunner chairs.
- Shared input conflict between GhostNET and JackedIn-based breach minigames.
- Duplicate redscript compilation errors encountered during local development.

### Verified
- E launches the configured JackedIn breach minigame, tested with HackTheCorps.
- G independently launches GhostNET corporate breach functionality.
- Both activation paths are accessible from the same netrunner chair.
- GhostNET's in-game website remains accessible.
- Modified redscript compiles successfully.
- GhostNET's corporate breach method is callable through CET.
- Custom CET Hotkeys supports independent GhostNET key assignment.

### Known Limitations
- Additional JackedIn-based breach minigames require individual compatibility testing.
- Independent street breach functionality remains unverified.
- Hacking interface cleanup requires further investigation.
- The direct CET command does not enforce all original activation-context checks.

### Planned
- Native independent GhostNET keybinding.
- Configurable activation contexts.
- Automatic CET hotkey registration.
- Corporate and street breach support.
- Improved hacking-session validation and cleanup.
- Broader netrunning mod interoperability testing.
- Standalone installable compatibility patch, pending author permission.

### Release Status
Version 0.1.0 represents a locally verified proof of concept and documentation milestone, not a standalone installable mod.

Compatibility research, AI-assisted development, troubleshooting, and in-game testing by Miss Metaverse.

# Installation

Download GhostPatcher from the official [Nexus Mods page](https://www.nexusmods.com/cyberpunk2077/mods/40003).

## Requirements

- GhostNET
- Jacked In
- Netrunning Overhaul - Slightly Worse Netrunning
- All dependencies required by the above mods, including Input Loader
- Optional: a JackedIn-based breach minigame, such as Hacking Replacement (Hack The Corps)

GhostPatcher adds no further dependencies.

## Overwrite Order

GhostPatcher must overwrite both GhostNET and JackedIn. All three ship `r6/scripts/JackedIn/JackedInSystem.reds`.

1. JackedIn
2. GhostNET
3. GhostPatcher

## Vortex

1. Install JackedIn and GhostNET, with GhostNET loading after JackedIn.
2. Download GhostPatcher from Nexus with **Mod Manager Download**, or drag the ZIP into the Vortex Mods tab.
3. Enable GhostPatcher.
4. When Vortex reports the file conflict, set GhostPatcher to **load after** GhostNET and JackedIn.
5. Deploy, then launch the game.

## Manual Installation

1. Install JackedIn, then GhostNET.
2. Extract the GhostPatcher ZIP into your Cyberpunk 2077 game folder (the folder containing `r6`).
3. Allow it to overwrite `r6/scripts/JackedIn/JackedInSystem.reds`.

## Package Contents

| File | Purpose |
| --- | --- |
| `r6/input/GhostPatcher/GhostPatcher.xml` | Binds G to GhostNET through Input Loader |
| `r6/scripts/JackedIn/JackedInSystem.reds` | Restores E to JackedIn's breach and routes G to GhostNET |

## Usage

1. Queue a street or corporate target on the GhostNET website.
2. Sit in a compatible netrunner chair.
3. Press **G** for GhostNET, or **E** for your JackedIn breach minigame.

## Updating From the CET Workaround

If you previously used the Custom CET Hotkeys workaround, delete the GhostNET hotkey from Custom CET Hotkeys so G does not trigger twice.

## Troubleshooting

- **E still launches GhostNET:** GhostPatcher is not winning the file conflict. Check the overwrite order and redeploy.
- **G does nothing:** confirm Input Loader is installed, that you are seated in a compatible chair, and that a target is queued on the GhostNET website.
- **Redscript fails to compile:** remove any duplicate files such as `JackedInSystem (1).reds` from `r6/scripts/JackedIn/`.

See [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for confirmed issues and workarounds.

## Uninstallation

Disable or remove GhostPatcher and deploy. GhostNET's own `JackedInSystem.reds` is restored, along with its original E behavior.

# Known Issues

## Blurred Screen and Stuck Netrunner Chair After a Breach

After exiting a breach minigame, particularly Hack The Corps, the screen may occasionally remain blurry and the player may be unable to stand up from the netrunner chair.

**Workaround:** press **E** to re-enter the breach minigame, then exit again.

This was observed with both the earlier CET workaround and the native v1.0.0 input implementation. The underlying cause is unconfirmed.

Tracked on GitHub: [GhostPatcher issues](https://github.com/missmetaverse/GhostPatcher/issues)

## Street Breach Launches Instead of a Corporate Breach

GhostNET's original dispatch tries a queued street breach before a corporate breach. GhostPatcher preserves this order, so a street breach may launch when you expect a corporate one.

**Workaround:** check your queued targets on the GhostNET website, and cancel the street target if you want to run the corporate breach.

## Mod Updates

GhostNET or JackedIn updates may replace `JackedInSystem.reds` or change the methods GhostPatcher uses. After updating either mod, confirm GhostPatcher still overwrites both, and check for a GhostPatcher update.

## Untested Breach Minigames

GhostPatcher preserves JackedIn's original activation path, so other JackedIn-based breach minigames should work. Only Hack The Corps has been tested so far. Compatibility reports are welcome.

## Reporting Issues

Please include your game version, GhostNET and JackedIn versions, breach minigame, other netrunning mods, mod manager and load order, steps to reproduce, and any redscript errors.

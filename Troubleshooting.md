Start with the [known issues](Known-Issues) and note your installed release. If the problem persists, follow [Reporting Bugs](Reporting-Bugs) so there is enough information to reproduce it.

## macOS blocks the app

The app is ad-hoc signed, not Developer ID signed or notarized. Download it from this project’s [Releases](https://github.com/Neo-K-Labs/ZkMacOS/releases), verify the checksum, and follow [Installation → macOS approval](Installation#approve-the-downloaded-app-in-macos). Only approve a copy you trust. A Sparkle update signature is separate from Apple’s initial approval process.

## The app does not start

Check that the Mac is Apple Silicon and runs macOS 26 or newer. Install the app in Applications and eject the DMG before launching. Do not copy just the engine executable out of the bundle; its libraries and resources are required.

Preserve the relevant [launcher log and crash report](User-Data#collect-logs). An Intel Mac or an older macOS version is not supported by these builds.

## Steam login does not respond

Start the normal macOS Steam client and sign in first, then fully quit and reopen Zero-K. The port does not require Zero-K’s Steam-store installation. Try ordinary Zero-K account login or offline play to separate a Steam connection problem from a general startup problem.

## Graphics are slow, distorted, or missing

Start with Low graphics, **Interface Only** Retina, and MetalFX, HDR, GPU sharing and DisplayLink off. Quit Zero-K before turning Retina on or off. Compare the same map and camera before and after changing one setting. Full Retina draws more world pixels; optional features do not guarantee a speedup.

For HDR brightness or color problems, test with **macOS HDR display output** off first. This is separate from the game’s lighting/HDR controls. If enabling a feature logs a fallback warning, include that warning in your report.

## UI panels become transparent or disappear

This is an unresolved reported issue during some live multiplayer joins. Capture a screenshot and preserve `infolog.txt` before changing settings or reloading the UI. Note whether it happens on first join, catch-up, reconnect, and replay playback. `/luaui reload` rebuilds LuaUI, but it has not been confirmed to recover this particular problem. See [Known Issues](Known-Issues).

## A display setting does not apply

Quit the running game before turning Retina on or off or changing Notchful Fullscreen. Switching between Interface Only and Full Retina is supported while the game is running. Graphics features added in newer source may be absent from an older release. Check the option’s [configuration page](Configuration) before editing files.

## Trackpad gestures are unexpected

Disable three-finger tilt and use Option + two fingers. Check system-reserved gestures and [Trackpad configuration](Configuration-Trackpad). A camera gesture is separate from tap-to-click or secondary click.

## Updating fails

Finish the game and quit normally; Sparkle waits for the engine and helper to exit. Do not run Homebrew upgrades at the same time. You can replace the app with the latest DMG while keeping [Application Support](User-Data). Local builds without the public verification key have updating disabled. See [Updating and Uninstalling](Updating-and-Uninstalling).

## Play is unavailable

If the launcher says **Update ZkMacOS to play**, its compatibility check found a mismatch. Open **Settings → General → Updates** and select **Check for Updates…**. If no update is available, include your release and the component named by the launcher when [reporting the problem](Reporting-Bugs).

If the launcher says it could not verify versions with the lobby, check your connection and select **Check Again**. A failed network check is different from a confirmed version mismatch. A matching version string alone does not make a different engine compatible; do not edit it to bypass the check. Port maintainers follow [Engine Updates](Development-Engine-Updates).

## Build or release failures

Use [Building and Testing](Development-Build-and-Test#build-failures) for compiler, SDK, cache and native-library failures, or [Creating a Release](Development-Releases#failures-and-retries) for preflight/signing/upload failures.

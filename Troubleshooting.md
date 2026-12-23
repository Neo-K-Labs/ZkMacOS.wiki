Start with the last thing you could do. If the launcher opened, [check the message below Play](#play-is-unavailable). If the game ran and then failed, [copy the logs](User-Data#collect-logs) before opening it again.

## Play is unavailable

| Launcher message | What to do |
| --- | --- |
| **Checking Zero-K versions…** | Give the check time to finish. The release launcher checks again before starting if the last result is old. |
| **Update ZkMacOS to play** | Note which component the message names (engine or Chobby, the lobby). [Use **Check for Updates…** in the launcher](Updating-and-Uninstalling#in-app-updates). Reopen the updated launcher and try **Check Again** if prompted. |
| **Couldn’t verify Zero-K versions with the lobby** | Check your internet connection and choose **Check Again**. This means the check couldn’t finish. It doesn’t establish a version mismatch or a lobby outage. |
| **The bundled Zero-K engine is missing** or **This build is missing its version information** | [Replace the complete app](Updating-and-Uninstalling#replace-the-app-manually). Leave your game data in place. |

**Already on the latest release?** Compare [Settings → About](Reporting-Bugs#find-version-information) with the [published download](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest). If a mismatch persists, use **Neo-K Discord** or [get help](Getting-Help) with the version, component and exact message. A compatible Mac build may still need to be released. You can leave the launcher open for retries or check back later.

In [202612.23.0](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202612.23.0) or later, a newer Zero-K game version no longer blocks Play. Chobby downloads the required game when you join a battle. If an older launcher names the game as the blocker, update the Mac app first.

Changing a version string won’t make different game simulations compatible. Reinstalling the same release or deleting maps won’t update its engine.

In ZkMacOS 202612.15.0 or later, choose **Play Offline** if the launcher can’t reach the lobby or your build is incompatible. You can also right-click or hold **Play** and choose **Play Offline**. This skips Steam and disables account sign-in and multiplayer for the session. You can play campaign or skirmish with installed content. New downloads require an internet connection.

To go online again, quit the game. If needed, choose **Check Again** to retry the lobby check or **Check for Updates…** in Settings to find a compatible build. Then launch with **Play**.

## macOS blocks the app

Follow [macOS approval](Installation#approve-the-downloaded-app-in-macos) for a trusted download. The update signature doesn’t establish an Apple-verified publisher. If macOS warns about damage or malware, stop and [ask for help](Getting-Help).

## The app does not start

Check the [Mac requirements](Installation#requirements). Open the complete app from Applications after ejecting the disk image. The engine depends on libraries inside the app. If it closes right away, collect the [launch log and any Mac crash report](User-Data#collect-logs).

## Steam login does not respond

Start the Mac Steam client, sign in, then quit and reopen Zero-K. If it still stalls, [turn off Steam login](Configuration-Game-and-Interface#steam-login) and try a Zero-K account or offline play. Mention whether that worked when you ask for help.

## Graphics are slow, distorted, or missing

1. Save a screenshot and note the current settings. Pick a view you can return to on the same map.
2. Try Low graphics, **Interface Only** Retina and [MetalFX, HDR, GPU sharing and DisplayLink](Configuration-Graphics) off. For a brightness or color issue, try **HDR Output** off first. The game’s lighting settings are separate.
3. Restore one option at a time. Check the same camera position and [FPS counter](Configuration-Graphics#retina-modes-metalfx-and-fps). Include any fallback warnings from `infolog.txt` in your report.

## UI panels become transparent or disappear

Capture the screen before changing anything. Note whether this happened on a live join, during catch-up, after reconnecting or in a replay. If you try `/luaui reload` afterward, record the result. It rebuilds the interface, but we don’t know whether it fixes [this issue](Known-Issues).

## A display setting does not apply

Check [when the change takes effect](Configuration#applying-changes). Wait for the game to finish loading before retrying a change it didn’t confirm. For MetalFX, check the Retina mode. For DisplayLink, check the FPS limit. Older releases may lack a control entirely.

## Trackpad gestures are unexpected

Try the [gesture checks](Configuration-Trackpad#troubleshooting-gestures) to separate camera movement from Mac gestures and click settings.

## Updating fails

Finish your match and quit normally. If an update is still installing, let it finish before using Homebrew. If the updater is missing or broken, [replace the app manually](Updating-and-Uninstalling#replace-the-app-manually) or [upgrade the cask](Updating-and-Uninstalling#optional-update-through-homebrew). Local builds without the public update key have no updater.

Still stuck? [Report the problem](Reporting-Bugs) with your version and the last step that worked.

## Build or release failures

See [build failures](Development-Build-and-Test#build-failures) for compiler, SDK, cache and library errors, or [release retries](Development-Releases#failures-and-retries) for signing, preflight and upload errors.

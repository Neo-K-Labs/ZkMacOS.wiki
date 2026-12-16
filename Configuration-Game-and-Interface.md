Use the Mac launcher to choose how you sign in, what other players see at the start of a match and how much space maps can use. The game also has its own [cursor controls](#window-and-cursor-behavior).

## Steam login

Open **Settings → General → Steam Integration** before pressing **Play**. Quit the running game first to change **Log in with Steam**.

- **Log in with Steam** starts on. If you’d prefer a Zero-K account or offline play, turn it off and choose in the lobby.
- **Automatically start Steam** starts on. The launcher opens the regular Mac Steam client minimized if needed. You can also start Steam and sign in yourself. You don’t need the Steam store copy of Zero-K.
- **Automatically close Steam** starts off. When enabled, it quits Steam only if the launcher started it for that session.

The app bundles a Steam helper. You supply the Steam client and account. If sign-in stalls, see [Steam troubleshooting](Troubleshooting#steam-login-does-not-respond).

Under **General → Launcher**, you can also choose **Automatically start Zero-K on launch**, **Hide launcher after starting Zero-K** or **Close launcher on game exit**. All three start off. Older releases may show **Close launcher after starting Zero-K** for the hide option.

## Start message and commander marker

To play without announcing your setup, open **Settings → Game → Start Messages** and turn off **both** switches before the match.

| Control | Starts at | What other players see |
| --- | --- | --- |
| **Game start warning** | Off | An all-chat message mentioning your setup and possible disconnections. |
| **Game start map marker** | On | A shared “Playing on MacOS” marker where your commander spawned. |
| **Message wording** | macOS | Choose **ZkMacOS**, **macOS** or **Laptop** for both announcements. |

The marker appears after the game clears its initial markers. It stays at the starting position even if the commander moves. On shared teams the game looks for your commander. Spectating, watching a replay or reloading the interface mid-game won’t trigger an announcement.

The launcher writes `MacAnnounceChat` and `MacAnnounceMarker` (`1` on, `0` off) to [`macos-start-messages.cfg`](User-Data). Older engine preferences only supply missing values. A custom announcement widget can override this behavior.

## Map downloads and storage

Open **Settings → Game → Downloads & Storage**. If you keep downloading a map you play often, check **Stream Maps** and the two cleanup limits.

| Setting | Default | How it works |
| --- | --- | --- |
| **ZkLib CDN Downloads** | On | Uses ZkLib for available game versions, maps and replays. Games use Rapid instead when it can reuse enough cached files or the mirror doesn’t work. Quit the game before changing this. |
| **Stream Maps** | Off | Keeps maps temporarily on disk. Switching maps, leaving a room or quitting can clear them. |
| **Maximum map cache size** | 10,240 MiB | Removes older downloads first and keeps the current map available. Enter `0` for unlimited space. |
| **Remove unused maps after** | 90 days | Counts from the last play date, or from download if you haven’t played it. Enter `0` to disable age-based removal. |

The size and age controls are unavailable while streaming. To free space now, see [what the maintenance buttons remove](User-Data#clear-downloads-or-reset-settings).

## Window and cursor behavior

The lobby and the match share one Mac window. It starts windowed and remembers the last window mode. Use the green window button for regular Mac fullscreen. To keep the pointer inside the game, enable **Settings → Interface → Mouse Cursor → Lock Cursor to Window** in-game. It’s off by default. To use the screen beside the camera, see [Notchful Fullscreen](Configuration-Graphics#notchful-fullscreen).

## First-launch warning

The [first-launch warning](Installation#first-launch) appears once per app version. The launcher records acknowledgments in `startup-warning-versions.json` in your [data folder](User-Data). Updating or resetting launcher preferences can bring it back.

## Crash and error reporting

[Telemetry](Telemetry) explains what goes to Sentry and how to review or stop reports. Those choices are independent of in-game announcements.

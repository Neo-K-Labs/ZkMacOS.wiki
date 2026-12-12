## Start message and commander marker

Open **Settings → Game → Start Messages** in the graphical launcher. The all-chat warning is off by default; the map marker is on by default.

| Setting | Behavior |
| --- | --- |
| **Game start warning** | Sends a message to all chat when a match starts |
| **Game start map marker** | Places a shared marker at your starting commander’s spawn position |
| **Message wording** | Identifies your setup as ZkMacOS, macOS, or Laptop in the message and marker |

They do not announce while spectating, watching a replay, or reloading the UI mid-game. The marker waits until the game’s initial marker cleanup has finished, then remains as an ordinary shared map marker. The widget uses your owned commander in shared teams.

The manual engine settings are `MacAnnounceChat` and `MacAnnounceMarker`; use `1` to enable either option or `0` to turn it off.

## Map downloads and storage

Open **Settings → Game → Downloads & Storage** in the launcher.

| Setting | Default | Behavior |
| --- | --- | --- |
| **ZkLib CDN Downloads** | On | Tries the mirror for maps and replays, then falls back to Zero-K’s download source. Quit Zero-K to change it. |
| **Stream Maps** | Off | Keeps downloaded maps in a temporary cache. Switching maps, leaving a room or quitting can clear it, so a map may download again. |
| **Maximum map cache size** | 10,240 MiB | Removes older cached downloads first while keeping the current map available. Enter 0 for no size limit. |
| **Remove unused maps after** | 90 days | Uses the last play date, or the download date if there is no play history. Enter 0 to turn off age-based removal. |

The size and age controls are unavailable while Stream Maps is enabled.

## Window and cursor behavior

The lobby has separate display choices for the menu and game. Both start windowed. To change mouse capture, use **Settings → Interface → Mouse Cursor → Lock Cursor to Window** in game; it starts disabled.

[Notchful fullscreen](Configuration-Graphics#notchful-fullscreen) is optional and requires a full app restart. Its resource-bar layout activates only when the window actually covers the notch.

## Steam login

In launcher **Settings → General → Steam Integration**, leave **Log in with Steam** enabled if you want to use Steam. **Automatically start Steam** starts it minimized before the game if necessary. Otherwise, start the regular macOS Steam client and sign in before pressing **Play**. The bundled helper handles the connection to Steam.
You do not need a macOS Zero-K installation from the Steam store, and the app
does not bundle the Steam client or anyone else's account.

Steam is optional. Use ordinary Zero-K account login or offline play if you do
not want Steam integration. If Steam login does not respond, check that Steam
is running and signed in, then fully quit and reopen Zero-K.

## First-launch warning

The startup warning is acknowledged separately for each app version. Acknowledgments are stored in `startup-warning-versions.json` under [Application Support](User-Data). The warning links to the ZkMacOS issue tracker and explains the risks of using an experimental third-party client.

## Crash and error reporting

All reporting controls now live in **Settings → Telemetry**. See [Telemetry](Telemetry) for automatic reporting, per-report consent, optional attachments, privacy, the restart-required master switch and manual bug reports.

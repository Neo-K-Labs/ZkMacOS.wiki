## Start message and commander marker

Open the lobby’s **Settings → Game** tab. Both options default to **On** and can be changed independently:

| Setting | Behavior |
| --- | --- |
| **ZkMacOS start message** | Sends `Playing on ZkMacOS; sorry if technical issues disconnect me.` to all chat when a game starts |
| **ZkMacOS start marker** | Places a shared `Playing on ZkMacOS` map marker at your starting commander’s spawn position |

They do not announce while spectating, watching a replay, or reloading the UI mid-game. The marker waits until the game’s initial marker cleanup has finished, then remains as an ordinary shared map marker. The widget uses your owned commander in shared teams.

The manual engine settings are `MacAnnounceChat = 1` and `MacAnnounceMarker = 1`; use `0` to turn either off. Saved lobby selections are reapplied on later launches.

## Window and cursor behavior

The lobby has separate display choices for the menu and game. Both start windowed. To change mouse capture, use **Settings → Interface → Mouse Cursor → Lock Cursor to Window** in game; it starts disabled.

[Notchful fullscreen](Configuration-Graphics#notchful-fullscreen) is optional and requires a full app restart. Its resource-bar layout activates only when the window actually covers the notch.

## Steam login

Start the normal macOS Steam client and sign in before opening Zero-K. Use the
lobby's Steam login option; the bundled helper handles the connection to Steam.
You do not need a macOS Zero-K installation from the Steam store, and the app
does not bundle the Steam client or anyone else's account.

Steam is optional. Use ordinary Zero-K account login or offline play if you do
not want Steam integration. If Steam login does not respond, check that Steam
is running and signed in, then fully quit and reopen Zero-K.

## First-launch warning

The startup warning is acknowledged separately for each app version. Acknowledgments are stored in `startup-warning-versions.json` under [Application Support](User-Data). The warning links to the ZkMacOS issue tracker and explains the risks of using an experimental third-party client.

## Crash and error reporting

Open **Settings → Lobby**. All three switches start off.

| Setting | Behavior |
| --- | --- |
| **Automatic Crash Reporting** | Sends qualifying macOS-port crash reports to the maintainer through Sentry without asking |
| **Automatic Error Reporting** | Independently sends recognized macOS-port rendering and custom-widget errors |
| **Disable All Telemetry** | After a full restart, forces both automatic options off, suppresses report prompts and prevents all Sentry requests |

With automatic crash reporting off, a qualifying crash offers **Send Report** or **Don’t Send**. Apple sometimes writes its crash report after the app exits; the offer may appear on the next launch. Declining does not send a report. Enabling or disabling **Disable All Telemetry** requires restarting the entire app. Turning it off leaves both automatic switches off.

Reports are filtered on your Mac before upload. The first relevant crash frame must point to the custom launcher, identifiable macOS bridge code, or the bundled graphics translation libraries. Merely running on macOS does not qualify. General simulation, gameplay, networking and upstream Lua errors are excluded. Expected fallbacks, such as an unavailable HDR display, are excluded too. This is a conservative attribution rule, not a statistically measured probability; some macOS-related failures will be missed.

Reports include macOS and app versions, bundled app/engine/lobby/infrastructure commits, an available Zero-K game version, stable error identifiers and a filtered crash stack for crashes. No account name, email, persistent user/machine identifier, chat, replay, full log or raw Apple crash report is sent. Sentry receives your IP address as part of the network connection, so this is not a promise of complete anonymity. Error messages are reduced to known identifiers, which deliberately limits detail.

Only reports from this app bundle are considered. Old reports are limited to the previous seven days, and uploads are deduplicated and limited to ten attempts per day. Automatic reports require the launcher to remain running or the app to be reopened. Some crash frames may remain unsymbolicated. The launcher dSYM is retained locally when building.

For bugs outside these checks, or to provide reproduction steps, use [Reporting Bugs](Reporting-Bugs).

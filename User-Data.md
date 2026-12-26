In the launcher, choose **Settings → Maintenance → Open Game Data Folder**. This is where to look for a replay, back up your progress or find a log after a crash.

## Location and contents

In Finder, press **Shift-Command-G** and paste

```text
~/Library/Application Support/Zero-K
```

| Inside this folder | What you’ll find |
| --- | --- |
| `demos/` and `Saves/` | Replays and saved games |
| `infolog.txt` and `log/` | Engine and launch logs |
| `screenshots/` | Game screenshots |
| `games/`, `maps/`, `packages/`, `pool/` and `rapid/` | Game and map content and download records |
| `cache/downloaded-maps/` | Cached maps managed by the launcher and game |
| `springsettings.cfg` | Engine, graphics, trackpad and reporting settings |
| `macos-start-messages.cfg` | Announcement switches and wording |
| `startup-warning-versions.json` | Versions for which you accepted the startup warning |
| `LuaMenu/Config/IGL_data.lua` | Lobby preferences, which can include saved login information |
| `LuaUI/Config/ZK_data.lua` | In-game interface and widget settings, including cursor locking |

Use the [settings menus](Configuration) where possible. If you edit files, quit the app completely and make a backup first. The Mac launcher also uses macOS preferences for choices such as Steam integration. Developer runs can use another folder via `ZKMACOS_DATA_DIR`.

## Collect logs

Copy `infolog.txt` before starting another game. For startup failures, include `log/launcher.log` or `log/engine-launch.log` if present. Look for a matching Mac crash report in `~/Library/Logs/DiagnosticReports/`.

Review selected files for credentials, authentication tickets, account details, names, chat and personal paths before [sharing a report](Reporting-Bugs). **Never post the whole folder.**

## Clear downloads or reset settings

Quit the game and let any launcher update finish. Open **Settings → Maintenance**. Back up anything you want to keep before confirming.

| Action | What changes |
| --- | --- |
| **Clear Map Cache** | Moves cached maps to the Trash. Maps you keep in `maps/` stay there. |
| **Delete Game Files** | Also moves game archives (`.sd7` and `.sdz`) and the `packages`, `pool` and `rapid` folders to the Trash. Keeps settings, saves, replays and the maps folder. Expect downloads next time. |
| **Reset Settings…** | Choose groups, then **Reset Selected**. Keeps saves, replays and downloaded content. |

**Launcher** resets startup notices, Steam and update preferences. **Game** resets the engine, graphics, input, map limits, start messages and in-game interface. **Chobby Lobby** clears saved sign-in along with lobby preferences. **Telemetry** restores [reporting defaults](Telemetry), including automatic crash and error reports on in releases since 202612.26.0.

## Back up or move to another Mac

Quit Zero-K completely and copy the data folder to a private backup. On the new Mac, [install the app separately](Installation). With the app closed, back up any existing destination folder before copying your data into place. Keep the original until you’ve opened the app and checked your settings, downloads, saves and replays.

Leave personal files outside `Zero-K.app`. For the old portable development layout, use [migration notes](Development-Migration).

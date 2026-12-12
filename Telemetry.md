In a released app, **automatic crash reports start on**. Automatic error reports and all optional attachments start off. ZkMacOS uses Sentry for technical reports to fix bugs and crashes. It doesn’t collect routine usage analytics.

## Reporting controls

Open **Settings → Telemetry** in the Mac launcher. The game and launcher share these preferences. Updates keep your choices.

| If you want to… | What to change |
| --- | --- |
| Review crashes before sending | Turn off **Automatically report crashes**. For a qualifying crash, choose **Review Report** or **Don’t Send**. macOS may write the report late, so you might see the prompt next launch. |
| Send recognized errors even if the game keeps running | Turn on **Automatically report errors**. This is independent of the crash setting. |
| Stop all Sentry requests and crash prompts | Quit the game, enable **Completely disable telemetry** under **Privacy**, then fully quit and reopen the app. You can still report on GitHub yourself. |

**Completely disable telemetry** starts off. While on, it blocks both kinds of automatic report and manual Sentry uploads. It doesn’t erase your other choices. When turning it off, quit the game first, review the automatic switches and attachments again, then restart the app. [Resetting Telemetry](User-Data#clear-downloads-or-reset-settings) restores the release defaults, including automatic crash reporting.

Ordinary development builds save preferences locally and never send reports to Sentry or prompt about crashes. These settings don’t control game connections, downloads, update checks or what you post on GitHub.

## Optional attachments

Each switch under **Optional Game Attachments** starts off. Automatic reports use your saved choices without another review. Manual reports and crash prompts start with those choices. A change for one report doesn’t change your defaults. Launcher crashes exclude game attachments.

| Switch | What it can add |
| --- | --- |
| **Include replay and game timestamp** | Match details and the corresponding replay if available. The engine normally finishes saving at game exit, so a hard crash can leave no replay. |
| **Include full logs** | Complete available snapshots of `infolog.txt`, `log/launcher.log` and `log/engine-launch.log`. Oversized logs are omitted instead of truncated. |
| **Include screenshot** | A request for a current engine screenshot for a live report. After a crash only an existing image in the relevant time window can be used. Check the capture time. |
| **Include configuration data** | Filtered engine settings and lobby preferences. The export removes sensitive keys such as account, credential, user, chat and path fields. It doesn’t attach the raw saved login file. |

**Files can reveal names, chat, map markings and game activity.** Filtering doesn’t guarantee anonymity. Inspect files before sending manually. Leave a switch off if you wouldn’t want that file sent automatically.

Limits are 20 MB per file and 50 MB total. Missing, oversized or unmatched files can be omitted. The launcher snapshots available previous-run logs before they’re overwritten. It can’t recover a missing file or take a fresh screenshot after a crash. A busy game can miss a capture request.

## Report a bug manually

1. Click **Settings → Telemetry → Report a Bug…**. To skip Sentry, choose **Open GitHub Only** and go to step 4. That’s also the route available in development builds or with telemetry disabled.
2. Choose files for this report and select **Review Upload & Open Issue**. Check the filenames, sizes and omissions. **Inspect Files…** opens temporary copies. Editing those copies won’t change the prepared upload. Cancel and start again to change your selection.
3. Choose **Upload** if you agree. The app opens GitHub and tries to prefill build information and, on success, the Sentry event ID. If the upload fails or hits a limit, treat delivery as unconfirmed.
4. Check the public issue before submitting. Fill in [your environment, description and steps](Reporting-Bugs#what-to-include). Use the linked outline if GitHub doesn’t show the expected form. You submit the issue yourself.

Uploading sends files to the maintainer’s private Sentry project even if you never submit the issue. Opening GitHub can pass details in the form URL. Anything you post or attach directly to a public issue is public.

## Data and attribution

A technical event can include the macOS version, architecture, app and engine versions, source revisions for the app, engine, lobby and helper, the detected game version, time and technical crash or error details. Some stack frames may lack function names. The base event excludes your account name, email, a persistent machine identifier, raw Apple crash report, chat and full logs.

With replay and timestamp selected, the reporter can include the game ID, map, game or mod name and version, last observed frame and estimated game time. A game ID can link the match to public player information. While telemetry is enabled, the game writes local context about once a second. The launcher checks that the match started before the incident and the observation is within 15 seconds of it. The estimate can differ from the frame that failed. A recognized error’s logged frame may also be included.

The event uses `0.0.0.0` to prevent automatic location enrichment. **Sentry still receives the connection’s IP address.** Optional files and public issue details can identify you.

The launcher looks for the first relevant crash frame pointing to identifiable Mac bridge code, the launcher or bundled graphics libraries. It recognizes specific launcher, graphics and Mac widget errors. General gameplay, engine and network errors, unrelated Lua failures and expected fallbacks such as unsupported HDR are outside that filter. Classification can miss problems or misattribute them. Manual submissions don’t need to pass it.

The launcher needs to stay open or run again to process reports. It ignores crash reports older than seven days, filters duplicates and allows up to ten upload attempts per day, including failed attempts. **A bug can still occur without a report.** [Tell us what happened](Reporting-Bugs) even if you never saw a prompt.

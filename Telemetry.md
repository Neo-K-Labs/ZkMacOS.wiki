Open **Settings → Telemetry** in the launcher. This guide covers [202612.26.0](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202612.26.0) and later. For the full list of what’s sent, see the [telemetry guide](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/TELEMETRY.md).

## Reporting controls

On verified public release builds, automatic crash and error reports default to on. Saved choices take priority. Optional files default to off. Low Data Mode pauses telemetry until the connection is unrestricted.

To stop all Sentry collection, quit the game and turn on **Completely disable telemetry**. This clears pending reports but can’t retract data already sent. The individual crash and error switches don’t turn off usage or performance reporting. Development builds don’t send telemetry.

## Optional attachments

Reports can include a replay, logs, a screenshot or filtered configuration. These files can contain names, chat or paths. Review the files before submitting a manual report. Limits are 20 MB per file and 35 MB total.

| Switch | What it can add |
| --- | --- |
| **Include replay and game timestamp** | Match details and the corresponding replay if available. The engine normally finishes saving at game exit, so a hard crash can leave no replay. |
| **Include full logs** | Complete available snapshots of `infolog.txt`, `log/launcher.log` and `log/engine-launch.log`. Oversized logs are omitted instead of truncated. |
| **Include screenshot** | A request for a current engine screenshot for a live report. After a crash only an existing image in the relevant time window can be used. Check the capture time. |
| **Include configuration data** | Filtered engine settings and lobby preferences. The export removes sensitive keys such as account, credential, user, chat and path fields. It doesn’t attach the raw saved login file. |

**Files can reveal names, chat, map markings and game activity.** Filtering doesn’t guarantee anonymity. Inspect files before sending manually. Leave a switch off if you wouldn’t want that file sent automatically.

## Report a bug manually

In **Settings → Telemetry**, choose **Report a Bug**, describe what happened and review any attachments you select. The launcher sends the feedback and a linked technical report to Sentry. A reference means the report was queued, not necessarily delivered.

To report without sending anything to Sentry, [open a GitHub issue](Reporting-Bugs). GitHub issues are public; remove private information before posting.


## Data and attribution

Usage sessions use a random installation ID, not your Steam or Zero-K account. Performance events measure launcher operations such as startup and Chobby load. The latest stable release can report a confirmed engine or Chobby version block without attachments. Technical reports include version and hardware information. Sentry receives the connection IP. See [what the launcher sends](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/TELEMETRY.md#what-the-launcher-sends) for details.

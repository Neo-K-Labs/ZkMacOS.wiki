Report Mac port problems in **[ZkMacOS issues](https://github.com/Neo-K-Labs/ZkMacOS/issues)**. Please don’t send them to the official Zero-K developers. If you’re unsure whether it’s a bug, [ask on Discord](Getting-Help).

## Before opening an issue

1. Save the [logs](User-Data#collect-logs) and a screenshot before another launch changes the evidence.
2. Search the [issue tracker](https://github.com/Neo-K-Labs/ZkMacOS/issues) and [known issues](Known-Issues). If someone reported the same problem, add any new details there.
3. Try the relevant [troubleshooting steps](Troubleshooting). Note what changed. For an intermittent problem, estimate how often it happens.

## What to include

[Open a new issue](https://github.com/Neo-K-Labs/ZkMacOS/issues/new) or [start from the launcher](Telemetry#report-a-bug-manually). Check what GitHub filled in. If the form is missing or blank, copy the outline below and fill in what you know.

```text
Summary

Environment
- App version and build, DMG / Homebrew / source
- Mac model, chip, memory and macOS version
- Display, resolution, scaling and window mode

Description
- What I expected
- What happened, how often and when it started

Steps to reproduce
1.
2.
3.

Screenshots & Files
- Relevant logs, crash report, recording or confirmed Sentry event ID

Workarounds and comparisons
- What I tried and what changed
```

Include the environment, description and steps even if you can’t reproduce it every time. For a source build, add the central commit and relevant fork revisions. For a build failure, include the first actual error and the [failing stage’s log](Development-Build-and-Test#build-failures).

## Find version information

Open **Settings → About → Version** in the launcher for the app, Chobby, engine and supported Zero-K game versions. For a mismatch, include the launcher message, required version if shown and engine version in `infolog.txt`.

If the launcher won’t open, run these commands in Terminal. Adjust the app path if needed. They print the release, build number and macOS details.

```sh
defaults read /Applications/Zero-K.app/Contents/Info CFBundleShortVersionString
defaults read /Applications/Zero-K.app/Contents/Info CFBundleVersion
sw_vers
```

## Share useful evidence

- **Graphics** — Include the preset, Retina mode, FPS limit, MetalFX, HDR, GPU sharing, DisplayLink and Notchful Fullscreen choices. A short recording helps with stutter, scaling, missing panels and color or orientation problems.
- **Multiplayer** — Include game version, map, match or replay details and when the problem began. Say whether you joined live, caught up, reconnected or watched a replay. For a sync problem, describe when play diverged.
- **Privacy** — GitHub issues are public. Remove passwords, login tickets, personal details and private keys. Don’t post a whole profile or share a private replay without permission. If redaction would hide the problem, ask the maintainer about a private handoff.

## Optional Sentry reports

A [manual Sentry upload](Telemetry#report-a-bug-manually) can give maintainers private diagnostic files. You can also file directly on GitHub without uploading anything to Sentry. Either way, explain how to trigger the problem. Reports can miss bugs and don’t establish a cause.

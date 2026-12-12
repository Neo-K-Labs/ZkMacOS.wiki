Updating replaces the app. Your [settings, saves, replays and downloads](User-Data) live separately. If the launcher says **Update ZkMacOS to play**, start with the in-app check.

## In-app updates

1. In the launcher, open **Settings → General → Updates**. Your installed version appears there.
2. Click **Check for Updates…**. If there’s an update, follow the prompts. If you’re in a match, finish it and quit Zero-K normally. The updater waits for the game and its helper to exit before installing and reopening the app.
3. Check the version again. A new release can show the [startup warning](Configuration-Game-and-Interface#first-launch-warning) again. If the latest version still won’t let you play, [check the launcher message](Troubleshooting#play-is-unavailable).

**Install updates automatically** starts on in releases. The launcher checks at startup and normally schedules checks hourly while open. After a version mismatch or an unavailable lobby check, it retries compatibility every 30 minutes while open and can also look for an app update if automatic checks are enabled.

Sparkle handles updates for both installation methods. It can download a smaller patch when one fits your build or use the full DMG. You don’t need to install a `.delta` file yourself.

## Replace the app manually

If you installed from a DMG and the updater isn’t working, quit the game and launcher completely. Follow [the DMG instructions](Installation#download-the-dmg-and-install-the-app) with the newest release. Choose **Replace** when Finder asks about the old app. Leave Application Support alone.

## Optional update through Homebrew

Quit Zero-K and wait for any in-app update to finish. If [Homebrew manages your copy](Installation#optional-homebrew-installation), run

```sh
brew update
brew upgrade --cask smallketchup82/zkmacos/zkmacos
```

The cask declares `auto_updates true`. An in-app update doesn’t update Homebrew’s receipt, so an explicit upgrade may reinstall a version you already have. Check the installed app’s version before switching methods.

## Uninstall

Quit Zero-K. For a manual install, move **Zero-K.app** from Applications to the Trash. For a Homebrew install, run

```sh
brew uninstall --cask smallketchup82/zkmacos/zkmacos
```

Both methods leave your [game data](User-Data#location-and-contents) in place. Keep it if you might play again. Removing the folder also removes your local saves, replays, downloads and settings. [Back it up](User-Data#back-up-or-move-to-another-mac) first.

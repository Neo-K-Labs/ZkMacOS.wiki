The player download contains **one self-contained `Zero-K.app`** for Apple Silicon and macOS 26 or newer. To test the installer layout, build a DMG locally. For a signed update feed or a GitHub release, use [the release procedure](Development-Releases).

## Inspect the app

After [building and auditing](Development-Build-and-Test), inspect `dist/Zero-K.app/Contents/`.

| Location | What belongs there |
| --- | --- |
| `MacOS/` | Native launcher `Zero-K` and ARM64 engine `spring` |
| `Resources/client/` | `Zero-K-Helper`, the self-contained .NET publish and Steam API library |
| `Resources/data/` and `Resources/defaults/` | Bundled lobby and widget resources, AI, clean defaults to seed missing player files |
| `Frameworks/` | Relocated native dependencies and the intact Sparkle framework |
| `Resources/licenses/` | [Original and third-party notices](Licensing-and-Credits) |
| `Resources/` | `sources.lock.json`, `assets.lock.json`, `port-build.json`, `client-build.json` and `native-dependencies.json` |

The app supplies fonts and its Metal 4 graphics stack. Players don’t need Mono, an installed .NET runtime, Rosetta or a developer machine. Homebrew is optional. Steam login uses the separately installed Mac Steam client. Account and offline play don’t require Steam.

Keep personal settings, downloaded game content, maps, credentials, logs, worktrees and caches outside the bundle. The launcher seeds missing defaults into [Application Support](User-Data), preserving saved choices. Test both a fresh profile and an upgrade.

## Create and inspect the disk image

Start with a complete `dist/Zero-K.app`. Choose one command. Both audit the app and generate installer artwork with `app/dmg-background.swift`. Neither recompiles the engine.

```sh
./scripts/build-dmg.sh
```

The interactive path needs a logged-in desktop and Finder automation permission. It applies `patches/create-dmg-finder-timing.patch` to a temporary copy of create-dmg (tested with 1.3.0). This lets Finder finish saving the view on macOS 27 without changing the installed tool.

```sh
CI=true ./scripts/build-dmg.sh
```

The unattended path uses `dmgbuild==1.6.7` and `app/dmg-settings.py` to write the layout without Finder. It replaces the existing DMG. Both paths produce `dist/Zero-K-macOS-arm64.dmg` and its `.sha256` file.

```sh
(cd dist && shasum -a 256 -c Zero-K-macOS-arm64.dmg.sha256)
```

Expect `OK`, then mount the image read-only and inspect the app, Applications shortcut and install arrow. Test copying, ejecting, launching and moving or renaming the copy. Run [relocation and hardware checks](Development-Validation). Record the hardware and OS. A local audit can’t show that a downloaded copy will launch on another Mac.

## Signing and updates

Packaging relocates native code and applies ad-hoc signatures. It leaves Sparkle’s universal binaries, symlinks and upstream signatures intact. The enclosing app has no Developer ID, notarization or Hardened Runtime Library Validation. The build doesn’t change security settings. See [approval for a trusted copy](Installation#approve-the-downloaded-app-in-macos).

Sparkle uses an independent [Ed25519 key](Development-Releases#signing-configuration). With the public key configured, the app requires a signed `appcast.xml` from the latest GitHub release and verifies the update before extraction. The feed points at versioned assets, so it needs no separate host. It can offer a delta and fall back to the full DMG. Installation and relaunch wait for the helper and engine to exit.

Both [manual and Homebrew installations](Installation) get this updater. See [updating](Updating-and-Uninstalling) for preferences, timing and Homebrew receipts. [Publishing the cask](Development-Releases#homebrew-publication) is a separate step from uploading the app. Publish matching sources, patches, dependency records, instructions and notices with each public build. Pinned inputs don’t guarantee byte-identical disk images.

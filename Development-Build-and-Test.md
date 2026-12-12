Run these commands from the ZkMacOS root after [setting up the toolchain](Development-Setup). For your first build, aim to open the packaged launcher and verify its engine version. You don’t need release credentials.

## Build a local app

Quit any running copy of `dist/Zero-K.app`, then run

```sh
./scripts/build-app.sh
```

The build runs in the current terminal. `--verbose` shows full live output and `--plain` uses ordinary text, as CI and redirected output do. **Engine compilation** follows Ninja’s completed tasks. A long link can leave the count unchanged. A spinner means there’s no measurable count.

| Stages | What to expect |
| --- | --- |
| 1–3 | Prepare [pinned checkouts and assets](Development-Setup#fetch-the-component-repositories), then build or reuse `build/mesa`. |
| 4–5 | Configure `build/engine` with CMake and compile `engine-legacy`, `basecontent`, `CircuitAI` and `C-AIInterface` with Ninja. |
| 6–7 | Mono MSBuild prepares the managed client in `build/client`. `dotnet publish` produces the ARM64 helper in `build/client-arm64`. |
| 8–9 | Package and sign `dist/Zero-K.app`. Audit native code, library references, signatures and the engine sync version. |

Check the final output, then start a new instance when it’s safe to do so.

```sh
dist/Zero-K.app/Contents/MacOS/spring --sync-version
./scripts/run-app.sh
```

Expect `recoil.engine_version` from [your lock file](Development-Setup#which-versions-am-i-building). The wrapper runs `open -n`. A normal packaged launch uses your [player profile](User-Data). For an isolated launch, instead run

```sh
ZKMACOS_DATA_DIR="$PWD/.local/test-profile" dist/Zero-K.app/Contents/MacOS/Zero-K
```

Ordinary builds omit Sentry uploads and skip the release compatibility check by default. Without `SPARKLE_PUBLIC_ED_KEY` they also omit in-app updates. A successful local launch doesn’t exercise all [release behavior](Development-Releases).

## Run the launcher in Xcode

```sh
./scripts/build-app.sh --dev
open app/Launcher/ZkMacOS.xcodeproj
```

Run the launcher in Xcode. It looks for `build/launcher-dev/Zero-K.app` and defaults to `build/launcher-dev/data` for this external payload. Rebuild the payload after engine, helper or lobby changes. If Xcode reports a missing local game, check for `Contents/MacOS/spring` in that app.

## Incremental builds

Ninja rebuilds affected engine sources and relinks. Lobby, helper or packaging changes normally reuse the engine. `BUILD_JOBS` controls parallelism. Defaults are five jobs for the engine and four for the Mesa builds. To force CMake configuration after changing tools, keep the cache and run

```sh
RECONFIGURE_ENGINE=1 ./scripts/build-app.sh
```

The script compares the configured version and a hash of CMake arguments. Mesa separately checks for its EGL library and a fingerprint of the asset lock, build script and sharing patch. Neither check updates an existing fork to a new commit.

## Checks

Run the checks for your change. Use the matching fork revisions and fetch assets first. This loop runs every Lua settings and widget test and stops on the first failure.

```sh
( set -e
  for check in tests/check-*.lua; do luajit "$check"; done
)
```

For a focused run, use `luajit tests/check-settings.lua` or substitute `check-display-sync.lua`, `check-display-link-settings.lua`, `check-trackpad-settings.lua`, `check-macos-announcement.lua`, `check-report-context.lua` or `check-reporting-settings.lua`. See [MetalFX](Development-Rendering-MetalFX#automated-checks), [HDR](Development-Rendering-HDR#checks) and [fullscreen validation](Development-Validation) for native probes.

### Packaging and release logic

```sh
uv run --python python3 tests/check-cask.py
uv run --python python3 tests/check-release-version.py
uv run --no-project --python python3 --with cryptography==46.0.3 python tests/check-appcast.py
UV_CACHE_DIR="$PWD/build/uv-cache" uv run --no-project --python python3 \
  --with rich==14.2.0 --with cryptography==46.0.3 python tests/check-local-release.py
```

The appcast tests need Sparkle’s cached `sign_update` and use disposable keys. The local release tests exercise preflight and draft logic without publishing.

The reporting tests also depend on the Chobby pin. On [stable 202611.30.4](Development-Setup#which-versions-am-i-building), the lobby widget requests an engine screenshot. On the main revision shown there, it captures the lobby after Chili draws, using `gl.SaveImage` in `DrawScreen`. Running the revised Lua test against the old checkout can give a misleading failure.

### Launcher and updater

#### Developer settings

Available in [source from 344c149](https://github.com/Neo-K-Labs/ZkMacOS/commit/344c149c54d93430c5ebd0b764a8d5acf6a71ed3). Older binaries, including 202612.12.0, predate these controls.

1. Open **Settings → About** in the launcher. With no text field active, tap **D** three times within one second, then press **Return** within the next second. Use separate presses without modifiers.
2. Open **General** and scroll below **Updates** to **Developer**. Repeat the sequence in About to hide the section. Visibility and channel survive restarts. Hiding the section leaves both controls unchanged.
3. To check a candidate in a signed build, select **Pre-release** and use **Check for Updates…**. About displays the channel even if the section is hidden. Wait for an active Sparkle session to finish before switching back to **Stable**. Switching back never forces a downgrade.

**Skip version checks for the next game launch** is for troubleshooting. It clears after a successful game start or launcher quit. Check the warning by Play. An unchecked game may be incompatible with multiplayer. The launcher checks again after the game exits. A valid `COMPAT_CHECK=true` or `COMPAT_CHECK=false` overrides the toggle. Other values fall through to the toggle and then the build default. Release builds check by default. Development builds skip by default, so use `COMPAT_CHECK=true` to exercise the gate.

#### Signed channel checks

Stable uses only the [latest signed feed](https://github.com/Neo-K-Labs/ZkMacOS/releases/latest/download/appcast.xml). [Pre-release discovery](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/app/Launcher/ZkMacOS/UpdateChannel.swift) examines one page of 30 public GitHub releases and at most four recently published candidates with an uploaded appcast and DMG. The tagged feed must have a verified build number higher than both Stable and the installed build. Sparkle independently verifies the selected feed and update. Keep each tagged appcast, DMG and referenced delta together.

Missing or invalid discovery data falls back to Stable. Sparkle needs a synchronous feed URL, so the launcher compares feeds ahead of scheduled checks. If the Mac wakes too late for a fresh comparison, use **Check for Updates…** to retry. For a smoke test, use an isolated app and profile with automatic updates off. Compare the offers on both channels without installing.

#### Regression tests

Use the same sources and build conditions as [the release checks](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/scripts/create-release.py). Compiling `app/main.swift` alone misses the graphical launcher and compatibility logic.

```sh
mkdir -p build/swift-cache
launcher=app/Launcher/ZkMacOS
swiftc -D UPDATE_CHECK_TESTS -D ZKMACOS_PACKAGED -D ZKMACOS_RELEASE \
  -framework AppKit -F .cache/sparkle-2.10.1 -framework Sparkle \
  -Xlinker -rpath -Xlinker "$PWD/.cache/sparkle-2.10.1" \
  "$launcher/GameFiles.swift" "$launcher/GraphicalLauncher.swift" \
  "$launcher/DeveloperShortcut.swift" "$launcher/UpdateChannel.swift" \
  "$launcher/ZeroKCompatibility.swift" "$launcher/CrashReporting.swift" \
  app/main.swift tests/check-updates.swift -o build/check-updates
build/check-updates
```

For reporting changes, check both compile-time variants. The release script runs these alongside the updater test.

```sh
( set -e
  for kind in development release; do
    set --
    if [ "$kind" = release ]; then set -- -D ZKMACOS_RELEASE_REPORTING; fi
    swiftc -module-cache-path build/swift-cache -D CRASH_REPORT_TESTS "$@" \
      -framework AppKit -F .cache/sparkle-2.10.1 -framework Sparkle \
      -Xlinker -rpath -Xlinker "$PWD/.cache/sparkle-2.10.1" \
      app/main.swift app/Launcher/ZkMacOS/GameFiles.swift \
      app/Launcher/ZkMacOS/CrashReporting.swift tests/check-crash-reporting.swift \
      -o "build/check-reporting-$kind"
    "build/check-reporting-$kind"
  done
)
```

To check the native application menu separately, run

```sh
clang++ -std=c++17 -fblocks -framework AppKit -I external/recoil/rts \
  $(sdl2-config --cflags) tests/check-update-menu.mm \
  external/recoil/rts/System/Platform/Mac/WindowManagerHelper.cpp \
  $(sdl2-config --libs) -o build/check-update-menu
build/check-update-menu
```

### Audit and smoke tests

```sh
uv run --python python3 scripts/audit-app.py
uv run --python python3 scripts/smoke-app.py --seconds 90
uv run --python python3 scripts/smoke-download.py
```

- Read the JSON audit and check the exit status. It compares the actual `spring --sync-version` with the central pin.
- The relocation test rebuilds and moves the app, links existing content into test data and runs a bounded AI skirmish with an 8 GiB engine memory limit. Have **Fairyland 1.31** and the game in `tests/novice-skirmish.tdf` available. [Versions differ by checkout](Development-Setup#which-versions-am-i-building). Inspect `.local/relocation-test/report.json` for bundle writes, host libraries, AI and VSync.
- The download test asks the packaged helper for a real map using a stand-in engine and a separate profile. Inspect `.local/download-test/report.json` and `helper.log`. It needs network access.

For rendering changes, also compare Medium and High water reflections and refraction, all Retina modes, gestures and resizing. Keep private data, downloads, external checkouts and compiled apps out of commits. See [migration](Development-Migration) for the historical layout.

## Build failures

Start with `build/logs/build.log` and `build/logs/build-result.json`. A checkout lock prevents overlapping build and release pipelines. Let the active run finish. If packaging reports the app is running, close that copy.

| First failing stage | What to inspect |
| --- | --- |
| Mesa | `build/logs/mesa.log`, Homebrew `pkg-config`, pinned archive and patch checksums. |
| Configure or compile | `engine-configure.log` and `engine-build.log` in `build/logs/`. Check GCC 16, the SDK and [local fork revisions](Development-Setup#which-versions-am-i-building). |
| Client or helper | `build/logs/client-build.log`, `build/launcher-build.log` for Mono and `build/logs/helper-build.log` for .NET. [Check SDK selection](Development-Setup#install-the-tooling) from the repository root. |
| Package or audit | `build/logs/package.log` and `build/logs/app-audit.json`. Check missing tools, library paths, signatures and sync version. After a pin change, confirm the actual checkout and reconfigure. |

Save the first error and the stage log for [a report](Reporting-Bugs). If Zero-K requires a different simulation, follow [engine updates](Development-Engine-Updates) before changing the version.

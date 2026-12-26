Build on an **Apple Silicon Mac with macOS 26 or newer**. KosmicKrisp needs Metal 4. If you only want to play, [install the app](Installation) and skip this toolchain.

## Install the tooling

1. Install Xcode with a macOS 26 or newer SDK. Open it once to finish setup. `xcode-select --install` supplies missing command-line tools, but packaging also calls Xcode’s `actool`.
2. Install [Homebrew](https://brew.sh/). For the legacy Mono build step, install Rosetta if it’s missing. This command accepts Apple’s license, so review the terms first.

   ```sh
   softwareupdate --install-rosetta --agree-to-license
   ```

3. Clone the [build repository](https://github.com/Neo-K-Labs/ZkMacOS) and install its [Brewfile](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/Brewfile).

   ```sh
   git clone https://github.com/Neo-K-Labs/ZkMacOS.git
   cd ZkMacOS
   brew bundle --file=Brewfile --no-upgrade
   export PATH="/Library/Frameworks/Mono.framework/Commands:$PATH"
   ```

4. Check the tools from the repository root so `dotnet` reads [global.json](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/global.json).

   ```sh
   xcrun --show-sdk-version
   xcrun --find actool
   xcrun --find swiftc
   dotnet --list-sdks
   dotnet --version
   msbuild -version
   brew --prefix gcc
   "$(brew --prefix gcc)/bin/g++-16" --version
   uv --version
   gh --version
   ```

| If this fails | Why the build needs it |
| --- | --- |
| SDK, Swift or `actool` | Check the active developer directory with `xcode-select -p`. Apple’s tools compile the launcher, graphics bridge and asset catalog. |
| `g++-16` | The engine configuration asks specifically for Homebrew GCC 16 and G++ 16. Check both executables under the formula prefix. |
| `msbuild` | Mono builds the legacy managed client before the ARM64 publish step. Keep the exported path in your development shell. Use Homebrew’s `pkg-config` for native libraries. |
| `dotnet --version` | The SDK selection starts at 10.0.403 with `latestPatch` in that feature band. Install a matching SDK if Homebrew supplied a different band. The published helper brings its own runtime. |
| `uv` or `gh` | Python build scripts run through uv. GitHub CLI authentication is needed for the [release workflow](Development-Releases). |

## Fetch the component repositories

See [Internals](Internals) for how these components work together and [where to make a change](Internals#where-to-make-a-change).

The [build](Development-Build-and-Test) runs both steps automatically. To inspect the code or run settings tests first, use

```sh
UV_CACHE_DIR="$PWD/build/uv-cache" uv run --no-project --python python3 python scripts/fetch-sources.py
UV_CACHE_DIR="$PWD/build/uv-cache" uv run --no-project --python python3 python scripts/fetch-assets.py
```

| Checkout | Where to make a change | Maintained branch at the main revision below |
| --- | --- | --- |
| [ZkMacOS](https://github.com/Neo-K-Labs/ZkMacOS) | Swift launcher in `app/Launcher/ZkMacOS`, bootstrap, defaults, packaging, audits and tests | `main` |
| [RecoilEngine](https://github.com/Neo-K-Labs/RecoilEngine) in `external/recoil` | Simulation, native menus, input, rendering and window behavior | `macos/2026.11.08` |
| [Chobby](https://github.com/Neo-K-Labs/Chobby) in `external/chobby` | Lobby in `LuaMenu` and bundled game widgets in `macos/game-data/LuaUI/Widgets` | `macos-port` |
| [Zero-K-Infrastructure](https://github.com/Neo-K-Labs/Zero-K-Infrastructure) in `external/infrastructure` | ARM64 helper, Steam integration and downloads | `macos-port` |
| [CircuitAI](https://github.com/Neo-K-Labs/CircuitAI) in `external/recoil/AI/Skirmish/CircuitAI` | AI and ARM64 AngelScript support | `codex/macos-arm64` |

The central repository ignores these independent checkouts. A fresh clone checks out the recorded revision, often in detached HEAD state. [Create a branch before editing](Contributing#develop-and-verify). Fetching again preserves the existing top-level checkout, warns about a different revision and runs recursive submodule sync and update. Check for work inside submodules first.

## Which versions am I building?

| Component | [Stable 202612.26.1 · 6716cd1](https://github.com/Neo-K-Labs/ZkMacOS/blob/202612.26.1/sources.lock.json) | [Main snapshot · ec2a99c](https://github.com/Neo-K-Labs/ZkMacOS/blob/ec2a99c38b6d7e5a158a61b3a9da40cb56ea54f4/sources.lock.json) |
| --- | --- | --- |
| Recoil sync version and fork commit | `2026.11.08` · `c17863e` | Same |
| Chobby upstream version and fork commit | `v1.14.12.1` · `31682c7` | Same |
| Offline game baseline | `Zero-K v1.14.12.5` | Same |
| CircuitAI gitlink | `42820ed` | Same |
| Infrastructure | `ebc4ab9` | Same |
| Mesa | `26.3.0` | Same |

The game pin is an offline baseline, not an online launch requirement in 202612.23.0 or later. Chobby downloads the version each battle asks for. These pins alone can’t tell you the [current lobby requirements](Development-Engine-Updates#how-the-launcher-checks-compatibility).

[`sources.lock.json`](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/sources.lock.json) selects full commits. Branch names tell contributors where work belongs. Recoil’s `.gitmodules` sets the CircuitAI URL and its gitlink selects the commit. [`assets.lock.json`](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/assets.lock.json) records archives, checksums and the Mesa patch. Both snapshots use libclc 22.1.8.3, Steamworks.NET 2025.164.1 and Sparkle 2.10.1.

To check what you actually have, compare these results with your checkout’s lock file. The release preflight also requires clean files and matching, initialized submodules by the end of the build.

```sh
git rev-parse HEAD
for component in recoil chobby infrastructure; do
  git -C "external/$component" rev-parse HEAD
  git -C "external/$component" status --short
done
git -C external/recoil submodule status --recursive
```

For a release-tag merge, see [engine updates](Development-Engine-Updates). For everyday changes, continue to [build and test](Development-Build-and-Test).

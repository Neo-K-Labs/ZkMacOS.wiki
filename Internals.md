Zero-K is the strategy game. **ZkMacOS is the port that gets it running on Apple Silicon.** It packages a native launcher, the Recoil engine and Chobby lobby, a helper and the graphics stack. The game and maps arrive separately. If the lobby opens but you can’t join a battle, start with the handoff between the lobby and engine. If Play never becomes available, start in Swift.

The launcher and engine walkthrough uses [main at `071f78d`](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/sources.lock.json). The download section also covers the newer helper shipped in [stable `202612.12.1`](https://github.com/Neo-K-Labs/ZkMacOS/blob/202612.12.1/sources.lock.json). Both use Recoil `2026.11.08` and support `Zero-K v1.14.12.5`. Check the [version table](Development-Setup#which-versions-am-i-building) before comparing a player report with these sources.

[Processes](#what-runs-where) · [Play](#from-play-to-a-match) · [Data and downloads](#where-the-files-go) · [Graphics](#from-opengl-to-the-display) · [Updates](#how-the-pieces-ship) · [Reporting](#what-leaves-the-mac) · [Source map](#where-to-make-a-change)

## What runs where

```mermaid
flowchart TD
    A["Swift launcher"] -->|starts| H["C# helper · ARM64"]
    H -->|starts spring| E["Recoil process · C++"]
    E -->|runs menu| L["Chobby · LuaMenu"]
    E -->|runs match| G["Zero-K and LuaUI"]
    E -->|loads optional bot| B["CircuitAI · native library"]
    L <-->|local TCP| H
    L <-->|online| S["Zero-K lobby service"]
    H <-->|optional| T["Steam client"]
```

- **ZkMacOS** owns the Swift window, preferences, process lifetime and update UI. It also builds the app. The executable named `spring` inside it is the Mac fork of **Recoil**. Recoil runs the simulation, handles input, hosts Lua and draws frames.
- **Chobby** runs as the engine’s Lua menu. Its repository also supplies Mac-specific widgets that run during a match. The [client packaging script](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-client.sh) puts the menu in `games/Chobby-macos.sdz` and copies `macos/game-data` separately. That split explains why changing a lobby control can leave the in-game control untouched.
- **Zero-K-Infrastructure** supplies the [self-contained .NET helper](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/ChobbyLauncher/ChobbyLauncher.Mac.csproj). It starts the engine and stays available for downloads and optional Steam integration. The Zero-K lobby server is a separate online service.
- **CircuitAI** runs through Recoil’s skirmish AI interface. The [packager](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-app.py#L58-L73) combines the native library with common and difficulty-specific profiles from Chobby. Check the selected profile before changing the bot’s decision code.

## From Play to a match

The normal release path has two separate checks. The launcher asks whether this **build** is current enough. Later, Chobby needs the **actual files** for the chosen battle.

```mermaid
sequenceDiagram
    participant A as Launcher
    participant S as Lobby and Rapid
    participant H as Helper
    participant R as Recoil
    A->>A: Read version pins
    A->>S: Check versions
    S-->>A: Welcome and metadata
    alt Cannot verify or behind
        A->>A: Keep Play disabled
    else Compatible
        A->>A: Prepare data
        A->>H: Start Zero-K-Helper
        H->>H: Open listener
        H->>R: Start bundled menu
        R->>H: Chobby connects locally
    end
```

1. **Check at startup.** [ZeroKCompatibility.swift](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/ZeroKCompatibility.swift#L39-L116) reads requirements from the lobby’s `Welcome` and concurrently asks Rapid, the package catalog, about `zk` and `zkmenu`. Engine and supported game versions must meet the lobby minimums. A known newer stable game can also block Play. For Chobby the comparison uses its **upstream base**, with a [GitHub ancestry check](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/ZeroKCompatibility.swift#L139-L173) if Rapid cannot settle the comparison from revisions or version names.
2. **Handle partial results.** A missing optional lookup alone leaves that check unknown. A failed Welcome prevents verification. A confirmed mismatch tells you which component is behind. [The launcher](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GraphicalLauncher.swift#L261-L373) can reuse a successful check for less than 30 seconds when Play is pressed. Ordinary development builds skip the check by default. See [engine updates](Development-Engine-Updates#how-the-launcher-checks-compatibility) to exercise it locally.
3. **Start the child processes.** Swift prepares the data directory and passes paths and options through the environment. [MacProgram.cs](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/ChobbyLauncher/MacProgram.cs) enters the helper’s bundled mode. [Chobbyla.cs](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/ChobbyLauncher/Chobbyla.cs) selects the supplied engine and menu, skipping the generic updater. It writes `chobby_wrapper_port.txt` and starts `spring --menu "Chobby macos-source"` with explicit write and configuration paths. [Chobby’s loopback widget](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/LuaMenu/widgets/zk_loopback.lua#L552-L567) reads the port and connects to localhost.
4. **Enter a battle.** For example, the [multiplayer start path](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/libs/liblobby/lobby/lobby.lua#L270-L316) checks for game and map archives and considers the requested engine. On the reload path, Lua builds a start script and calls `Spring.Reload`. A [skirmish script](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/libs/liblobby/lobby/interface_skirmish.lua#L255-L294) includes local team definitions. Recoil takes over simulation. In [`CGame::SimFrame`](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Game/Game.cpp#L1765-L1791) the engine advances the synchronized game state. It can draw multiple images between simulation steps, so display FPS and simulation progress measure different things. A successful Welcome cannot establish whether the map is installed or two clients will stay in sync.

**Direct launch and Steam.** If Swift cannot start the helper process, [GameFiles.start](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GameFiles.swift#L96-L139) tries the engine directly with the bundled menu. A later helper exit does not trigger this fallback.

If Steam login is off, the helper can still run, serve downloads and launch Recoil. With Steam login enabled, Swift can start Steam. The helper calls Steamworks and the [local listener](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/ChobbyLauncher/ChobbylaLocalListener.cs#L901-L919) can send a ticket to [Chobby’s Steam handler](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/LuaMenu/widgets/api_steam_handler.lua#L83-L118). Keep tickets out of bug reports.

## Where the files go

Treat `Zero-K.app/Contents/Resources` as shipped input. [GameFiles.prepare](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GameFiles.swift#L12-L60) seeds missing files from `defaults`. An existing settings file survives a new bundle, so test a changed default with both a fresh directory and an existing one. `ZKMACOS_DATA_DIR` can isolate a test run.

The normal writable root is `~/Library/Application Support/Zero-K`. Swift passes the root and bundled `Resources/data` to the helper. [SpringPaths](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/Shared/PlasmaShared/SpringPaths.cs) sets the engine’s search path (`SPRING_DATADIR`) and writable root (`SPRING_WRITEDIR`). `springsettings.cfg` carries shared engine settings, while `LuaMenu/Config/IGL_data.lua` and `LuaUI/Config/ZK_data.lua` hold lobby and game UI preferences respectively. See [user data](User-Data) for saves, logs and cache locations.

### Follow a missing map

[Chobby’s download queue](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/LuaMenu/widgets/api_download_handler.lua) asks `WG.WrapperLoopback.DownloadFile` when available. The helper’s [Plasma downloader](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/Shared/PlasmaDownloader/PlasmaDownloader.cs#L148-L188) routes game requests to Rapid and maps to an archive download. If the wrapper API is absent at dispatch, Lua calls Recoil’s `VFS.DownloadArchive` instead.

There’s a second fallback **inside the helper**. With the fast CDN enabled, the [map downloader](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/Shared/PlasmaDownloader/Torrents/TorrentDownloader.cs#L119-L142) tries candidate filenames and validates the result against torrent metadata. [WebFileDownload](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/Shared/PlasmaDownloader/WebFileDownload.cs#L103-L178) falls back to the official source when preferred attempts fail. Eligible replays have their own validation. A CDN miss alone needn’t fail the download.

The helper stores downloaded maps under `cache/downloaded-maps/maps`. After completion Lua can rescan the virtual file system (VFS) to make the archive visible. Chobby also asks [Recoil’s cache code](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Lua/LuaVFSDownload.cpp#L29-L145) to trim downloads according to streaming, size and age settings. For a map that downloads but disappears, check archive discovery and retention as well as the transfer itself.

### Follow a missing game version

Since 202612.12.1, [the helper](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/ebc4ab9f44ed6b6633a28fc620a669fb31d45bd3/Shared/PlasmaDownloader/Packages/PackageDownload.cs) can fetch a complete Zero-K game archive from ZkLib. Rapid still chooses the exact package and resolves its dependencies. [The mirror installer](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/ebc4ab9f44ed6b6633a28fc620a669fb31d45bd3/Shared/PlasmaDownloader/Packages/GameMirror.cs) matches the package hash, checks the download’s SHA-256 and verifies the extracted files against the Rapid manifest before making the archive available. The mirror checksum checks the transfer; it is not an upstream signature.

If the mirror is off, misses the package or fails validation, the helper continues through Rapid. It also prefers Rapid when at least 25% of the game data is already cached. Downloads that explicitly require tag-named output stay on Rapid.

Upgrade to [202612.18.0](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202612.18.0) or newer if ZkLib downloads stopped working after the mirror moved. Older releases can fall back to Zero-K’s usual download sources.

## From OpenGL to the display

There are two questions here. How does the Mac execute a draw call? Once the image exists, how does it get into a window?

### Translating draw calls

```mermaid
flowchart TD
    A["Recoil and Lua drawing · OpenGL"] --> B["Mesa Zink · OpenGL driver"]
    B -->|Vulkan commands| C["KosmicKrisp · Vulkan driver"]
    C -->|Metal commands| D["Apple GPU · hardware"]
    D -->|renders into| E["Offscreen color image"]
    E --> F["Mac presentation bridge"]
```

[Recoil’s global renderer](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GlobalRendering.cpp#L837-L895) delegates the Mac swap to `MacEGLBridge::SwapWindow`. During initialization, the [bridge](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L1001-L1047) creates an OpenGL (GL) context using Mesa’s EGL interface. Recoil draws offscreen using an EGL pixel buffer surface (pbuffer) and framebuffer attachments. The [bundled drivers](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-mesa.sh) translate OpenGL through Zink to Vulkan, then through KosmicKrisp to Metal. SDL supplies the window and access to its Metal layer. Reaching Metal through a driver still leaves the job of presenting the image.

### Composing the world and UI

In [Game.cpp](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Game/Game.cpp#L1560-L1603), follow `BeginScene`, the world draw, screen effects, then `BeginUI` and the HUD. In UI-only Retina mode on a high-density display, the world is drawn at logical resolution. [BeginUI](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L967-L989) scales world color to the display’s physical pixel dimensions **before** drawing sharp interface elements. Depth and stencil use nearest-neighbor copies. Full Retina draws the world at that higher resolution too.

The optional **MetalFX spatial upscale** must give its result back to GL in the **same frame**. For standard dynamic range (SDR), [UpscaleScene](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L668-L750) can share both the scene and an output texture. [MetalFX](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacMetalFX.mm#L254-L323) needs private output storage, so a non-private destination requires a private intermediate and a GPU copy back. GL then copies the result into the composition target. If sharing fails, SDR can stage pixels through the CPU for MetalFX. If scaling with MetalFX is off or fails, GL can use a bilinear blit.

### Presenting a finished frame

In this diagram, **Standard** means the ordinary readback path and **Neo** means the optional shared path. The [launcher label](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/Settings/Tabs/GameSettingsView.swift#L146) is **GPU Resource Sharing** (`MacGPUSharing`, [off by default](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/defaults/springsettings.cfg)). The separately named Standard Retina mode controls resolution. You can test shared presentation without enabling MetalFX.

```mermaid
flowchart TD
    F["Finished SDR frame"] -->|sharing off| P["Standard · GL readback"]
    F -->|sharing enabled| N["Neo · borrow texture"]
    N -->|unavailable| P
    P -->|older slot| C["CPU waits and maps pixels"]
    C --> U["Metal texture upload"]
    U -->|failure| S["SDL streaming texture"]
    U --> M["Metal presentation pass"]
    N -->|ordered access| M
    M -->|drawable| W["Window"]
    S --> W
```

**Standard has two independent sets of slots.**

1. [Two GL pixel pack buffers](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L1238-L1334) (PBOs) separate requesting pixels from reading them. For frame `i` and `N` buffers, GL queues a full-size RGBA read into slot `i % N`. It inserts a fence to mark completion and flushes the work. The CPU waits on the fence for `(i + 1) % N` and maps that slot if populated. After warm-up, with two slots, frame 12 queues into slot 0 and reads frame 11 from slot 1. With three and the same formula it would read frame 10. Changing the count changes the age of the image.
2. [Three Metal upload textures](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacMetalFX.mm#L462-L498) let the presenter reuse storage. Before overwriting a slot with `replaceRegion`, it waits for that slot’s preceding Metal command buffer. A fullscreen triangle samples the upload into a drawable, the temporary display target supplied by `CAMetalLayer`. These textures neither select the GL frame nor determine how many drawables the layer supplies. If `PresentPixels` fails, the bridge can copy mapped pixels to an SDL streaming texture.

**Shared presentation borrows the current image.** The [Mesa patch](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/patches/mesa-gpu-sharing.patch) exposes the GL read buffer’s Vulkan device and image through Zink. KosmicKrisp supplies the underlying Metal texture and, when available, its native queue. [The bridge](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L1160-L1237) can present that texture without a full-frame CPU readback and upload. If shared presentation fails, it falls back to PBOs, discarding stale queued frames when leaving sharing.

The producer must finish writing before Metal samples the texture. Metal must finish reading before GL overwrites it. [Submission](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L168-L215) flushes queued driver work. On the native queue path, [GPU events](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacMetalFX.mm#L112-L152) enforce both directions through `mesaReady` and `metalDone`. Without usable queue submission, `glFinish` and a Metal completion wait can synchronize on the CPU.

The bridge also [waits before replacing a surface](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L231-L254). [Frame caps and display-link waits](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L1128-L1158) are separate. A [window without a drawable](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacMetalFX.mm#L426-L431) can skip a present without reporting failure. To assess latency or power use, measure a running scene.

**High dynamic range (HDR) changes the target.** An [active HDR frame](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp#L925-L960) uses floating-point composition and requests sharing even if the separate sharing toggle is off. Failed HDR presentation returns to SDR. For tests, start with [MetalFX and pacing](Development-Rendering-MetalFX), [HDR](Development-Rendering-HDR) and [hardware validation](Development-Validation).

## How the pieces ship

```mermaid
flowchart TD
    S["Source and AI pins"] --> B["Build Zero-K.app"]
    A["Assets and patch hashes"] --> B
    B --> V["Audit bundle and engine"]
    V --> R["Sign feed and updates"]
    R -->|stable Latest release| F["GitHub appcast.xml"]
    F --> U["Sparkle verifies update"]
    U -->|next launch| P["Reuse local game data"]
```

[Source pins](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/sources.lock.json) fix the Recoil, Chobby and Infrastructure commits. Recoil’s [submodule definition](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/.gitmodules) names CircuitAI and its gitlink selects [`42820ed`](https://github.com/Neo-K-Labs/CircuitAI/blob/42820edf552a677746b527a696ab3784f9c9075f/src/AIExport.cpp). [Asset pins](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/assets.lock.json) record hashes for Mesa 26.3.0 and its sharing patch, libclc, Steamworks.NET and Sparkle. A branch can move while these inputs stay fixed.

[The build](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-app.sh) uses Mono to prepare legacy managed dependencies, then publishes the self-contained ARM64 helper. [Packaging](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-app.py) brings the client, engine, lobby, defaults, AI, drivers and Swift launcher together. The [audit](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/audit-app.py#L90-L93) compares the packaged `spring --sync-version` with the lock. Release checks also compare actual checkouts and submodules with their pins. A correct label alone cannot prove that a change preserves deterministic simulation.

[Release tooling](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/create-release.py) prepares a disk image and, when applicable, a delta for a specific older build. [The appcast generator](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/generate-appcast.py) signs the update files and the XML feed. [Sparkle configuration](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/scripts/build-app.py#L127-L132) embeds the verification key and requires a signed feed at `releases/latest/download/appcast.xml`. A draft or prerelease is outside that stable channel. [The launcher](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GraphicalLauncher.swift#L606-L618) can defer installation while a game runs. App updates replace the bundled components together. Rapid and map downloads have their own lifecycle. See [distribution](Development-Distribution) and [releases](Development-Releases).

## What leaves the Mac

Disabling telemetry stops Sentry reports. The launcher and game can still contact services for version checks, sign-in, multiplayer, downloads and app updates.

The [in-game reporting widget](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/macos/game-data/LuaUI/Widgets/gui_macos_reporting.lua) writes the map, game frame and replay path to a local context file when telemetry is enabled and handles screenshot requests. [Swift reporting code](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/CrashReporting.swift) filters incidents and handles uploads. Release defaults enable automatic crash reports and leave automatic error reports and optional attachments off. The **Completely disable telemetry** switch blocks Sentry uploads. Ordinary development builds do not upload. A replay, screenshot or log may identify players. Read [Telemetry](Telemetry) before collecting files and [Reporting bugs](Reporting-Bugs) before posting publicly.

## Where to make a change

| If you want to change… | Start here | Follow the change into… |
| --- | --- | --- |
| When Play becomes available | [GraphicalLauncher.swift](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GraphicalLauncher.swift) | [Compatibility tests](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/tests/check-updates.swift) and the bundled baseline |
| A graphics preference | [GameSettingsView.swift](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/Settings/Tabs/GameSettingsView.swift) | [GameFiles.swift](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/app/Launcher/ZkMacOS/GameFiles.swift), [Chobby settings](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/LuaMenu/widgets/gui_settings_window.lua) and the engine config key |
| Pinch or tilt | [Trackpad.cpp](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/System/Platform/Mac/Trackpad.cpp) | [In-game options](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/macos/game-data/LuaUI/Widgets/gui_macos_trackpad.lua) and [settings tests](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/tests/check-trackpad-settings.lua) |
| The starting commander marker | [Announcement widget](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/macos/game-data/LuaUI/Widgets/gui_macos_announcement.lua) | [Announcement tests](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/tests/check-macos-announcement.lua) and user widget overrides |
| Download progress or retries | [Lua queue](https://github.com/Neo-K-Labs/Chobby/blob/8e06343f2db3dd04cef25df5527068b1b65fc2b8/LuaMenu/widgets/api_download_handler.lua) | [Helper listener](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/ChobbyLauncher/ChobbylaLocalListener.cs) and [transfer logic](https://github.com/Neo-K-Labs/Zero-K-Infrastructure/blob/d8c8e6fc506d75cc971d9ed0b050cee4c80967b5/Shared/PlasmaDownloader/WebFileDownload.cs) |
| Bot behavior | [CircuitAI.cpp](https://github.com/Neo-K-Labs/CircuitAI/blob/42820edf552a677746b527a696ab3784f9c9075f/src/circuit/CircuitAI.cpp) | [AI exports](https://github.com/Neo-K-Labs/CircuitAI/blob/42820edf552a677746b527a696ab3784f9c9075f/src/AIExport.cpp), then the Recoil submodule pin |
| Frame transfer or resizing | [MacEGLBridge.cpp](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacEGLBridge.cpp) | [MacMetalFX.mm](https://github.com/Neo-K-Labs/RecoilEngine/blob/4a8a8621190bc77146e41bcf9fe1aba8890ff3fe/rts/Rendering/GL/MacMetalFX.mm) and [sharing probe](https://github.com/Neo-K-Labs/ZkMacOS/blob/071f78da60b708f7636a6f694a3ecac47145125d/tests/check-gpu-sharing.mm) |

For a first patch, trace one setting from its UI to its reader and check both a fresh and a saved value. [Set up the component checkouts](Development-Setup#fetch-the-component-repositories), [build and test](Development-Build-and-Test#checks), then [submit the change to the owning repository](Contributing).

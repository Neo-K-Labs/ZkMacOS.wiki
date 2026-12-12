Use these checks alongside [build and test](Development-Build-and-Test). Long sessions and multiplayer have been playtested. The open question is how well that experience carries across Apple Silicon models, displays and macOS versions. This page records what to check next and what earlier tests actually showed.

For each result, record the app build, fork revisions, Mac chip and memory, OS, display resolution and refresh rate, game version, scene, settings and duration. Include a comparison where possible. State which cases you couldn’t run. A quiet crash tracker doesn’t establish stability.

## Test the player’s path

1. On another supported Mac without Xcode, Mono, .NET or Homebrew, use the [published DMG](Installation), including normal macOS approval. Check the launcher, initial download, first skirmish and reopening with existing settings. A local relocation test misses the downloaded app’s trust path.
2. For an update, record the previous build and chosen update route. Finish the game and check that installation waits for exit. Verify the new version, retained files, FPS choice and [reporting preferences](Telemetry).
3. For an [engine update](Development-Engine-Updates), play a full multiplayer match with matching Windows or Linux clients. Record any sync error and the point of divergence. Reaching the lobby or loading a map only checks startup.
4. Compare long-game memory, power and frame times with [GPU sharing](Development-Rendering-MetalFX) enabled and disabled. Include more Mac models and mixed refresh rates. Keep the scene and FPS cap constant.

## Fullscreen, displays and the notch

Run the transition and geometry checks with the pinned Recoil source. The native variant opens a temporary SDL/Cocoa window.

```sh
uv run --no-project --python python3 python tests/check-fullscreen.py
uv run --no-project --python python3 python tests/check-fullscreen.py --native
luajit tests/check-notch-spacing.lua
luajit tests/check-notch-settings.lua
```

Check coverage separately in native Spaces fullscreen and the custom mode that can span the notch.

```sh
mkdir -p build
clang++ -std=c++17 -fblocks -framework AppKit -I external/recoil/rts \
  $(sdl2-config --cflags) tests/check-notch.mm \
  external/recoil/rts/System/Platform/Mac/WindowManagerHelper.cpp \
  $(sdl2-config --libs) -o build/check-notch
build/check-notch
build/check-notch custom
```

Repeat lobby/game transitions, Command-Tab, title-bar fullscreen and window restoration. The Mac path keeps a persistent Mesa context and avoids redundant resize and readback work during hide and restore. Look for wrong viewport size, pointer capture or stale frames. Move between displays with different densities and rates, change UI scale and disconnect the external display during a test match.

Check the compact resource bars on both sides of the active camera housing. Expect the standard layout below the notch, in a window or on an unnotched display. Earlier probes covered both fullscreen types and window restoration. They don’t cover every machine or a display disconnect during play.

## Reproduce transparent Chili panels

On October 28, a live join on Onyx Cauldron 2.2.2 in TAW showed missing Chili panel backgrounds. Rejoining the same match retained the problem. The owner’s replay displayed normally. An isolated replay also retained visible backgrounds after starting and skipping to frame 3,600.

The affected sessions used old Chili with macOS HDR off. Saved HUD opacity was 0.95–1.0. Checksums passed for all 1,161 inspected UI Lua files and skin assets in the pool. The logs showed no Chili errors. None of those observations identifies the cause.

Capture the live failure [before reloading](Troubleshooting#ui-panels-become-transparent-or-disappear). Compare initial join, catch-up, reconnect and replay at the same point. Inspect deferred texture loading and cached display lists. Record whether `/luaui reload` helps instead of assuming recovery.

## Rendering and build work still open

- Check geometry-shader selection, Xray glow, nightvision and deferred widget shutdown separately. Don’t infer complete OpenGL 4.6 support from one working effect.
- For [DisplayLink](Development-Rendering-MetalFX#experimental-cametaldisplaylink-2026-10-27), compare actual displayed intervals, missed deadlines and one-frame versus two-frame scheduling. Initial static and normal replay samples regressed. Check sustained behavior and external rate changes before reconsidering the default.
- For [HDR](Development-Rendering-HDR), compare real displays as well as native probes. A standard screenshot clips the highlights.
- Revisit the legacy AnyCPU build that still needs Mono MSBuild. Check runtime, source pins and notices whenever the game-compatible branch or helper changes. Versioned inputs don’t imply byte-identical DMGs.

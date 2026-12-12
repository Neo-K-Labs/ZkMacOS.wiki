Use this page only if you have the original development workspace. For a regular app update or a move between Macs, [back up the installed profile](User-Data#back-up-or-move-to-another-mac). Building ZkMacOS never requires the portable folder.

## Import an old development profile

[`scripts/migrate-data.py`](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/scripts/migrate-data.py) expects `zero-k-portable/` or `native-data/` directly under the workspace you supply. It imports selected folders and files. Quit Zero-K and back up the destination before running it.

**Start with an empty destination.** The script processes `zero-k-portable` first and `native-data` second. A portable file can replace an existing destination file without a conflict backup. When a native file differs from the copy already there, the native version wins and the previous copy goes under `migration-backup/portable/`. Reusing an old destination can overwrite an earlier backup.

From the central checkout, try a separate destination first. Replace the example workspace with your original path.

```sh
uv run --no-project --python python3 python scripts/migrate-data.py \
  --workspace /path/to/old/workspace --destination "$PWD/.local/import-test"
```

1. Check the reported count of SHA-256 verified files. Zero files can mean the supplied folder doesn’t contain the expected layout. Inspect `.local/migration-report.json` **in the supplied workspace** for the destination and per-file hashes. Treat the report and imported files as private.
2. After [building the app](Development-Build-and-Test), try the imported profile separately.

   ```sh
   ZKMACOS_DATA_DIR="$PWD/.local/import-test" dist/Zero-K.app/Contents/MacOS/Zero-K
   ```

3. Check the lobby, settings, downloads, saves and replays. Review any old custom widgets. With the app closed and the real destination backed up, omitting `--destination` imports into `~/Library/Application Support/Zero-K`.

   ```sh
   uv run --no-project --python python3 python scripts/migrate-data.py \
     --workspace /path/to/old/workspace
   ```

Keep the old workspace until you’ve verified the packaged app independently. The script saves selected AI text, JSON, Lua and AngelScript files under `migration-backup/` as private references. Distribution uses public profiles and a fresh ARM64 AI build.

## Where the original port work lives

Use the [component map](Development-Setup#fetch-the-component-repositories) to find today’s branch. The original July engine branch describes an older baseline.

| Previous change or data | Current owner |
| --- | --- |
| ARM64 graphics, Retina surfaces, font rendering, viewports and pixel capture | Recoil renderer, font and Lua code |
| Trackpad events and camera, FPS counter, VSync and single Dock entry | Recoil input, UI and platform code |
| Grey selection panel | Chobby `macos/game-data/LuaUI/ctrlpanel.txt` |
| Trackpad and display widgets, in-game Retina restart notice and CAS Full Retina capture | Chobby `macos/game-data/LuaUI/Widgets` |
| Display preferences formerly exposed in lobby graphics | Swift launcher and shared engine settings, with Chobby handling legacy lobby saves |
| Steam login and explicit engine, resource and profile paths | Infrastructure helper and launcher |
| ARM64 AngelScript calling convention | CircuitAI fork through Recoil’s submodule |
| Bundle assembly, icons, relocation and audits | Central `app/` and `scripts/` |
| Maps, games, packages, pool, missions, downloads, accounts, keys, settings, saves, replays and logs | Private Application Support data |
| Earlier software rendering and Rosetta engine experiments, foreign executables | Superseded and excluded from distribution inputs |

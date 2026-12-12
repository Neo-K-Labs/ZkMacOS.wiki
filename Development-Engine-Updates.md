Start with the required Zero-K simulation and the [component versions](Development-Setup#which-versions-am-i-building) in the build you’re investigating. A matching version string alone can’t keep two simulations in sync. For an installed app, follow [Play is unavailable](Troubleshooting#play-is-unavailable).

## How the launcher checks compatibility

[ZeroKCompatibility.swift](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/app/Launcher/ZkMacOS/ZeroKCompatibility.swift) reads the app’s bundled `sources.lock.json`. Release builds enable the check by default. Ordinary development builds don’t. Set `COMPAT_CHECK=true` in the local launcher environment to exercise it.

| Input | How the launcher uses it |
| --- | --- |
| Lobby `Welcome` | Required engine and game versions. It compares these with `recoil.engine_version` and `chobby.supported_game_version`. A failed connection or unusable welcome prevents verification. |
| Rapid `zk` | A known newer stable game can also flag the game. A missing optional lookup alone doesn’t establish a mismatch. |
| Rapid `zkmenu` | Checks `chobby.upstream_base` against stable revisions, a comparable Chobby version or GitHub commit ancestry. A confirmed stale base flags Chobby. |

The comparison accepts a version at least as recent as the requirement. It accounts for numeric components, commit distance and hash when present. The launcher can flag more than one component. A game or Chobby mismatch deserves its own investigation before starting an engine merge. Partial HTTP results can’t replace the live lobby response or establish an outage.

## Merge the next required release tag

1. Start with [prepared sources](Development-Setup#fetch-the-component-repositories). Check the checkout, including submodules, for local work. Inspect the remotes.

   ```sh
   git -C external/recoil status --short --branch
   git -C external/recoil remote -v
   ```

   If `upstream` is absent, add it once.

   ```sh
   git -C external/recoil remote add upstream https://github.com/beyond-all-reason/RecoilEngine.git
   ```

2. Set `CURRENT_ENGINE_BRANCH` from your checkout’s `recoil.branch` and `ENGINE_RELEASE` to the **new required upstream tag**. Keep the previous branch for older releases. From the central root, run the merge in a subshell so subsequent build commands still run at the root.

   ```sh
   (
     set -e
     cd external/recoil
     : "${ENGINE_RELEASE:?Set ENGINE_RELEASE to the release required by Zero-K}"
     : "${CURRENT_ENGINE_BRANCH:?Set CURRENT_ENGINE_BRANCH from recoil.branch in sources.lock.json}"
     git fetch upstream --tags
     git rev-parse "refs/tags/$ENGINE_RELEASE^{commit}"
     git switch "$CURRENT_ENGINE_BRANCH"
     git switch -c "macos/$ENGINE_RELEASE"
     git merge --no-ff "refs/tags/$ENGINE_RELEASE"
   )
   ```

   If there’s no tag, establish the exact required upstream commit first. Don’t merge a moving branch on a guess. If the starting branch isn’t local, verify which remote branch contains the locked revision before switching.

3. Resolve rendering, Lua, input, platform, build and submodule conflicts in the owning fork. Preserve the new upstream simulation and review whether upstream fixes supersede any Mac changes.
4. Compare the upstream CircuitAI gitlink and AngelScript version. If they changed, merge the required AI revision into the CircuitAI fork, resolve ARM64 changes there and push that commit before recording its gitlink in Recoil. Keep the fork URL in `.gitmodules` and leave the unrelated BARb submodule alone.

## Source ownership and reproducibility

The build passes `engine_version` to CMake as `VERSION_OVERRIDE`. A stale central lock can therefore put an old label on newly compiled code. For local testing, set the candidate pins in your development checkout after committing the merge locally.

| Recoil field | Value to record |
| --- | --- |
| `revision` | Full fork commit containing the merge and fixes. This selects the source on a fresh checkout. |
| `branch` | Maintained `macos/<version>` branch for contributors. |
| `engine_version` | Actual required sync version. |
| `upstream_tag` and `upstream_base` | Merged tag and its resolved commit so the baseline remains identifiable if the tag moves. |

[Reconfigure and build](Development-Build-and-Test#incremental-builds) the engine, C AI interface and CircuitAI together with compatible compiler and floating-point settings. Check the bundle audit, AI skirmish, display modes and trackpad, then [test a full match](Development-Validation) against the corresponding Windows or Linux build. Record any divergence.

Push the validated fork and dependent commits before submitting the central pin update. Confirm independent Chobby and helper pins and the new game baseline. Update test fixtures that name the old game. [Rebuild from clean pins](Development-Releases#build-locally-and-create-a-draft) and check a fresh app. Local development can reuse a different checkout. Release checks require matching clean commits and recursive gitlinks.

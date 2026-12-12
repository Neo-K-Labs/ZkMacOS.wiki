For maintainers, **local preparation creates an unpublished GitHub draft**. The [optional Actions workflow](#optional-github-actions-build) publishes automatically. For a test app without release credentials, use [build and test](Development-Build-and-Test).

## Build locally and create a draft

Start with [a configured Mac](Development-Setup), a GitHub CLI session (`gh auth login` if needed) and access to the existing [Sparkle key](#signing-configuration). Work from a clean `main` at GitHub’s current commit. Check the [component commits and submodules](Development-Setup#which-versions-am-i-building) before starting.

The [local script](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/scripts/create-release.py) still names `smallketchup82/ZkMacOS`. Confirm that this resolves to `Neo-K-Labs/ZkMacOS` and that the selected source commit matches the intended repository before uploading. Stop if resolution or authentication fails.

```sh
gh repo view smallketchup82/ZkMacOS --json nameWithOwner
git status --short --branch
git rev-parse HEAD
./scripts/create-release.py --iterm --check
```

Preflight checks tools, architecture, login, local and remote source, key pairing and release metadata. It can allow absent component checkouts or uninitialized modules at this stage. The build fetches missing inputs. The final check requires clean pinned checkouts and initialized recursive submodules.

Pick the command for the result you want. Omit `--iterm` to stay in the current terminal.

```sh
# Prepare signed files in dist/ without creating a draft
./scripts/create-release.py --iterm --prepare-only

# Build, upload a draft and open its editor
./scripts/create-release.py --iterm

# Prepend your own notes to GitHub’s generated notes
./scripts/create-release.py --iterm --notes-file /path/to/release-notes.md

# Create the draft and print its edit URL without opening a browser
./scripts/create-release.py --no-open
```

Each invocation allocates from the current remote state. `--prepare-only` doesn’t reserve a tag or turn a later run into an upload-only operation.

### What the local run checks

1. Choose `YYYYMM.DD.PATCH` using the date in `America/Toronto`. Start at `.0` or increment the largest matching patch across releases, drafts and tags. Separately, read release and draft appcasts and use the largest Sparkle build number plus one.
2. Build the app with the chosen version, build number and public key. Reuse matching compiler and Mesa caches. Run the bundle audit, Lua checks, fullscreen, version, cask, appcast, local release, Swift updater and both reporting test variants.
3. Create the [unattended disk image](Development-Distribution#create-and-inspect-the-disk-image). Check the previous stable DMG for a possible delta, then sign the update artifacts and feed.
4. Check the DMG checksum. Mount it read-only and check the app version, build number, public key presence, Applications shortcut and bundle audit. Record metadata in `dist/` and recheck source cleanliness and pins before upload.
5. For a draft, target the selected commit and use the version as the title. Verify the release is still a draft and has the expected assets. Review the editor before publishing.

### Review the assets

| Release asset | Purpose |
| --- | --- |
| `Zero-K-macOS-arm64.dmg` | Full installation and fallback update |
| `Zero-K-macOS-arm64.dmg.sha256` | Manual and Homebrew verification |
| `appcast.xml` | Signed Sparkle feed with versioned download URLs |
| `Zero-K-<from_build>-<to_build>.delta` | Optional signed patch for one previous build. [202611.30.4](https://github.com/Neo-K-Labs/ZkMacOS/releases/tag/202611.30.4) includes `Zero-K-14-15.delta`. |

The numbers in the delta filename are Sparkle build numbers, independent of the date-based release tags. The local script can skip a delta if the previous release lacks the required assets or the patch exceeds 80% of the full image size. When it has the assets, it verifies the previous checksum, tag and increasing numeric build, creates a patch with Sparkle’s `BinaryDelta`, applies it to a temporary copy and runs strict signature verification. A checksum or verification failure needs investigation.

Keep `release-build.json` (commit, version, build number and delta), the lock files, `client-build.json`, `native-dependencies.json` and `app-audit.json` as local evidence. The draft doesn’t attach those standalone reports. The app carries its own [source and license records](Development-Distribution#inspect-the-app).

Before clicking **Publish release**, review the notes, known limitations, matching sources, feed URLs and assets. Record [manual checks](Development-Validation) for graphics, synchronization and installation on another Mac. Publish a stable release marked **Latest** for the updater channel. Check the cask workflow separately.

## Failures and retries

Look in `build/logs/release.log` and `release-result.json` in the same directory. Standalone app builds write `build.log` and `build-result.json`. `--verbose` shows tool output. `--plain` disables animation. CI and redirected output use plain logs. [Build failures](Development-Build-and-Test#build-failures) covers individual stage logs and checkout locking.

- **Preflight stops** — Check source pins, submodule state, authentication, available tools and key pairing. Restore the existing signing material if needed.
- **Build or verification fails** — Later stages stop. Keep logs and local artifacts for inspection. Regenerate signatures if any signed file changes.
- **Upload fails** — Inspect GitHub for a partial draft before retrying. Don’t publish incomplete assets. An existing draft counts toward the next allocation. A failure that leaves no release or tag doesn’t reserve a version.
- **Published app doesn’t offer an update** — Verify **Latest**, the signed feed, versioned asset URLs, public key and increasing Sparkle build number. Compare the actual installed build, especially after switching between local and Actions releases.

## Signing configuration

Use the existing production Sparkle Ed25519 key. The local script reads `~/.config/zkmacos/sparkle-private-key` by default. Select a backup with `--private-key-file /secure/path` or `SPARKLE_PRIVATE_KEY_FILE`. It also accepts `SPARKLE_PRIVATE_ED_KEY` and `SPARKLE_PUBLIC_ED_KEY` from the environment. Otherwise it reads the public key from the repository variable.

Back up the private key securely. For this ad-hoc signed distribution, losing it prevents authenticating future updates for existing installations. Restore the backup or export the existing Keychain entry. Never put key material in a command argument, log, commit or release asset.

**For a new, independent distribution only**, initialize an account once with the cached Sparkle tool.

```sh
.cache/sparkle-2.10.1/bin/generate_keys --account zkmacos
```

Under **Settings → Secrets and variables → Actions**, store the public value in the repository variable `SPARKLE_PUBLIC_ED_KEY`. Export the existing private key outside the checkout with `.cache/sparkle-2.10.1/bin/generate_keys --account zkmacos -x /path/to/private-key-file`. Store its contents as the secret `SPARKLE_PRIVATE_ED_KEY` and remove the temporary export after securing the backup. CI checks for both inputs and the signer checks the key against the app. Sparkle signing doesn’t provide Apple notarization.

## Optional GitHub Actions build

**This route publishes a release.** In [Actions](https://github.com/Neo-K-Labs/ZkMacOS/actions/workflows/release.yml), select **Build and publish macOS release → Run workflow** on `main`. The workflow chooses the daily tag and uses `github.run_number` for the build number. Check that the next run number will exceed already published Sparkle builds before using this route.

Runs are serialized. The macOS 26 runner caches Homebrew downloads, verified archives, Python and NuGet packages, compiled Mesa and compiler outputs. Native cache keys account for toolchain changes. A cold run takes longer. Packaging, audit and DMG creation run fresh.

The workflow runs its own checks, signs the feed and full DMG, verifies the mounted app and retains metadata as workflow artifacts. It attaches the three required files, publishes as Latest and directly calls the cask and scan workflows because its built-in token doesn’t trigger another release workflow run. Check the diagnostics even on failure. The workflow doesn’t build the local script’s optional delta.

## Homebrew publication

[Update Homebrew cask](https://github.com/Neo-K-Labs/ZkMacOS/actions/workflows/update-homebrew.yml) also runs when a stable release is published manually. It verifies the DMG against its checksum, generates `Casks/zkmacos.rb` with a versioned URL and SHA-256, checks Ruby syntax and commits to `main`. This repository doubles as the tap. Users see the new cask after that commit lands and their tap refreshes.

Drafts and prereleases don’t update the cask. Older versions can’t downgrade it. If a binary changes, publish a new version. For missing assets, attach the missing files and run **Actions → Update Homebrew cask → Run workflow** with the published tag. If branch rules prevent the contents-write push, generate the cask locally with an authenticated GitHub CLI and use normal review. For example, substitute the actual release tag here.

```sh
uv run --python python3 scripts/update-cask.py --repository Neo-K-Labs/ZkMacOS --tag 202611.30.4
ruby -c Casks/zkmacos.rb
```

The separate [VirusTotal workflow](https://github.com/Neo-K-Labs/ZkMacOS/actions/workflows/scan-release.yml) can add a scan summary to the release notes when configured with `VIRUSTOTAL_API_KEY`. Check that job independently of cask publication.

## Release-only reporting

The pipeline sets `ZKMACOS_RELEASE_BUILD=1`. Packaging defines `ZKMACOS_RELEASE` and `ZKMACOS_RELEASE_REPORTING` and records `build_kind` in `port-build.json`. Keep ordinary development builds free of the release flag. They can save [telemetry preferences](Telemetry) but can’t send events or attachments to Sentry.

A useful contribution can be a [reproduction on another Mac](Reporting-Bugs), a wiki correction or a code change. For code, start with the behavior you want to change and find the checkout that implements it.

## Before changing code

Search [existing issues](https://github.com/Neo-K-Labs/ZkMacOS/issues). For a large feature or architectural change, open an issue describing the concrete behavior first. Read the component’s contribution instructions, `AGENTS.md` if present and license headers. Follow its existing style, keep related changes together and leave unrelated refactoring out.

## Choose the repository and target branch

Use the [component map](Development-Setup#fetch-the-component-repositories) for repository links, paths and PR targets. Check the branch against the [current pins](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/sources.lock.json), especially for a versioned Recoil branch.

For example, a new trackpad preference can involve three places.

1. The Swift launcher reads and validates the preference in `GameFiles.swift` and presents it in `GameSettingsView.swift`.
2. Chobby’s `gui_macos_trackpad.lua` exposes the in-game control.
3. Recoil handles the native gesture and applies the setting in the camera input path.

A label change may only need one of those. A behavior change needs consistent defaults, validation, persistence, live behavior and tests wherever the preference is used. See [the migration map](Development-Migration) for older port changes.

## Develop and verify

[Prepare the dependencies](Development-Setup) and branch in the checkout you’re editing. For example, from the central root, check the engine’s starting commit and create a branch there.

```sh
git -C external/recoil status --short --branch
git -C external/recoil switch -c codex/fix-description
```

The central build uses your local fork checkout. A central `git status` won’t show edits inside it. If you lack write access, fork the component and add your fork as a separate push remote. Leave upstream tags and history intact.

[Build and test the change](Development-Build-and-Test#checks). For graphics and input, include a [manual check](Development-Validation) on a supported Mac as well as the relevant native probes. Update player instructions when a setting or workflow changes.

## Write a useful PR

Explain the original problem, expected result, steps to verify, checks run and limitations. Include reviewed screenshots or logs for visible changes. Give the hardware, macOS version, scene and settings for playtests. A passing compile says little about a match on another machine.

Push focused commits to your fork and open a PR against the owning component. Link related PRs. For a cross-repository change, land CircuitAI first if needed, then its Recoil gitlink. Land the component changes before proposing a central `sources.lock.json` update. Keep port changes in the forks. The central patch files cover Mesa sharing and create-dmg Finder timing.

Preserve [attribution and licenses](Licensing-and-Credits). Disclose substantial AI assistance and what you reviewed and tested. For contributions directly upstream, follow that project’s separate contribution and AI policies.

## Documentation contributions

Without wiki write access, [open a ZkMacOS issue](https://github.com/Neo-K-Labs/ZkMacOS/issues/new) with the page, correction and proposed text. The wiki has a separate [Git history](https://docs.github.com/en/communities/documenting-your-project-with-wikis).

```sh
git clone https://github.com/Neo-K-Labs/ZkMacOS.wiki.git
cd ZkMacOS.wiki
```

With write access, edit the relevant Markdown, keep existing links and headings working and update `_Sidebar.md` for new pages. Use `[Installation](Installation)` for wiki links and full URLs for repository files. Check the rendered links from Home. Verify player steps against the released app and label changes that exist only in source.

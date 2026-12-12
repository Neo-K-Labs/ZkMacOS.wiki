ZkMacOS is an unofficial Mac build of [Zero-K](https://zero-k.info/). The Zero-K team and community created the game, lobby and artwork. Each upstream project keeps its copyrights and licensing terms.

## Which license applies?

Unless a file says otherwise, original ZkMacOS code, scripts, documentation, configuration defaults and artwork are licensed under the [GNU General Public License, version 2 or later](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/LICENSE) (`GPL-2.0-or-later`). This follows the Zero-K game repository’s GPL v2 licensing. The upstream infrastructure launcher remains GPL v3.

See the [third-party notices](https://github.com/Neo-K-Labs/ZkMacOS/blob/main/THIRD_PARTY.md) for the source distribution. For a particular release, use its tagged sources. [202611.30.4](https://github.com/Neo-K-Labs/ZkMacOS/blob/202611.30.4/docs/THIRD-PARTY.md) keeps the same notices under `docs/`. The build copies them into `Zero-K.app/Contents/Resources/licenses/THIRD-PARTY.md`.

## Projects in the app

| Component | Terms and credits |
| --- | --- |
| [Recoil](https://github.com/beyond-all-reason/RecoilEngine) and [Chobby](https://github.com/ZeroK-RTS/Chobby) | GPL v2 or later. Lobby art, music and AI scripts retain their own source and asset notices. |
| [Zero-K infrastructure launcher](https://github.com/ZeroK-RTS/Zero-K-Infrastructure) | GPL v3. The ARM64 helper includes the self-contained [.NET runtime](https://github.com/dotnet/runtime), its MIT license and third-party notices. Managed dependencies keep their licenses. Packaging collects notices from restored NuGet artifacts. |
| [Mesa, Zink and KosmicKrisp](https://gitlab.freedesktop.org/mesa/mesa) | MIT and the additional notices in the Mesa source tree. |
| SDL/sdl2-compat, FreeType, fontconfig and FreeSans | SDL/sdl2-compat uses zlib, FreeType uses FTL/GPL and fontconfig uses MIT. FreeSans has separate font notices. |
| OpenAL Soft, DevIL and GCC runtimes | LGPL for OpenAL Soft and DevIL. GCC runtime libraries use the GPL with the GCC Runtime Library Exception. |
| [Steamworks.NET](https://github.com/rlabrecque/Steamworks.NET/releases/tag/2025.164.1) | The binding is MIT licensed. Valve’s Steam API redistributable comes from the official Steamworks.NET release and is thinned and re-signed for the app. Valve’s rights and Steamworks terms apply separately. |
| [Sparkle](https://github.com/sparkle-project/Sparkle) | MIT, included as `Sparkle-MIT.txt`. Packaging preserves the framework and helper signatures. |

The app includes no Steam client, accounts, saved logins, authentication tickets, player logs or replays. Steam is optional except for Steam sign-in. Players download the game content and maps separately.

## Redistributing a build

Preserve every component’s copyright and license notices, including those of its dependencies. Publish the corresponding source, exact fork revisions, patches, dependency pins, build instructions and notices with a public binary. [Distribution](Development-Distribution) explains the inventories under `Contents/Resources/`. Use [the release’s own lock files](Development-Setup#which-versions-am-i-building) to identify its sources.

## AI disclosure

OpenAI Codex was used extensively to help write the macOS port, build tools and documentation. This disclosure covers ZkMacOS alone and makes no claim about how upstream contributors created their work.

Local checks and manual playtesting have included long sessions and multiplayer games. Testing across different Macs remains limited. See [known issues](Known-Issues) and the [validation notes](Development-Validation) for what still needs checking.

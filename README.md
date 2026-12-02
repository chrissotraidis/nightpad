# NightPad

<p align="center">
  <img src="apple/ios/Assets.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="NightPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 16+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-16%2B-0A84FF?logo=apple">
  <img alt="SDL GPU on Metal" src="https://img.shields.io/badge/renderer-SDL%20GPU%20on%20Metal-5E5CE6">
  <img alt="Rebuilt game code, native ARM64" src="https://img.shields.io/badge/game%20code-rebuilt%2C%20native%20ARM64-FF9F0A">
  <img alt="Preview" src="https://img.shields.io/badge/status-preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build NightPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the Discord community" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**The original Xbox version of 007: Nightfire on iPhone and iPad, as a native ARM64 app.**
NightPad brings touch controls, controller support, a native settings menu,
cheats and save tools to Nightfire. On-foot and driving missions, split-screen
bot matches and the original menus all run without an emulator or JIT. Supply
your own original Xbox disc image.

NightPad is built from [nightfire-cxbx](https://github.com/NightfireResearch/nightfire-cxbx)
by NightfireResearch, a fan project that rebuilt the Xbox game's own code function
by function, itself based on MattKC's [Reburn3](https://github.com/reburndev/reburn3).
The rebuilt action and driving engines run inside one app and hand over to each
other as the story moves between them. Rendering uses SDL GPU on Metal, and
movies use FFmpeg. NightPad provides the Apple shell, and builds through
[PadMint](https://github.com/chrissotraidis/padmint).

> [!IMPORTANT]
> **Build your own copy on an Apple Silicon Mac.** NightPad releases contain a
> PadMint recipe and checksums, with source in this repository. No prebuilt app,
> disc image or game data is distributed. You need **your own original Xbox
> 007: Nightfire disc image**. PadMint turns it into the game data folder you
> import into the app.

> [!NOTE]
> **AI disclosure:** NightPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. There is no audited percentage of
> AI-generated code. The test and device records state what has actually
> been checked. This describes NightPad's workflow, not the authorship of the
> upstream engine.

## Get NightPad

You need:

- An **Apple Silicon Mac** with full **Xcode and its iOS platform**, plus
  Homebrew for CMake. Command Line Tools alone are not enough.
- At least **12 GB free** for the first build. The build and its game data
  folder take about 5 GB, and the rest is headroom.
- **Your own original Xbox 007: Nightfire disc image** as an ISO or XISO. PC,
  GameCube and PlayStation 2 versions are different games and do not work.
- An iPhone or iPad on **iOS/iPadOS 16 or newer**, and a way to sign and install
  a personal IPA: Xcode with your own Apple developer team, AltStore Classic,
  SideStore or Sideloadly.

Use **PadMint 0.5.30 or newer**. Older downloads do not include NightPad.

1. Install CMake once: `brew install cmake`.
2. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and open `PadMint.command`.
3. Choose **NightPad → iPhone / iPad**, select your Nightfire disc image, then
   **Make my copy**. Keep the Mac awake and connected while it downloads the
   pinned sources and builds. The first build takes about 6 to 7 minutes on a
   recent Apple Silicon Mac.
4. PadMint finishes with your personal NightPad IPA and a **NightPad game data
   folder** extracted from your disc. Both are private, so don't share them.
5. Sign and install the IPA on your device.
6. Copy the game data folder to the device (Files, iCloud Drive or a USB drive).
   In NightPad choose **⋯ → Data & Saves → Game Data → Import Prepared Game
   Data…** and pick that folder. Then choose **⋯ → Start Game**.

PadMint only reads your disc image. It checks the image's file listing, hashes
it before and after extraction, and refuses an image that is missing the game's
executables or its `eurocom` and `driving` folders.

**Updating:** install over your existing NightPad with the same signing and
bundle identifier. Your game data, codenames, saves, touch layout and settings
stay. Deleting the app deletes all of them, so export your saves first.

Controls, display settings, cheats, saves and the supported disc are in the
[player guide](docs/PLAYER_GUIDE.md). To build without PadMint, see
[Build and contribute](#build-and-contribute).

<a id="testing-status"></a>
<a id="known-issues"></a>
## Current status

**NightPad 0.2.2 is a preview** for iPhone and iPad. The maintainer plays it on
an iPad Pro 12.9-inch (6th generation) with touch controls and an Xbox
controller, and the display, render resolution, controls and in-level audio are
confirmed there. In November 2026, 0.2.2 was installed over the previous build
with saves kept, opened from PadMint and played on an iPad Pro connected to a
1280×720 TV with a controller. On a TV or monitor connected to an iPad, the game
now comes up the right way up and fills the screen.

| Platform or route | Status |
|---|---|
| iPad, iPadOS 16+ | Personal unsigned IPA built on an Apple Silicon Mac. Played on an iPad Pro 12.9-inch |
| iPhone, iOS 16+ | Same IPA with a phone touch layout. Tested in the iPhone Simulator only |
| Mac, Windows, Linux, Android, Apple TV | Not offered by NightPad. The upstream engine builds for Windows, Linux and Mac on its own |
| App Store, TestFlight, prebuilt apps | Not offered |
| Online or LAN play | Not offered. A deferred plan is in [NETPLAY-PLAN](docs/NETPLAY-PLAN.md) |

Still open:

- A complete campaign run with earned mission saves.
- iPhone hardware, long sessions at 2× to 4×, and four-player split screen with
  real controllers.
- A device play check of the 0.2.0 fixes: the picture after the touch editor,
  All Weapons, Unlock All Content and RB weapon switching.
- Spatial audio is simpler than the Xbox, and discs with only the 30 fps movie
  set lack some movies.

See [known issues](docs/KNOWN-ISSUES.md), the [test matrix](docs/TEST-MATRIX.md),
the [project status and refinement plan](docs/STATUS.md) and the
[release notes](docs/releases/).

## Frequently asked questions

<details>
<summary><strong>Is NightPad an emulator or a streaming app?</strong></summary>

No. The upstream project rebuilt the Xbox game's code as ordinary C and C++,
and NightPad compiles it for iPhone and iPad. Only the game's data comes from
the disc. It needs no JIT and no connection to a Mac while playing.

</details>

<details>
<summary><strong>Where is the IPA download?</strong></summary>

There isn't one. NightPad distributes source, a PadMint recipe and checksums.
Build your own copy on a Mac with [the steps above](#get-nightpad).

</details>

<details>
<summary><strong>Can I use the PC or PlayStation 2 version?</strong></summary>

No. Only the original Xbox disc works. See
[supported game](docs/PLAYER_GUIDE.md#supported-game).

</details>

<details>
<summary><strong>Why does PadMint need my disc during the build?</strong></summary>

The app imports a prepared, checked game data folder rather than a raw disc
image. PadMint extracts that folder from your disc next to the IPA, so the app
never has to read an ISO on the device.

</details>

<details>
<summary><strong>Does multiplayer work?</strong></summary>

Split-screen matches with bots work, with touch for player 1 and up to four
controllers. Four real controllers at once have not been tested yet. There is
no online play.

</details>

<details>
<summary><strong>Does everything work?</strong></summary>

This is a preview. The game plays on an iPad Pro, but the full campaign, iPhone
hardware, long sessions and four-controller play remain open. See
[Current status](#current-status).

</details>

## Report a problem

Use **⋯ → Help & Feedback → Diagnostics** to prepare a log. Review it before you
share it, because nothing uploads automatically. **About NightPad** links to
this repository and its issues. [Open an issue](https://github.com/chrissotraidis/nightpad/issues)
with your device, iOS version, NightPad version and the steps to reproduce the
problem.

Never attach disc images, extracted game files, saves or signing files.

## Build and contribute

`scripts/build-personal-ipa.sh` runs exactly what PadMint runs. The iPhone
Simulator runs the real game, which makes it the fastest place to work.

```sh
scripts/verify_quick.sh    # host tests, both iOS lanes, links, privacy, patches
scripts/verify_engine.sh   # the slower real-engine suite on Mac
```

Engine changes live in [patches/](patches/) as a numbered series applied to the
pinned upstream commit.

[Build instructions](docs/BUILDING.md) · [Device handoff](docs/DEVICE-HANDOFF.md) ·
[Upstream delta](docs/UPSTREAM-DELTA.md) · [Provenance](docs/PROVENANCE.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news, or
[open an issue](https://github.com/chrissotraidis/nightpad/issues) with your
device, its OS version and the steps that led to the problem.

## License

NightPad's own code (the Apple shell, scripts, tests and engine patches) is
licensed under the [GNU General Public License v3.0 or later](LICENSE), the
same licence as the GalaxyPad and SunPad files it reuses, which keep their
notices. The upstream nightfire-cxbx repository does not publish a licence.
NightPad does not include its source, but pins it by commit and fetches it at
build time. Each other dependency keeps its own terms. Details are in
[PROVENANCE](docs/PROVENANCE.md).

The Apple shell follows [GalaxyPad](https://github.com/chrissotraidis/galaxypad)
for its menus and layout editor and [SunPad](https://github.com/chrissotraidis/sunpad)
for dual-stick input. [extract-xiso](https://github.com/XboxDev/extract-xiso)
reads the disc image, and SDL 3, FFmpeg and SPIRV-Cross supply the platform,
movie and shader support. Exact revisions are pinned in
[`config/dependencies.lock.json`](config/dependencies.lock.json).

## Legal

NightPad is an unofficial fan project. It is not affiliated with or endorsed by
Eurocom, Electronic Arts, Danjaq, Metro-Goldwyn-Mayer, Eon Productions or
Microsoft. 007, James Bond, Nightfire and related names, characters and game
content belong to their respective owners.

No game data, disc image, movie or save is included or distributed. You must
supply data from your own copy of the original Xbox game.

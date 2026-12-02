# Building NightPad

PadMint runs the same one-command build described here. Player installation is in the [README](../README.md#get-nightpad).

## Build from source

```sh
brew install cmake
git clone https://github.com/chrissotraidis/nightpad.git
cd nightpad
scripts/build-personal-ipa.sh ~/Games/Nightfire.iso ~/Downloads/NightPad.ipa /tmp/nightpad-work
```

This is exactly what PadMint runs. It fetches the pinned upstream sources,
applies NightPad's numbered engine patches, extracts your disc into
`~/Downloads/NightPad.ipa.data` (the game data folder to import) and writes
the unsigned IPA to `~/Downloads/NightPad.ipa`.

To work step by step instead:

```sh
scripts/bootstrap_dependencies.sh
python3 scripts/prepare_game_data.py --iso /absolute/path/to/your-nightfire.iso

scripts/build_ffmpeg_ios.sh device
scripts/build_ios_engines.sh device
scripts/package_device_app.sh        # build/package/NightPadShell-unsigned.ipa
```

`prepare_game_data.py` writes the prepared folder under `build/data/`, and
`build/data/current.json` names it. Re-running the bootstrap on a checkout
with engine changes checks them against the patch series instead of
overwriting them.

## Sign and install

With your own development team and a connected device in Developer Mode, the
helper signs and installs the app:

```sh
scripts/device_handoff.sh --install --team=<YOUR_TEAM_ID> --bundle=<your.bundle.id>
```

Use your own bundle identifier unless you are the maintainer. Sideloading tools
can install the unsigned IPA directly. See [DEVICE-HANDOFF](DEVICE-HANDOFF.md)
for signing details and the device checklist.

**Updating:** install over your existing NightPad with the same signing and
bundle identifier. Your game data, codenames, saves, touch layout and settings
stay. Deleting the app deletes all of them, so export your saves first.

## Simulator development and checks

The iPhone Simulator runs the real game, which makes it the fastest place to
work:

```sh
scripts/bootstrap_dependencies.sh
python3 scripts/prepare_game_data.py --iso /absolute/path/to/your-nightfire.iso
scripts/build_ffmpeg_ios.sh simulator
scripts/build_ios_engines.sh simulator
scripts/build_ios_shell.sh simulator
xcrun simctl install <SIMULATOR_UDID> build/ios-shell-simulator/Debug-iphonesimulator/NightPadShell.app
xcrun simctl launch <SIMULATOR_UDID> com.chrissotraidis.nightpad
```

Keep one simulator booted at a time for this project's tests. The Simulator
presents the Mac keyboard as a gamepad once a game starts, so turn on **⋯ →
Controls → Touch Controls → Always Show** to see the touch overlay. Simulator
rendering is development evidence, not device acceptance.

```sh
scripts/verify_quick.sh    # host tests, both iOS lanes, links, privacy, patches
scripts/verify_engine.sh   # the slower real-engine suite on Mac
```

Engine changes live in [patches/](../patches/) as a numbered series (46 patches
across 87 files in 0.2.0), applied to the pinned upstream commit.
[UPSTREAM-DELTA](UPSTREAM-DELTA.md) explains each one.

## Project map

| Path | Purpose |
|---|---|
| [`apple/ios/`](../apple/ios/) | The Apple shell: menus, touch controls, layout editor, import, saves |
| [`apple/shared/`](../apple/shared/) | Shared host code, including game data import |
| [`patches/`](../patches/) | Numbered patches applied to the pinned engine |
| [`scripts/`](../scripts/) | Bootstrap, builds, packaging, data preparation and tests |
| [`padmint.json`](../padmint.json) | PadMint build recipe |
| [STATUS](STATUS.md) | Current progress and verification record |
| [TEST-MATRIX](TEST-MATRIX.md) | Evidence for each test area |
| [KNOWN-ISSUES](KNOWN-ISSUES.md) | Open issues with causes and evidence |
| [DEVICE-HANDOFF](DEVICE-HANDOFF.md) | Signing, installation and the device checklist |
| [CONTROL-SCHEMES](CONTROL-SCHEMES.md) | Every on-foot control scheme |
| [NETPLAY-PLAN](NETPLAY-PLAN.md) | Deferred online play research and plan |
| [UPSTREAM-DELTA](UPSTREAM-DELTA.md) | What NightPad changes in the engine |
| [PROVENANCE](PROVENANCE.md) | Sources, licences and the data boundary |

# BrawlerPad

<p align="center">
  <img src="assets/ios/BrawlerPad.xcassets/AppIcon.appiconset/AppIcon.png" width="128" height="128" alt="BrawlerPad app icon">
</p>

<p align="center">
  <img alt="iOS and iPadOS 17+" src="https://img.shields.io/badge/iOS%20%2F%20iPadOS-17%2B-0A84FF?logo=apple">
  <img alt="Apple Silicon macOS" src="https://img.shields.io/badge/macOS-Apple%20Silicon-0A84FF?logo=apple">
  <img alt="Metal renderer" src="https://img.shields.io/badge/renderer-Metal-5E5CE6">
  <img alt="BattleShip source port" src="https://img.shields.io/badge/game%20code-BattleShip%20source%20port-FF9F0A">
  <img alt="Developer preview" src="https://img.shields.io/badge/status-developer%20preview-FFD60A">
  <img alt="Game data not included" src="https://img.shields.io/badge/game%20data-not%20included-FF453A">
  <a href="https://github.com/chrissotraidis/padmint"><img alt="Build BrawlerPad with PadMint" src="https://img.shields.io/badge/PadMint-build%20your%20own-3EB489"></a>
  <a href="https://discord.gg/xwHfUD2bxW"><img alt="Join the BrawlerPad Discord" src="https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&amp;logoColor=white"></a>
</p>

**Super Smash Bros. on iPhone, iPad and Apple Silicon Mac, through the BattleShip source port with native Metal rendering.**
BrawlerPad brings floating touch controls, controller support and Files-based
ROM setup to Super Smash Bros. for the Nintendo 64. Supply your own supported
US copy of the game.

BrawlerPad builds on [BattleShip](https://github.com/JRickey/BattleShip), a
port of the Super Smash Bros. decompilation, with libultraship and Torch.
Pinned upstream sources plus ordered BrawlerPad patches build native Metal apps
for Apple Silicon macOS, iPhone and iPad. The app validates your ROM, extracts
its resources on the device, keeps saves and settings, and feeds touch and
physical controllers through the same input path. It is not a general-purpose
Nintendo 64 emulator. This repository holds the Apple integration and
reproducible build scripts. It contains no ROM, extracted game-asset bundle or
playable archive.

> [!NOTE]
> **AI disclosure:** BrawlerPad uses substantial AI assistance for code, tests,
> documentation, debugging and maintenance. Some support replies and maintenance
> tasks are automated. There is no audited percentage of AI-generated code.
> Build, test and device records describe what was checked. This disclosure
> concerns BrawlerPad's workflow, not the authorship of its upstream projects.

<a id="get-started"></a>
## Get BrawlerPad

Releases publish no app. BrawlerPad is compiled from the BattleShip
decompilation, so each release holds only a PadMint recipe and checksums, and
[PadMint](https://github.com/chrissotraidis/padmint) makes your own copy.

You need an Apple Silicon Mac with Xcode, [Homebrew](https://brew.sh), your own
supported US ROM, and AltStore Classic, SideStore or Sideloadly for iPhone and
iPad. Once, in Terminal:

```sh
brew install cmake ninja python@3.11
python3.11 -m pip install --user Pillow
```

1. Download [PadMint](https://github.com/chrissotraidis/padmint/releases/latest),
   unzip it and double-click `PadMint.command`.
2. Choose Super Smash Bros. PadMint builds BrawlerPad from this repository's
   [latest release](https://github.com/chrissotraidis/brawlerpad/releases/latest)
   and saves an unsigned IPA in your Downloads folder.
3. Install the IPA with your sideloading tool, then choose your ROM in the app
   as described under [First launch](#first-launch).

**Mac app:** with PadMint 0.5.5 or newer, choose Super Smash Bros., then **This
Mac** (one-time setup: `brew install dylibbundler`). The ROM-free app asks for
your ROM on first launch.

**No Mac?** You can build the iPhone and iPad app on GitHub's free Mac from
Windows, Linux or any computer with a web browser. Follow
[PadMint's GitHub Cloud Build steps](https://github.com/chrissotraidis/padmint#github-cloud-build-no-mac-needed).

**Updating:** run PadMint again for the newer release and install the new copy
over the old one with the same tool and Apple ID, and your saves stay.

### First launch

BrawlerPad never downloads or bundles game data.

1. Launch the app and choose **Select ROM**.
2. Pick your legally obtained supported US ROM through Files or the macOS file
   picker.
3. BrawlerPad copies it into temporary app-controlled storage and validates its
   exact size and hash.
4. Linked Torch generates `BrawlerPad.o2r` under Application Support.
5. The temporary import is deleted and the native Metal game launches.

The supported ROM SHA-1 is
`e2929e10fccc0aa84e5776227e798abc07cedabf`. Invalid files are rejected without
altering the source document or leaving temporary copies behind.

## Current status

BrawlerPad 0.2.4 (build 8) is the current release. On a TV or monitor connected
to an iPad, the game now comes up the right way up and fills the screen, and the
TV no longer stays black when the game goes full screen. In November 2026 it was
installed over the previous build on an iPad Pro, with saves kept, and played on
a 1280×720 TV with a controller.

Development-signed builds run on a physical iPad Pro and iPhone 14. On the
iPhone 14, frames hold near 16.7 ms with no audio underruns after startup.
Both devices loaded the ROM and archive, started music and sound effects,
assigned the touch controller and created saves.

| Area | Current result |
|---|---|
| Native apps | Apple Silicon macOS, arm64 iOS Simulator, and unsigned arm64 iPhoneOS builds pass |
| Rendering | Native Metal reaches menus, character and stage selection, matches, pause, and populated results |
| Game setup | Files picker, exact ROM validation, in-process extraction, cleanup, and local archive mount pass |
| Touch | Floating analog plus chord-friendly right-side controls, editor, separate profiles, and full single-contact VS flows pass |
| Audio | Physical iPhone telemetry holds the queue above its watermark with zero post-start underruns |
| Saves/settings | Creation, relaunch, backgrounding, and repeated in-place app updates preserve valid content |
| Lifecycle | iPhone/iPad foreground recovery plus synthetic interruption and low-memory dispatch pass |
| Packaging | ROM-free macOS app/DMG and deterministic unsigned IPA pass strict privacy and signing audits |

Hands-on checks still open:

- Uninterrupted audio through a long match, and real interruption and
  headphone or Bluetooth route changes.
- Simultaneous multitouch feel and the pause-only Reset button.
- Rotation and safe areas.
- Physical-controller gameplay and reconnect.

There is no App Store or TestFlight build. See [current status](docs/STATUS.md)
and [testing evidence](docs/TESTING.md).

## Frequently asked questions

<details>
<summary><strong>Where is the IPA?</strong></summary>

There is no public IPA. BrawlerPad is compiled from the BattleShip
decompilation, so PadMint builds your own on an Apple Silicon Mac or on
GitHub's free Mac. See [Get BrawlerPad](#get-started).

</details>

<details>
<summary><strong>Does this repository include the game or a ROM?</strong></summary>

No. You must provide your own legally obtained supported ROM. Do not open issues
requesting game data, generated archives, or download links.

</details>

<details>
<summary><strong>How do the touch controls work?</strong></summary>

Touch anywhere in the left 47 percent of the screen to create a floating analog
stick under your thumb. The right side has Z, A, B, a large Jump button and a
Start, R and L rail, so you can move while you shield, roll, grab and attack.
While a battle is paused, a red Reset button sends the game's reset chord in one
touch. **Settings → Input Mappings** shows or hides the overlay, changes its
opacity and opens the layout editor. Phone and tablet layouts are saved
separately. See [controls](docs/CONTROLS.md).

</details>

<details>
<summary><strong>Does it support controllers?</strong></summary>

Yes. Physical controllers use SDL2 through libultraship's engine-managed
ControlDeck, and a connected controller hides the gameplay touch controls by
default. Automated tests cover missed removal, held-input release, player-1
reclaim, stable two-player ownership and foreground reconciliation. Bluetooth,
wired, natural-sleep, full mapping and two-real-pad acceptance remain hardware
tests.

</details>

<details>
<summary><strong>Does audio work?</strong></summary>

Yes. The native pipeline initializes at 32 kHz and loads the game music and SFX
assets on physical iPhone and iPad. On iPhone, the current build primes two
device buffers before playback, refills toward a software watermark, and logs
zero post-start underruns while frame pacing holds near 16.7 ms. Long-match
listening and real headphone/Bluetooth interruption tests remain open.

</details>

<details>
<summary><strong>Is this an App Store or TestFlight release?</strong></summary>

No. App Store, TestFlight, AltStore PAL, and other distribution paths require
separate signing, review, account, and release work.

</details>

## Report a problem

Use [GitHub Issues](https://github.com/chrissotraidis/brawlerpad/issues) for
reproducible platform or gameplay defects. Include the platform, device and OS
version, the BrawlerPad version, touch or the controller you used, what
happened, and relevant non-sensitive logs. Report sensitive vulnerabilities as
described in [Security](SECURITY.md).

Never attach or request ROMs, generated playable archives, saves, credentials,
or signing material.

## Build and contribute

Development uses an Apple Silicon Mac with Xcode, Git, CMake 3.24 or newer,
Ninja, Python 3.11 with Pillow, and the Homebrew libraries in the build guide.
The compile never reads your ROM. In a clean checkout:

```sh
scripts/clone-sources.sh
scripts/check-repo-safety.sh
scripts/build-ios-simulator.sh
```

[Build instructions](docs/BUILDING.md) · [Contribution guide](CONTRIBUTING.md) ·
[Architecture](docs/ARCHITECTURE.md) · [Release checklist](docs/RELEASE_CHECKLIST.md) ·
[Dependencies](docs/DEPENDENCIES.md)

## Community and support

[Join the Discord](https://discord.gg/xwHfUD2bxW) for help and news. It is one
community for BrawlerPad and its sibling projects, such as KartPad, BlueWake and
MeleePad. Ask about setup, building with PadMint and installing, share how it
runs on your device, and hear about new releases first.

Found a bug? [Open an issue](https://github.com/chrissotraidis/brawlerpad/issues)
with your device, its OS version and the steps that led to it.

## License

The BrawlerPad integration, scripts, documentation and original artwork are
released under the [MIT License](LICENSE). The license grants no rights to
third-party code or game material. BattleShip's MIT grant is scoped to its port-owned code and
excludes Nintendo/HAL material and the decompilation tree, which has no
explicit license file, so the combined tree is not MIT or fully open source.
Every dependency retains its own license and notices. Read the scoped
[rights and licensing boundary](RIGHTS_AND_LICENSES.md) before building or
sharing a binary.

BrawlerPad builds on work by JRickey and BattleShip contributors,
VetriTheRetri and the SSB64 decompilation contributors, the libultraship and
Harbour Masters communities, Torch contributors, SDL contributors, and the
[HarkinianPad](https://github.com/chrissotraidis/harkinianpad) project.

## Legal

BrawlerPad is an unofficial, fan-made project. It is not affiliated with,
endorsed by, or sponsored by Nintendo. Super Smash Bros. and related names and
marks are trademarks of Nintendo (and their respective owners). This repository
contains no game data, ROMs, or extracted assets. To use it, you need your own
legally obtained copy of the game, and you build it yourself on your own
machine. Please don't share game files or builds made from them.

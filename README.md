<p align="center">
  <img src="assets/branding/mandrake-logo-1024.png" width="160" alt="Mandrake 2.0: Sovereign logo">
</p>

<h1 align="center">Mandrake</h1>

<p align="center">
  <strong>PlayStation 1 emulation for PS5 homebrew on a 3D cover-flow shelf — styled in Project Quicksilver obsidian and crimson.</strong>
</p>

<p align="center">
  <sub>Formerly Nightshade Station · Title ID <code>PPSA98510</code></sub>
</p>

<p align="center">
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/WAVE%203-INSIDER%20LIVE%20(v2.0.0)-e82252?style=for-the-badge&labelColor=12131b" alt="Wave 3: Mandrake 2.0 Sovereign Live on Nightly Insider"></a>
  <a href="https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0"><img src="https://img.shields.io/badge/PUBLIC%20VIA-SOLANUM%20(~DEC%208)-924eff?style=for-the-badge&labelColor=12131b" alt="Public via Solanum ~Dec 8"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><strong>Wave 3 Insider Early Access (2.0: Sovereign)</strong></a> ·
  <a href="docs/ROADMAP.md"><strong>Release Pace &amp; Roadmap</strong></a> ·
  <a href="https://github.com/Oliv3rmoon/Mandrake/releases">Legacy Releases (1.6.1–1.8.1)</a> ·
  <a href="https://discord.gg/pSqgRU3YP9">Join nightly</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Wave 3: Mandrake 2.0: Sovereign (`v2.0.0` / `02.000.000` / `PPSA98510` + `SwanStationPS5-DiscDaemon.elf`) is LIVE on [Nightly Insider Early Access](https://nightly-insider.nightly-ps5.workers.dev) — launching publicly 1-click inside [Solanum](https://github.com/Oliv3rmoon/Solanum) ~Dec 8!**
> Mandrake 2.0 passed host/SDK verification *(physical PS5 hardware confirmation underway through Nightly Insiders)* with a hardened PS5 self-updater, **NightMount 2.0** X-Ray & fan telemetry integration, `120 Hz` & BFI pacing with offline shareable **`NS2-MK-...` Preset Codes**, the **Project Quicksilver Sovereign** glass shelf, **18 offline Living Seasons**, **DualSense battery % HUD**, live Controller Tester & 7 adaptive trigger presets, **BIOS Setup Doctor** (exact 512 KiB + 27 official MD5 hashes, zero bundled BIOS), authenticated LAN phone companion, Rest Mode teardown hardening, and **one-click redacted diagnostics export** — while keeping `/data/SwanStationPS5` memory cards, saves, states, covers, and settings intact.
> **How to get it:** Verified `nightly` Discord Insiders can download `v2.0.0` (with matching GPL-3.0 Corresponding Source) today at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**. Public launch opens **1-click inside [Solanum 1.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** via `https://nightly-store.nightly-ps5.workers.dev` (~Dec 8, SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/mandrake/v2.0.0/`). Legacy **[1.6.1](https://github.com/Oliv3rmoon/Mandrake/releases/tag/1.6.1)** and pre-releases **[1.7.0–1.8.1](https://github.com/Oliv3rmoon/Mandrake/releases)** remain archived on GitHub Releases.

<p align="center"><sub>If Mandrake works for you, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Mandrake is a PlayStation 1 emulator that installs as an app on the PS5 home screen, and a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**. Your games sit on a cover-flow shelf, run at up to 16x resolution through Vulkan, and come from the console, a drive, an NFS share, an NTFS disk or your own discs. Full release history is in the [changelog](docs/CHANGELOG.md), and the shipping schedule is in the **[Release Pace & Roadmap](docs/ROADMAP.md)**.

## Why Mandrake

- **A shelf for your games.** Cover flow with 3D jewel cases and a reflection under every cover. Covers are matched by each disc's serial and download on the console, or use your own. It plays `.cue`/`.bin`, `.chd`, `.pbp` (multi-disc too), `.iso`, `.img`, `.mdf`, `.ccd` and `.m3u` playlists.
- **Two emulators, chosen per game.** Every game runs on the default **SwanStation** core; set **Settings > System > Emulator** to **Beetle PSX** (slower, closer to original hardware) for one game or all of them when a game has issues. Shaders, AMD FSR and CAS, generated frames and supersampling work on both, and each keeps its own saves.
- **Sharp on a 4K TV.** Up to 16x internal resolution with PGXP to keep polygons still, CRT, NTSC and LCD shaders, AMD FSR 3 frame generation, `120 Hz` & BFI pacing (`NS2-MK-...` Preset Codes in 2.0), widescreen, and scanlines.
- **Play from wherever your games are.** Drives (a USB or extended drive), NFS shares, NTFS disks, and your own PS1 discs from a USB CD drive, copied to `.bin` and `.cue` and added to the shelf. A disc daemon (`SwanStationPS5-DiscDaemon.elf`) does it with the app closed.
- **Everything around the game.** RetroAchievements with hardcore mode, cheats found and downloaded for each game, ten save-state slots with pictures, quick resume, rewind and fast forward, profiles, a memory card manager, **BIOS Setup Doctor**, **DualSense battery % HUD & adaptive trigger presets**, **NightMount 2.0 X-Ray**, and settings from your phone.
- **Project Quicksilver Sovereign look.** Sculpted obsidian glass panels and ruby-crimson / amethyst accents, with Classic, Neon Arcade, Memory Card, Memory Card Dark, Record Shelf and Grayrat still in **Settings > Library > Theme**.
- **Seamless updates via Solanum.** Public `2.0.0`+ releases install and update 1-click inside **Solanum** with SHA-256 verification while keeping `/data/SwanStationPS5` memory cards, saves, states, covers and settings intact.

## Release Pace & Roadmap

<p align="center">
  <img src="docs/media/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

Mandrake ships as **Wave 3: VNs & Classics** of the 4-wave Project Quicksilver launch, then runs on the **Monthly Utility & Emulator** lane (**Week 3** of the 4-week rotating drop calendar — full details in **[docs/ROADMAP.md](docs/ROADMAP.md)**):

| Wave / Cycle | Apps | Status / Lane |
| :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0**, **Physalis 2.0**, **Petunia 1.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne** + **Mandrake 2.0: Sovereign** *(this repo)* | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |
| **Ongoing — Week 3** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | **Monthly Lane** (PS1 core updates, polish & DiscDaemon fixes) |

- **24–48h Emergency Hotfixes:** Out-of-band anytime for crashes, Rest Mode issues, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access (3–5 days early):** Verified `nightly` Discord Insiders receive every build at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** with matching GPL-3.0 Corresponding Source.

## Mandrake and SwanStationPS5

Mandrake installs over SwanStationPS5, so here is where they differ. A dash means the other app's README doesn't list it.

| | Mandrake | SwanStationPS5 |
| --- | --- | --- |
| Latest release | **2.0: Sovereign** (LIVE Insiders; Public in Solanum ~Dec 8; legacy 1.6.1–1.8.1 on GitHub) | 1.6.x |
| Emulators | SwanStation, and Beetle PSX per game | SwanStation only |
| Shaders, frame generation, supersampling | Yes, on both emulators | Yes, on SwanStation |
| Game Boy LCD shader | Kept | Removed in 1.6.0 |
| Default theme | Project Quicksilver Sovereign obsidian glass | Neon Arcade |
| 1-click install & updates | **Solanum** (`nightly-store`) + Nightshade Settings > Apps | darkxex's GitHub releases |
| Title ID and data folder | `PPSA98510`, `/data/SwanStationPS5` | The same |
| Games, drives, NFS, NTFS, USB CD drive, RetroAchievements, cheats, PC tool | The same | The same |

## Install

### Option A — 1-Click Inside Solanum *(Public ~Dec 8)*
1. Install **[Solanum 1.0: Herbarium + NightMount 2.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** once on your PS5.
2. Open **Solanum** → **Mandrake** and select **Install**.

### Option B — Nightly Insider Early Access *(Live Today)* or Legacy Manual Install
1. Close the app if it is running.
2. Download `PPSA98510.zip` (and optional `SwanStationPS5-DiscDaemon.elf`) for **Mandrake 2.0: Sovereign** from **[nightly insider](https://nightly-insider.nightly-ps5.workers.dev)** (verified `nightly` Discord Insiders — matching GPL-3.0 Corresponding Source included) — or grab legacy `1.6.1`–`1.8.1` from [GitHub Releases](https://github.com/Oliv3rmoon/Mandrake/releases) — and unzip it.
3. Copy its `PPSA98510` folder over your current one (usually `/data/homebrew/PPSA98510`), replacing the files, with permissions `777` recursively as [Getting started](docs/GUIDE.md#getting-started) describes.

It keeps the original's title ID, so it installs over the original and your memory cards, saves, save states, covers and settings stay as they are (they live in `/data/SwanStationPS5`). The home screen calls it **Mandrake**. To go back, copy an [official release](https://github.com/darkxex/SwanStationPS5/releases) over it the same way.

Mandrake ships no games and no BIOS: use dumps of discs and consoles you own. New to it? [Getting started](docs/GUIDE.md#getting-started) covers the games folder, the BIOS and unlocking `/data`.

## Docs

- **[Release Pace & Roadmap](docs/ROADMAP.md):** Mandrake 2.0 verification roadmap, monthly Week 3 cadence, and Project Quicksilver schedule.
- **[Guide](docs/GUIDE.md):** [Getting started](docs/GUIDE.md#getting-started) · [Folders for games and BIOS](docs/GUIDE.md#supported-folders-for-games-and-bios) · [Second emulator](docs/GUIDE.md#beetle-psx-the-second-emulator) · [USB CD drive](docs/GUIDE.md#playing-from-a-usb-cd-drive) · [NFS](docs/GUIDE.md#games-on-an-nfs-server) · [NTFS](docs/GUIDE.md#games-on-an-ntfs-disk) · [Covers](docs/GUIDE.md#covers-for-games-without-one) · [Controls](docs/GUIDE.md#controls) · [Settings](docs/GUIDE.md#settings) · [RetroAchievements](docs/GUIDE.md#retroachievements) · [Cheats](docs/GUIDE.md#cheats) · [PC tool](docs/GUIDE.md#pc-tool) · [Known limitations](docs/GUIDE.md#known-limitations) · [Building from source](docs/GUIDE.md#building-from-source) *(complete matching GPL-3.0 Corresponding Source archives accompany Insider builds, public Solanum releases at `https://nightly-store.nightly-ps5.workers.dev/v1/source/mandrake/<tag>/`, and legacy [GitHub Releases](https://github.com/Oliv3rmoon/Mandrake/releases))*.
- **[Changelog](docs/CHANGELOG.md)**, [Privacy policy](PRIVACY.md), [Third-party notices](THIRD_PARTY_NOTICES.md) and [Contributing](CONTRIBUTING.md).

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Mandrake/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs in my releases:** open an issue here with `/data/SwanStationPS5/logs/SwanStationPS5.log` (or a one-click diagnostics export), copied right after the problem. Never attach games, BIOS files or keys.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/media/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** ship under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Wave / Status | Title ID / Role |
| --- | --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (Switch verified on PS5; 32 in dev, 1 planned) | **Wave 4** · LIVE Insiders (Public ~Dec 10) | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | 17-engine RPG, visual novel, IF & Infinity Engine hub (**3.0: Nocturne**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2 & Plex (**2.0: Lantern**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99003` |
| [**Datura**](https://github.com/Oliv3rmoon/Datura) | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS (**2.0: Moonbeam**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99002` |
| **Mandrake** *(this repo)* | PlayStation 1 emulation with SwanStation & Beetle PSX (**2.0: Sovereign**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA98510` |
| [**Solanum**](https://github.com/Oliv3rmoon/Solanum) ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 155 SHA-256-pinned apps (**1.0: Herbarium**) | **Wave 1** · **LIVE Public + Insiders** | `PPSA76526` |
| [**Petunia**](https://github.com/Oliv3rmoon/Petunia) | Native PS5 internet radio client powered by Radio Browser (**1.0: Resonance**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics & `60 ↔ 120 Hz` pacing stack | **Wave 4** · LIVE Insiders (Public ~Dec 10) | driver library |
| **NightMount 2.0** *(bundled in Wave 1)* | Drop-in GPL-3.0 upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling & auto-rescans | **Wave 1** · **LIVE Public + Insiders** | PS5 ELF daemon |

## Built on

[SwanStationPS5](https://github.com/darkxex/SwanStationPS5) 1.5.9 by darkxex, with the fixes of its 1.6.1, running [SwanStation](https://github.com/libretro/swanstation) and, in 1.7.0 and later, [Beetle PSX](https://github.com/libretro/beetle-psx-libretro).

## Credits

SwanStationPS5 started as a fork of [PSXS5](https://github.com/SynoPiia/PSXS5) by SynoPiia and is built on the work of a lot of people. Thank you all.

* **The SwanStation and DuckStation contributors**, for [SwanStation](https://github.com/libretro/swanstation), the emulator SwanStationPS5 runs.
* **Mednafen's authors and the Beetle PSX contributors**, for [Beetle PSX](https://github.com/libretro/beetle-psx-libretro), Mandrake's second emulator, and **the PCSX-Redux authors** for the OpenBIOS built into it.
* **Mihawk-99**, for the PS5 port of Mesa's RADV Vulkan driver.
* **BlackBearReloaded**, for [ps5-native-app-boilerplate](https://github.com/LedyBacer/ps5-native-app-boilerplate), the build pipeline, runtime and deploy tooling that turn SwanStationPS5 into a home-screen app.
* **John Törnblom**, for the [ps5-payload-dev](https://github.com/ps5-payload-dev) SDK, and PacBrew's SDL2 and libcurl ports.
* **SvenGDK**, for [SharpProspero](https://github.com/SvenGDK/SharpProspero), whose ELF converter and FSELF writer sign `eboot.bin`.
* **The etaHEN team**, for [etaHEN](https://github.com/etaHEN/etaHEN): the HEN, its FTP server and ELF loader, and the on-demand jailbreak SwanStationPS5 asks for to reach `/data`. Thanks also to the kstuff authors and maintainers.
* **drakmor**, for [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus), which puts SwanStationPS5 on the home screen, and **VoidWhisper**, for ShadowMount, which it's based on.
* **ArkSama / Team PHU and mpereiraesaa**, for [PS5-Lapy-JB-Daemon](https://github.com/ArkSama/PS5-Lapy-JB-Daemon), the fallback sandbox elevation.
* **[RetroAchievements](https://retroachievements.org)**, for the achievements, the community that makes the sets, and its [rcheevos](https://github.com/RetroAchievements/rcheevos) library.
* **[xlenore/psx-covers](https://github.com/xlenore/psx-covers)**, for the covers the shelf downloads.
* **sodaraptor** ([@sodaraptor_dev](https://sodaraptor.itch.io/psx-jewel-case)), for the PSX jewel case model and textures the shelf's 3D cases are built from: [Hypnagogia 無限の夢 Boundless Dreams Jewel Case](https://sketchfab.com/3d-models/hypnagogia-boundless-dreams-jewel-case-20e4780167b6441fb364060c79870378) (CC-BY 4.0), with each game's own cover in place of its art.
* **The [libretro-database](https://github.com/libretro/libretro-database) contributors**, for the PlayStation cheat library.
* **Swordpdf**, for [PS5SX2](https://github.com/Swordpdf/PS5SX2). Its shelf and project page inspired SwanStationPS5's, and studying it and the other PS5 emulator ports showed how a native emulator title runs on the console.
* **Ronnie Sahlberg**, for [libnfs](https://github.com/sahlberg/libnfs) (LGPL-2.1-or-later), the NFS client behind *Games on an NFS server*, and **tutifrutas**, for the [SwanStationPS5 fork](https://github.com/tutifrutas/SwanStationPS5) whose console configuration of it is used here.
* **Swordpdf and AMD**, for the frame interpolation behind *Generate frames*: [PS5SX2](https://github.com/Swordpdf/PS5SX2)'s port of AMD FSR 3 (FidelityFX SDK), as first integrated in PSXS5 by SynoPiia.
* **Al-Azif**, for [ps-disc-detect](https://github.com/Al-Azif/ps-disc-detect) (GPL-3.0): the disc installation follows its way of reaching the drive through the CAM pass-through and of dumping a CD to `.bin` and `.cue` with `READ CD`. And **Swordpdf**, for [PS5SX2](https://github.com/Swordpdf/PS5SX2)'s disc code and its rule that a command only counts as done when the drive handed over every byte.
* **crashGG** ([github.com/crashGG](https://github.com/crashGG)), for MMPX 3.0 and MMPX 3.2, the texture filters of the same names, and **Morgan McGuire and Mara Gagiu**, for [MMPX](https://casual-effects.com/research/McGuire2021PixelArt/), the pixel art filter they are built on (MMPX Basic).
* **Hans-Kristian Arntzen (Themaister)**, for the NTSC shaders, **TroggleMonkey and Hyllian** for CRT Royale and CRT Royale Fast, **Hyllian** for CRT Hyllian NTSC, **Mattias Gustavsson** and **hunterk** for CRT Newpixie, **Mattias** for CRT Mattias, **Timothy Lottes**, **davej**, **Lior Halphon** and **Greg Hogan** for the CRT Lottes, CRT Pi, Game Boy LCD and zfast LCD shaders, and **Gigaherz** for LCD3x.
* **Sam Lantinga and the SDL contributors** for [SDL2](https://www.libsdl.org/), **Daniel Stenberg** for [curl](https://curl.se/), **Sean Barrett** for [stb](https://github.com/nothings/stb), **Rasmus Andersson** for the [Inter](https://github.com/rsms/inter) font, **Google and Adobe** for [Noto Sans JP](https://github.com/notofonts/noto-cjk) (the Japanese text), and **Doug Lea** for [dlmalloc](https://gee.cs.oswego.edu/dl/html/malloc.html).
* **Microsoft's [DirectXTex](https://github.com/microsoft/DirectXTex)**, **[Pillow](https://python-pillow.org/)** and **[7-Zip](https://www.7-zip.org/)**, for the art pipeline and the PC tool.

Licences for everything above are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Thanks to the testers in the nightly Discord who try every test build and send logs.

## Thanks

- **[SwanStationPS5](https://github.com/darkxex/SwanStationPS5)**, by **darkxex** (AngelXex), who
  made it and keeps it going, with its contributors and testers ([its Discord](https://discord.gg/MseFnnfYzt)).
  Mandrake is his app with a new name, a new look and a new update source; the credit for
  it is his.
- **[PSXS5](https://github.com/SynoPiia/PSXS5)**, by **SynoPiia**, where SwanStationPS5 started.
- **The [SwanStation](https://github.com/libretro/swanstation) and [DuckStation](https://github.com/stenzek/duckstation)
  contributors**, for the emulator it runs, and everyone in [Credits](#credits) above.
- **[Nightshade](https://github.com/Oliv3rmoon/Nightshade)**, whose palette and art code this release reuses.

## License

Mandrake is an unofficial release. SwanStationPS5 is made by darkxex and its contributors; neither they nor Sony endorse Mandrake. It is free software under the GNU General Public License, version 3 or later, as SwanStationPS5 is ([LICENSE](LICENSE)). Complete matching Corresponding Source archives accompany every Insider build, public Solanum release (`https://nightly-store.nightly-ps5.workers.dev/v1/source/mandrake/<tag>/`), and legacy [GitHub Release](https://github.com/Oliv3rmoon/Mandrake/releases).

[Privacy policy](PRIVACY.md) · [Third-party notices and shipped cores](THIRD_PARTY_NOTICES.md)

SwanStationPS5 is free software under the GPL-3.0-or-later. SwanStation is GPL-3.0.

## Disclaimer

SwanStationPS5 is not affiliated with or endorsed by Sony Interactive Entertainment. "PlayStation" is a registered trademark of Sony Interactive Entertainment Inc. It is used here only to describe what the emulator does.

SwanStationPS5 doesn't include and won't provide BIOS files, games or keys. Only use dumps of discs and consoles you own.

## Help it grow

Like Mandrake? **[Star it](https://github.com/Oliv3rmoon/Mandrake)** and **[join nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
